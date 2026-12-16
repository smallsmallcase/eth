---
title: JSON-RPC API
description: 以太坊执行客户端的统一对外接口。前半是教学主线（心智模型、方法分层、读写两条路径、EIP-1559 费用实测验算、工程坑），后半是方法参考手册。
lang: zh
chats:
  - "[节点与客户端](obsidian://vault-operator-chat?id=2026-12-13-73154d629276)"
---

> **本文要点**
> - JSON-RPC 就是**一个 HTTP POST + 一个 method 字符串**：无状态、无会话、默认无鉴权。读操作幂等，写操作不可逆
> - 规范里的 43 个方法**不是平级的**：日常真用 15 个；8 个是 PoW 遗产（本文附全部 8 个的主网实测返回：报错、恒为 0 或恒为 `null`）；4 个要求节点持有私钥，生产环境绝不能用；其余是变体和节点自省方法
> - 只有两条主线：**读路径**（`eth_call` / `eth_getLogs`，不上链不花钱）和**写路径**（本地签名 → `eth_sendRawTransaction` → 轮询 `eth_getTransactionReceipt`，要管 nonce 和 reorg）
> - Gas 费是 EIP-1559 双字段，本文用主网真实交易验完算式：`baseFeePerGas + maxPriorityFeePerGas = effectiveGasPrice`
> - 区块参数 `latest`/`safe`/`finalized`/`pending` 不是同义词，它直接决定**能不能缓存**、**能不能认为已确定**
> - 公共 RPC **不是归档节点**：历史状态查不到；`eth_getLogs` 不分页会拖回几十 MB（实测 100 个区块的 USDT Transfer = 7.7 MB）
> - 后半 §8 是参考手册，用时查，不必通读

**本文所有标注「实测」的输出，均为 2026-12-15 通过 `https://ethereum-rpc.publicnode.com`（节点为 `reth/v2.12.1`）对以太坊主网的真实调用结果。** 你自己跑的时候区块号、余额、Gas 价会变，但字段结构和结论一致。

## 阅读路线 {#reading-path}

本文分两层，不必线性通读：

| 你的目标 | 直接去 |
| --- | --- |
| 第一次接触，想搞清它到底是什么 | [§1 心智模型](#mental-model) |
| 只想尽快跑通一个真实调用 | [§5 演练一](#walkthrough-read)（零安装，只需 curl） |
| 要写对账 / 索引器 / 数据管道 | [§4.1 读路径](#read-path) + [§7.2 getLogs 分页](#pitfall-getlogs) |
| 要发交易 | [§4.2 写路径](#write-path) + [§6 EIP-1559](#eip1559) |
| 查某个方法的参数和返回值 | [§8.1 方法速查表](#method-cheatsheet) |
| 被某个报错卡住 | [§1.6 错误码](#error-codes) + [§7 工程坑清单](#pitfalls) |

## 1. 心智模型 {#mental-model}

### 1.1 信封结构：四个字段而已 {#envelope}

JSON-RPC 的全部复杂度就在两个 JSON 对象里。**请求**：

```json
{"jsonrpc": "2.0", "method": "eth_getBalance", "params": ["0x47ac…d503", "latest"], "id": 1}
```

**响应**（成功）：

```json
{"jsonrpc": "2.0", "id": 1, "result": "0x60598c8339f731ed6b86"}
```

**响应**（失败）：

```json
{"jsonrpc": "2.0", "id": 1, "error": {"code": -32602, "message": "…"}}
```

对后端工程师来说，最省事的类比是：**一个没有 schema、没有代码生成、只支持 POST 的 gRPC**。方法名是字符串，参数是位置数组（不是命名字段），返回值类型全靠文档约定。没有 IDL，所以也没有编译期检查——写错方法名或参数个数，只能在运行时收到 error 对象。

三个容易忽略的点：

- **`id` 是用来配对的**，不是用来排序的。同一连接上并发发多个请求时，响应可能乱序返回，靠 `id` 认领。批量请求（见 [§7.5](#pitfall-batch)）尤其依赖它。
- **`params` 是位置数组**，绝大多数方法不接受命名对象。参数顺序错了不会报「参数名不存在」，而是报类型错误或返回莫名其妙的结果。
- **`result` 和 `error` 互斥**，二者必有其一。客户端库常把这个判断吞掉，直接用 curl 时你会看到原始形态。

### 1.2 三种传输 {#transports}

同一套方法可以走三种通道：

| 传输 | 默认端口 | 特点 | 什么时候用 |
| --- | --- | --- | --- |
| HTTP | 8545 | 一问一答，无状态，最容易过防火墙和负载均衡 | 绝大多数读取和发交易 |
| WebSocket | 8546 | 长连接，支持服务端推送（`eth_subscribe`） | 需要实时监听新区块 / 新交易 / 新日志 |
| IPC | Unix socket | 本机进程间，最快，不经网络 | 同机的 dapp、geth attach 控制台 |

关键差异不在性能，而在**能力**：`eth_subscribe` 只在 WebSocket/IPC 上存在，HTTP 上只能用 [filter 系列方法](#eth-newfilter)轮询（取舍见 [§7.4](#pitfall-subscribe)）。

### 1.3 「无状态、无鉴权」对后端意味着什么 {#stateless}

规范原文说 JSON-RPC 是「无状态、轻量级的远程过程调用协议」。这句话在工程上有三个直接后果：

1. **没有会话，所以没有 CSRF、没有 token 过期，也没有请求间的因果关系。** 每个请求自包含，天然可重试、可缓存、可负载均衡到任意一个节点——但这也意味着**两个请求之间链可能已经前进了**（见 [§7.3](#pitfall-blocktag)）。
2. **默认没有鉴权。** 8545 端口一旦暴露公网，任何人都能调你这个节点上的**所有**已启用方法。如果节点还管着账户（`eth_accounts` 非空、账户已解锁），那就是别人可以随意 `eth_sendTransaction` 花你的钱。这是节点运维的第一条红线，和 [Engine API](Engine%20API.md) 必须走 8551 + JWT 的原因正好相反——那个 API 暴露出去等于把节点的方向盘交出去。
3. **读幂等，写不幂等。** `eth_call`、`eth_getBalance`、`eth_getLogs` 重复调用无副作用（顶多结果随区块高度变化）；`eth_sendRawTransaction` 重复提交同一笔签名交易是安全的（同 hash 会被去重），但**重新构造一笔**就可能因 nonce 冲突而卡住或双花。重试策略要按这两类分开设计。

### 1.4 编码约定 {#conventions}

JSON-RPC 传递两类关键数据：**数量（QUANTITY，整数）**和**未格式化数据（DATA，字节数组）**。两者都用十六进制编码，但格式要求不同——这是新人最常踩的低级错误来源。

#### 数量 {#quantities-encoding}

数量（整数）编码为十六进制，以 `0x` 为前缀，采用最紧凑的表示（唯一例外：零必须写成 `0x0`）。

示例：

- `0x41`（十进制的 65）
- `0x400`（十进制的 1024）
- 错误：`0x`（应始终至少有一位数字——零为 `0x0`）
- 错误：`0x0400`（不允许有前导零）
- 错误：`ff`（必须以 `0x` 为前缀）

> **实测提醒**：规范说不允许前导零，但客户端宽容度不一。把 `"0x0400"` 当区块参数发给 publicnode（reth）时，它**没有**报格式错误，而是把它解析成区块 1024，然后回了个「需要归档节点令牌」的业务错误。也就是说格式错误可能被静默容忍，然后以一个完全不相干的错误冒出来。别依赖这种宽容度。

#### 未格式化数据 {#unformatted-data-encoding}

未格式化数据（字节数组、账户地址、哈希、字节码数组）编码为十六进制，以 `0x` 为前缀，每个字节对应两个十六进制数字。

示例：

- `0x41`（大小为 1，"A"）
- `0x004200`（大小为 3，"0B0"）
- `0x`（大小为 0，""）
- 错误：`0xf0f0f`（必须是偶数位数字）
- 错误：`004200`（必须以 `0x` 为前缀）

**两者的区别要记牢**：`0x004200` 作为 DATA 合法（3 个字节），作为 QUANTITY 非法（有前导零）。地址永远是 20 字节 DATA（40 个十六进制字符），哈希永远是 32 字节 DATA（64 个字符）。

> **地址大小写**：主网返回的地址通常是**全小写**（实测 `"0xdac17f958d2ee523a2206206994597c13d831ec7"`），而区块浏览器和 EIP-55 校验和写法是混合大小写（`0xdAC17F958D2ee523a2206206994597C13D831ec7`）。两者是同一个地址，但**字符串直接比较会失败**。做对账时务必先统一小写再比对。

### 1.5 区块参数 {#block-parameter}

以下方法具有区块参数：

- [eth_getBalance](#eth-getbalance)
- [eth_getCode](#eth-getcode)
- [eth_getTransactionCount](#eth-gettransactioncount)
- [eth_getStorageAt](#eth-getstorageat)
- [eth_call](#eth-call)

查询以太坊状态时，区块参数决定**以哪个区块高度的状态为准**。这是整个 API 里最容易出 bug 的一个参数，因为它同时决定了三件事：读到什么值、能不能缓存、以及节点答不答得上来。

可选值：

| 取值 | 含义 | 会不会变 | 能缓存吗 | 数据来源 |
| --- | --- | --- | --- | --- |
| `HEX String` | 指定的整数区块号 | 不变 | 可以，永久 | 需要节点保留该高度的**历史状态** |
| `"earliest"` | 创世区块 | 不变 | 可以 | 几乎总是需要归档节点 |
| `"latest"` | 最新提议的区块 | **每 12 秒变一次** | 不能 | 全节点都有 |
| `"safe"` | 最新的安全头部区块 | 会变，但比 latest 稳定 | 短期可以 | 来自 [Engine API](Engine%20API.md#forkchoice-updated) |
| `"finalized"` | 最新已最终确定的区块 | 会变，但**永不回滚** | **可以，永久** | 来自 [Engine API](Engine%20API.md#forkchoice-updated) |
| `"pending"` | 待处理状态/交易（含交易池） | 变得最凶 | 绝不能 | 各节点实现差异最大 |

**这条对做链下系统的人是核心结论**：`finalized` 的结果可以永久缓存，`latest` 的不行。[以太坊链下系统全景](../以太坊链下系统全景.md) 里讲的读扩展与缓存策略，根子就在这张表上。

> `"safe"` 和 `"finalized"` 的数据来自 Engine API 的 `engine_forkchoiceUpdated`：没有共识客户端持续告知链头状态，执行客户端无从判断哪个区块是「安全的」或「已最终确定的」。这两个取值是合并（Merge）之后才有的。

> **实测**：2026-12-15 对同一地址连续查 `latest`/`safe`/`finalized`/`pending`，四个返回**完全相同**（`0x60598c8339f731ed6b86`）。这不说明四者等价——只说明这一刻该地址在 latest 之后没有新变动，且该公共端点的 `pending` 没有维护独立的待处理状态。**别把「碰巧相等」当成「语义相同」**，尤其是 `pending`：它在不同节点上行为差异极大，有些直接等同于 `latest`。

### 1.6 错误码 {#error-codes}

JSON-RPC 标准错误码，加上以太坊客户端的扩展：

| code | 含义 | 实测例子 |
| --- | --- | --- |
| `-32700` | Parse error，请求体不是合法 JSON | 最常见的原因是 shell 引号没转义对（本文写作时踩了三次） |
| `-32600` | Invalid Request，JSON 合法但不符合规范结构 | 缺 `jsonrpc` 字段 |
| `-32601` | Method not found | 方法名拼错，或该命名空间未启用（见 [§8.4](#pow-legacy)） |
| `-32602` | Invalid params | 参数个数或类型不对 |
| `-32603` | Internal error | 实测 `eth_mining`、`eth_coinbase` 在 reth 上返回 `{"code":-32603,"message":"unimplemented"}` |
| `3` | **execution reverted**（以太坊扩展，非标准） | 实测 `eth_call` 调一个不存在的函数：`{"code":3,"message":"execution reverted","data":"0x"}` |
| `4444` | 客户端自定义 | 实测 reth 查被裁剪的历史区块：`{"code":4444,"message":"pruned history unavailable: requested 1048576, earliest available 15500000"}` |

两个要点：

- **`code` 3 之后要养成看 `data` 的习惯。** 合约用 `require(cond, "reason")` 抛错时，`data` 里是 ABI 编码的 `Error(string)`，解出来就是那句 reason。只看 `message` 会得到一句毫无信息量的 "execution reverted"。
- **错误码不跨客户端统一。** `-32603` 既表示「内部错误」也被拿来表示「方法未实现」；`4444` 是 reth 私有。写重试逻辑时**不要**只按 code 分支，要看 message，并且对未知 code 一律当作「不可重试」。

## 2. 三套 API 的边界 {#consensus-clients}

一个节点上同时存在三套 RPC 接口，很容易混淆：

| | **JSON-RPC（本文）** | **Engine API** | **信标 API（Beacon API）** |
| --- | --- | --- | --- |
| 谁暴露 | 执行客户端 | 执行客户端 | 共识客户端 |
| 谁来调用 | dapp、钱包、索引器、你的后端 | **只有共识客户端** | 验证者客户端、区块浏览器、监控 |
| 典型端口 | 8545（HTTP）/ 8546（WS） | **8551** | 5052 |
| 鉴权 | 通常**无**（所以暴露公网极危险） | jwtsecret 强制 | 视配置而定 |
| 规范 | [execution-apis](https://github.com/ethereum/execution-apis) | [execution-apis/src/engine](https://github.com/ethereum/execution-apis/blob/main/src/engine/common.md) | [beacon-APIs](https://ethereum.github.io/beacon-APIs/#/) |

本文讲的是**执行客户端对外的** JSON-RPC API。共识客户端的 RPC（查信标区块、信标状态）见[信标 API 网页](https://ethereum.github.io/beacon-APIs/#/)；节点内部那套见 [Engine API](Engine%20API.md)。

各以太坊客户端用不同的编程语言实现同一份 JSON-RPC 规范，API 支持情况略有差异（见 [§7.6](#pitfall-client-diff)）。建议查阅各[客户端文档](../基础主题/节点和客户端/节点和客户端.md#execution-clients)获取最新支持信息。

完整的 JSON-RPC API 规范[在 GitHub 上](https://github.com/ethereum/execution-apis)。[执行 API 网页](https://ethereum.github.io/execution-apis/)提供规范文档和一个检查器（Inspector），可以在线试用所有方法；另有[演练场工具](https://ethereum-json-rpc.com)可查各节点提供商支持哪些方法和网络。

你也可以直接调 JSON-RPC，但 dapp 开发通常有更省事的办法：许多 [JavaScript](JavaScript%20API.md#available-libraries) 和[后端 API](后端%20API.md#available-libraries) 库在它之上做了封装，写一行直观调用，底层自动发对应请求。**但库会掩盖本文 §7 讲的所有坑**——排查线上问题时，能徒手拼 curl 是必备技能。

## 3. 43 个方法的分层地图 {#gossip-state-history}

规范里的方法可以按「需要访问什么数据」分成三类：**Gossip（消息传播）、状态、历史**。这个分类不是学术趣味，它直接决定了三类方法的成本、可缓存性和对节点类型的要求。

### Gossip 方法 {#gossip-methods}

> 跟踪链头：交易如何在网络中传播、进入区块，客户端如何发现新区块。

- [eth_blockNumber](#eth-blocknumber)
- [eth_sendRawTransaction](#eth-sendrawtransaction)

**工程含义**：这类方法面对的是**正在变动**的数据，结果不可缓存，且不同节点看到的世界可能差一两个区块。`eth_sendRawTransaction` 的返回值只表示「这个节点收下了」，**不表示**交易会上链——它可能因为 Gas 太低一直躺在交易池里，也可能被别的节点先广播出去。

### 状态方法 {#state-methods}

> 报告所有已存储数据的当前状态。「状态」就像一块巨大的共享内存（RAM）：账户余额、合约数据、Gas 估算都在其中。

- [eth_getBalance](#eth-getbalance)
- [eth_getStorageAt](#eth-getstorageat)
- [eth_getTransactionCount](#eth-gettransactioncount)
- [eth_getCode](#eth-getcode)
- [eth_call](#eth-call)
- [eth_estimateGas](#eth-estimategas)

**工程含义**：这类方法查的是**状态树**，而全节点默认只保留最新状态。所以「查历史某个高度的余额」需要归档节点——这是状态方法和历史方法最关键的分野，实测见 [§7.1](#pitfall-archive)。

### 历史方法 {#history-methods}

> 获取一路追溯到创世区块的历史记录，就像一个巨大的只追加文件：所有区块头、区块体、叔块和交易收据。

- [eth_getBlockTransactionCountByHash](#eth-getblocktransactioncountbyhash)
- [eth_getBlockTransactionCountByNumber](#eth-getblocktransactioncountbynumber)
- [eth_getUncleCountByBlockHash](#eth-getunclecountbyblockhash)
- [eth_getUncleCountByBlockNumber](#eth-getunclecountbyblocknumber)
- [eth_getBlockByHash](#eth-getblockbyhash)
- [eth_getBlockByNumber](#eth-getblockbynumber)
- [eth_getTransactionByHash](#eth-gettransactionbyhash)
- [eth_getTransactionByBlockHashAndIndex](#eth-gettransactionbyblockhashandindex)
- [eth_getTransactionByBlockNumberAndIndex](#eth-gettransactionbyblocknumberandindex)
- [eth_getTransactionReceipt](#eth-gettransactionreceipt)
- [eth_getUncleByBlockHashAndIndex](#eth-getunclebyblockhashandindex)
- [eth_getUncleByBlockNumberAndIndex](#eth-getunclebyblocknumberandindex)

**工程含义**：只追加、不可变，所以**结果可以永久缓存**（前提是区块已 finalized）。做索引器就是把这些数据搬到自己的数据库里，之后不再打节点。

### 分层：真正该记的只有 15 个 {#method-tiers}

43 个方法平铺在规范里，看起来都一样重要。实际不是：

| 层级 | 数量 | 方法 | 完整条目在哪 |
| --- | --- | --- | --- |
| **★ 日常高频** | 15 | `eth_chainId`、`eth_blockNumber`、`eth_syncing`、`eth_gasPrice`、`eth_getBalance`、`eth_call`、`eth_estimateGas`、`eth_getCode`、`eth_getStorageAt`、`eth_getTransactionCount`、`eth_sendRawTransaction`、`eth_getTransactionReceipt`、`eth_getTransactionByHash`、`eth_getBlockByNumber`、`eth_getLogs` | [§8.2](#core-methods)，每个都要读 |
| **○ 节点自省与工具** | 5 | `web3_clientVersion`、`web3_sha3`、`net_version`、`net_listening`、`net_peerCount` | [§8.2](#core-methods) |
| **○ 按需使用** | 7 | `eth_getBlockByHash` + filter 系列 6 个（`newFilter`、`newBlockFilter`、`newPendingTransactionFilter`、`getFilterChanges`、`getFilterLogs`、`uninstallFilter`） | [§8.3](#secondary-methods) |
| **○ 纯变体** | 4 | `eth_getBlockTransactionCountBy{Hash,Number}`、`eth_getTransactionByBlock{Hash,Number}AndIndex` | [§8.3](#secondary-methods) |
| **⚠ PoW 遗产** | 8 | `eth_coinbase`、`eth_mining`、`eth_hashrate`、`eth_protocolVersion` + 4 个 `*Uncle*` | [§8.4](#pow-legacy)，附实测返回，**别在新代码里用** |
| **⛔ 生产环境别用** | 4 | `eth_sign`、`eth_signTransaction`、`eth_sendTransaction`、`eth_accounts` | [§8.5](#dangerous-methods)（`eth_accounts` 的条目在 [§8.3](#eth-accounts)） |

合计 15 + 5 + 7 + 4 + 8 + 4 = **43**，与规范条目数一致。

> 上面这个「层级」是本文加的，不是规范里的分类。规范只有 Gossip / 状态 / 历史 三类（见上文三节），而那三张清单**并不穷尽**——上游只列了 20 个方法，`eth_chainId`、`eth_gasPrice`、filter 系列、`net_*`、`web3_*` 等都没被归进去。[§8.1 速查表](#method-cheatsheet)的「类别」列把 43 个全部归了位，并为此补了两个上游没有的值：**配置**（`eth_chainId` 这类静态链参数）和**自省**（`eth_syncing` 这类节点自身状态）。

## 4. 两条主线 {#two-paths}

链上和链下的所有交互，归根到底是两条路径。把这两条走通，剩下的方法都是它们的配角。

### 4.1 读路径：eth_call 与 eth_getLogs {#read-path}

读路径有两个入口，用途完全不同：

- **`eth_call`** — 问「**现在**这个合约的这个函数返回什么」。等价于让**节点的** EVM（以太坊虚拟机，执行合约字节码的运行时，见[以太坊虚拟机 (EVM)](<../基础主题/以太坊虚拟机 (EVM)/以太坊虚拟机 (EVM).md>)）跑一次函数，不上链、不花 Gas、不留痕迹。所有 `view` / `pure` 函数走这里。注意"跑在哪"：**代码在你机器上发请求，执行发生在远端节点上**——你不需要在本地装任何 EVM。
- **`eth_getLogs`** — 问「**过去一段时间**这个合约发生过哪些事件」。查的是历史日志，是唯一能高效做「增量同步」的方法。对账、索引、监听转账全靠它。

#### ABI 编码：selector + 32 字节参数

`eth_call` 的 `input`（有的文档写 `data`）字段不是随便填的，它由两部分拼成：

```
0x  70a08231                                                        ← 函数选择器：keccak256("balanceOf(address)") 的前 4 字节
    000000000000000000000000 47ac0fb4f2d84898e4d9e7b4dab3c24507a6d503  ← 参数：左填充到 32 字节
```

选择器**不需要查表**，可以用文档里的 [web3_sha3](#web3-sha3) 方法现场推导（`web3_sha3` 返回的就是 Keccak-256，注意它*不是*标准化的 SHA3-256）：

```shell
# keccak256("balanceOf(address)")，输入要先转成 ASCII 的十六进制
curl -s -H "Content-Type: application/json" -X POST \
  --data '{"jsonrpc":"2.0","method":"web3_sha3","params":["0x62616c616e63654f66286164647265737329"],"id":1}' \
  https://ethereum-rpc.publicnode.com
```

实测返回：

```json
{"jsonrpc":"2.0","result":"0x70a08231b98ef4ca268c9cc3f6b4590e4bfec28280db06bb5d45e689f2a360be","id":1}
```

取前 4 字节 → `0x70a08231`。同样地，`decimals()` → `0x313ce567`，事件 `Transfer(address,address,uint256)` → `0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef`（实测，三者均验证通过）。

参数编码规则（完整规则见 [Solidity ABI 规范](https://docs.soliditylang.org/en/latest/abi-spec.html)）：

- 每个参数占 32 字节（64 个十六进制字符）
- `uint256` / `int256`：大端序，正数左侧补 0，负数左侧补 `ff`（二进制补码）
- `address`：20 字节，左侧补 12 个零字节
- `bool`：`…0001` 或 `…0000`
- `bytes32`：右对齐，右侧补零
- 变长类型（`string`、`bytes`、数组）：先放一个 32 字节的**偏移量**指向数据区，数据区再放长度 + 内容

#### 解码返回值

`eth_call` 的返回同样按 32 字节切分。实测 USDT 的 `balanceOf`：

```json
{"result":"0x0000000000000000000000000000000000000000000000000020a1b4f32940f6"}
```

`0x0020a1b4f32940f6` = 9,184,997,800,493,302。**但这不是 USDT 数量**——USDT 的 `decimals()` 是 6（实测），所以要除以 10⁶，得到 9,184,997,800.49 USDT（约 91.85 亿）。

> **这是 ERC-20 处理里最常见的资金级 bug**：链上所有整数都是「最小单位」，除数由合约自己的 `decimals()` 决定，**不是**固定的 18。ETH 是 18，USDT/USDC 是 6，有些代币是 8 或 0。写死 1e18 的对账系统会在稳定币上差 10¹² 倍。**每次都要调 `decimals()` 查一次并缓存**。

#### eth_getLogs 与 topic 过滤

日志是合约主动发出的事件记录。`eth_getLogs` 的过滤条件有四个字段：`fromBlock`、`toBlock`、`address`、`topics`。

`topics` 是个数组，**位置敏感**，规则是：

- `topics[0]` = 事件签名的 keccak256（除非事件声明了 `anonymous`）
- `topics[1..3]` = 被 `indexed` 修饰的参数，每个占一个 32 字节槽。`indexed` 是 **Solidity 事件声明里的关键字**（`event Transfer(address indexed from, address indexed to, uint256 value)`），所以你在 RPC 返回的 JSON 里看不到它——它决定的是参数落到 `topics` 还是 `data`。真实声明见 [ERC-20 篇 §3](<../进阶/标准/代币标准/ERC-20：同质化代币.md>)，两者如何对应见该篇 §4.1
- 每个位置可以是：一个值（精确匹配）、一个数组（该位置匹配其中任意一个，即「或」）、或 `null`（该位置通配）
- 最多 4 个 topic

一条含主题 `[A, B]` 的日志，会匹配这些过滤器：

| 过滤器 | 含义 |
| --- | --- |
| `[]` | 任何内容 |
| `[A]` | A 在第一个位置（之后任意） |
| `[null, B]` | 第一个位置任意，且 B 在第二个位置 |
| `[A, B]` | A 在第一个位置，且 B 在第二个位置 |
| `[[A, B], [A, B]]` | （A 或 B）在第一个位置，且（A 或 B）在第二个位置 |

**对账场景的真实查询形态**就是「只看某个地址的进出账」：`topics = [Transfer签名, [该地址左填充, null], [该地址左填充, null]]`。实测（区块 26,636,585，USDT 合约，只看转出方 `0xf8187396b02917730870cd7771e15dc9395fe503`）：

```shell
curl -s -H "Content-Type: application/json" -X POST --data '{
  "jsonrpc":"2.0","id":1,"method":"eth_getLogs",
  "params":[{"fromBlock":"0x1967129","toBlock":"0x1967129",
             "address":"0xdac17f958d2ee523a2206206994597c13d831ec7",
             "topics":["0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef",
                       "0x000000000000000000000000f8187396b02917730870cd7771e15dc9395fe503"]}]
}' https://ethereum-rpc.publicnode.com
```

同一个区块、同样带 `address` 和 `topics[0]` 过滤时有 198 条 USDT Transfer；再加上转出方这一个 topic 后**只剩 2 条**：

```json
{
  "address": "0xdac17f958d2ee523a2206206994597c13d831ec7",
  "topics": [
    "0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef",
    "0x000000000000000000000000f8187396b02917730870cd7771e15dc9395fe503",
    "0x000000000000000000000000899e0253c312ab62fb56cd2046efde850b8198a1"
  ],
  "data": "0x00000000000000000000000000000000000000000000000000000000000dc9cd",
  "blockNumber": "0x1967129",
  "transactionHash": "0x93ae3b9fe8d67562b206e9c70c7074c96035553d9912995445962014b39134b3",
  "transactionIndex": "0x2",
  "blockHash": "0x8ab14e988493a6f42f2775753a5094fd3bb26512377de7d302412c78bd451e35",
  "logIndex": "0x0",
  "removed": false,
  "blockTimestamp": "0x6b215be3"
}
```

逐字段读一遍，这条日志就说清了整个读路径：

- `topics[1]` / `topics[2]` 是 `Transfer` 的 `from` / `to`（都是 `indexed`，所以进 topic 而不是 data），低 20 字节才是地址
- `data` = `0xdc9cd` = 903,629，除以 10⁶（USDT decimals）= **0.903629 USDT**
- `removed: false` — **这个字段是 reorg 的信号**。链重组后原来那条日志会以 `removed: true` 再出现一次，你的对账逻辑必须能撤销已入账的记录
- `blockTimestamp` — **规范里没有这个字段**，是 reth 的扩展。这提醒你别把返回对象当成封闭结构去反序列化（见 [§7.6](#pitfall-client-diff)）
- `(blockHash, logIndex)` 才是日志的**全局唯一主键**，`transactionHash` 不唯一（一笔交易可以发多条日志）

#### 读存储槽：eth_getStorageAt

`eth_getStorageAt` 绕过 ABI，直接读状态树的某个槽位。实测 USDT 合约的 0 号槽：

```json
{"result":"0x000000000000000000000000c6cde7c39eb2f0f0095f41570af89efc2c1ea828"}
```

低 20 字节 `0xc6cde7c39eb2f0f0095f41570af89efc2c1ea828` 就是这个合约的 owner 地址。**这个结论可以交叉验证**：用上文 ABI 编码的办法推出 `owner()` 的选择器是 `0x8da5cb5b`，然后 `eth_call` 它——实测返回 `0x000000000000000000000000c6cde7c39eb2f0f0095f41570af89efc2c1ea828`，与直接读槽 0 完全一致。

> **为什么这件事值得练**：读存储槽和调 getter 是同一份数据的两条路。当合约没提供 getter、或者你想验证「我猜的存储布局对不对」时，就用这种交叉验证——两条路结果一致，说明布局猜对了。这也是[智能合约安全](../以太坊技术栈/智能合约/智能合约安全.md)里审查代理合约存储冲突的基本手法。

槽位怎么算，取决于 Solidity 的存储布局。以这个合约为例：

```solidity
contract Storage {
    uint pos0;                          // 槽 0
    mapping(address => uint) pos1;      // 槽 1（映射本身不占空间，元素散列存放）
    constructor() {
        pos0 = 1234;
        pos1[msg.sender] = 5678;
    }
}
```

读 `pos0` 很简单，直接查槽 `0x0`：

```shell
curl -X POST --data '{"jsonrpc":"2.0","method":"eth_getStorageAt","params":["0x295a70b2de5e3953354a6a8344e616ed314d7251","0x0","latest"],"id":1}' localhost:8545
{"jsonrpc":"2.0","id":1,"result":"0x00000000000000000000000000000000000000000000000000000000000004d2"}
```

`0x4d2` = 1234。读映射（mapping）里的元素就复杂一些，位置按这个公式算：

```
keccak(LeftPad32(key, 0), LeftPad32(map position, 0))
```

所以要读 `pos1["0x391694e7e0b0cce554cb130d723a9d27458f9298"]`，需要：

```
keccak(
  "000000000000000000000000391694e7e0b0cce554cb130d723a9d27458f9298" +
  "0000000000000000000000000000000000000000000000000000000000000001"
)
= 0x6661e9d6d8b923d5bbaab1b96e1dd51ff6ea2a93520fdc9eb75d059238b8c5e9
```

然后：

```shell
curl -X POST --data '{"jsonrpc":"2.0","method":"eth_getStorageAt","params":["0x295a70b2de5e3953354a6a8344e616ed314d7251","0x6661e9d6d8b923d5bbaab1b96e1dd51ff6ea2a93520fdc9eb75d059238b8c5e9","latest"],"id":1}' localhost:8545
{"jsonrpc":"2.0","id":1,"result":"0x000000000000000000000000000000000000000000000000000000000000162e"}
```

`0x162e` = 5678。

> **什么时候用它**：合约没给 getter、或者 getter 太贵、或者你要读的是没写 `public` 的私有变量（Solidity 的 `private` 只是不给合约外部调用，**链上数据全是公开的**）。存储布局细节见[帕特里夏默克尔前缀树](../进阶/数据结构和编码/帕特里夏默克尔前缀树.md)，以及 [Alchemy 的存储布局文档](https://docs.alchemy.com/docs/smart-contract-storage-layout)。

### 4.2 写路径：本地签名 → 广播 → 轮询收据 {#write-path}

写路径只有一条正解，分四步：

```
① 构造交易对象（含 chainId、nonce、EIP-1559 费用字段）
② 在【本地】用私钥签名 → 得到 raw transaction（RLP/SSZ 编码的字节串）
③ eth_sendRawTransaction 广播 → 立即返回交易哈希（≠ 已上链）
④ 轮询 eth_getTransactionReceipt 直到非 null → 看 status 判断成败
```

第 ② 步是全部安全性的所在：**私钥永远不出你的进程，节点从头到尾只见到签好名的字节**。签名本身就是授权，谁拿到 raw transaction 都能广播，但没人能改它一个字节（改了签名就失效）。

#### 为什么不能用 eth_sign / eth_sendTransaction

规范里有 [eth_sign](#eth-sign)、[eth_signTransaction](#eth-signtransaction)、[eth_sendTransaction](#eth-sendtransaction) 三个方法，它们让**节点**替你签名。这要求私钥存在节点上且处于解锁状态——等于把资金托管给一个默认无鉴权的 HTTP 端口。这三个方法在生产环境**绝对不能用**，本文 [§8.5](#dangerous-methods) 保留它们只是为了让你认出来并躲开。

实测印证：`eth_accounts` 在公共节点上返回 `[]`——节点根本不管账户。

#### nonce：写路径唯一的状态

`nonce` 是发送方账户的交易序号，从 0 开始严格递增。它是以太坊保证交易顺序和幂等的机制：

- 用 `eth_getTransactionCount(addr, "latest")` 拿下一个可用 nonce
- **同一个 nonce 发两笔，只会有一笔上链**——这就是「加速」和「取消」的原理：用相同 nonce、更高 `maxFeePerGas` 重发一笔。节点的交易池按此规则替换，最终由区块构建者挑选费高的那笔（合并后已经没有矿工，见 [§8.6 区块对象](#block-object) 的 `miner` 字段说明）
- **取消交易** = 用相同 nonce 发一笔 `to` 为自己、`value` 为 0 的交易把它顶掉
- nonce 卡住（前面某笔一直不上链）会**阻塞该账户所有后续交易**，这是链上系统最经典的故障模式。监控里必须有「最老 pending 交易的年龄」这个指标

> **坑**：`latest` 和 `pending` 拿到的 nonce 可能不同。用 `latest` 会漏掉你自己刚发出还没上链的交易，导致 nonce 重复；用 `pending` 在多节点负载均衡下会读到不一致的交易池。**正确做法是自己维护 nonce**，只在启动时用 RPC 校准一次。

#### 轮询收据，以及什么时候才算「成了」

`eth_sendRawTransaction` 返回哈希之后，交易处于四种状态之一：还在交易池、被打包进区块、被 reorg 掉、彻底失败。唯一的判断依据是 `eth_getTransactionReceipt`：

- 返回 `null` → 还没上链（或已被丢弃）。**注意区分这两种情况需要额外查交易池**
- `status: "0x1"` → 执行成功
- `status: "0x0"` → 执行失败（revert），但**交易已上链且已扣 Gas**
- 合约创建交易 → `contractAddress` 字段给出新合约地址，`to` 为 `null`

**上链 ≠ 最终确定。** 收据出现后仍可能被 reorg 掉。资金相关的确认必须等到 `finalized`（约 2 个 epoch ≈ 12.8 分钟），或者按业务风险等 N 个区块确认。这是链上和传统支付清算最本质的区别——详见[弱主观性](../基础主题/共识机制/权益证明%20(PoS)/弱主观性.md)和 [Gasper](../基础主题/共识机制/权益证明%20(PoS)/Gasper.md)。

#### 交易类型

`type` 字段决定了交易对象的编码和费用字段。实测一个真实主网区块（26,636,605）里 363 笔交易的类型分布：

| type | 名称 | 实测笔数 | 费用字段 |
| --- | --- | --- | --- |
| `0x0` | Legacy（传统） | 34 | `gasPrice` |
| `0x1` | EIP-2930 访问列表 | 0 | `gasPrice` + `accessList` |
| `0x2` | **EIP-1559 动态费用** | **325** | `maxFeePerGas` + `maxPriorityFeePerGas` |
| `0x3` | EIP-4844 blob 交易 | 1 | 上述 + `maxFeePerBlobGas`、`blobVersionedHashes` |
| `0x4` | EIP-7702 set-code 交易 | 3 | 同 0x2 + `authorizationList` |

主流是 `0x2`。新代码一律发 `0x2`，但**读取历史数据时必须能处理 `0x0`**——见 [§6.3](#legacy-vs-1559)。

## 5. 动手演练 {#walkthroughs}

### 演练一：零安装读主网（全部实测可复现）{#walkthrough-read}

只需要 curl 和一个公共 RPC 端点，**不需要跑节点、不需要私钥、不需要花一分钱**。做完你会读到真实的主网数据。

> **关于公共端点**：本文用 `https://ethereum-rpc.publicnode.com`（实测 2026-12-15 可用，节点为 `reth/v2.12.1`）。公共端点会限流、会裁剪历史、随时可能变——实测 `https://cloudflare-eth.com`（本库其他篇目里出现过的端点）第一次调 `eth_chainId` 正常，紧接着第二次调 `eth_blockNumber` 就返回了 `{"code":-32046,"message":"Cannot fulfill request"}`；`https://rpc.ankr.com/eth` 现在则要求 API key。生产环境请用[节点即服务](../基础主题/节点和客户端/节点即服务.md)或自建节点。

先设个变量，后面都用它：

```shell
RPC=https://ethereum-rpc.publicnode.com
rpc() { curl -s -H "Content-Type: application/json" -X POST --data "$1" "$RPC"; }
```

> `curl --data` 会把 Content-Type 设成 `application/x-www-form-urlencoded`，有些节点会因此报错，所以上面统一手动加了 `-H "Content-Type: application/json"`。

#### 第 1 步：确认连的是哪条链、哪个客户端

```shell
rpc '{"jsonrpc":"2.0","method":"eth_chainId","params":[],"id":1}'
rpc '{"jsonrpc":"2.0","method":"web3_clientVersion","params":[],"id":1}'
rpc '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}'
rpc '{"jsonrpc":"2.0","method":"eth_syncing","params":[],"id":1}'
```

实测输出：

```json
{"jsonrpc":"2.0","result":"0x1","id":1}
{"jsonrpc":"2.0","result":"reth/v2.12.1-749867f/x86_64-unknown-linux-gnu","id":1}
{"jsonrpc":"2.0","result":"0x1967156","id":1}
{"jsonrpc":"2.0","result":false,"id":1}
```

**这说明了什么**：`0x1` = 主网（对照 [chainlist.org](https://chainlist.org)：`1` 主网、`11155111` Sepolia、`560048` Hoodi）。`0x1967156` = 26,636,630，就是当前链头高度。`eth_syncing` 返回 `false` 表示已同步完成——**注意 `false` 是好事**，返回对象才说明还在追块，那时候查到的数据都不可信。

**第一件事永远是校验 `eth_chainId`**。把主网交易发到测试网、或者反过来，是真实发生过的资金事故。

#### 第 2 步：读余额，并搞清单位

```shell
rpc '{"jsonrpc":"2.0","method":"eth_getBalance","params":["0x47ac0Fb4F2D84898e4D9E7b4DaB3C24507a6D503","latest"],"id":1}'
```

实测：

```json
{"jsonrpc":"2.0","result":"0x60598c8339f731ed6b86","id":1}
```

`0x60598c8339f731ed6b86` = 454,999,067,578,167,206,964,102 **wei**。ETH 有 18 位小数，所以是 **454,999.07 ETH**。

> 注意这一步的入参我写的是 EIP-55 混合大小写地址，节点照样认——**入参不区分大小写**。但**返回**的地址是全小写（第 5、6 步的日志和交易对象里可以看到），两种写法字符串直接比较会失败（见 [§1.4](#unformatted-data-encoding)）。

#### 第 3 步：现场推导一个函数选择器

见 [§4.1](#read-path) 的 `web3_sha3` 例子。这一步的价值在于：以后遇到任何合约、任何函数，你都不需要查表或装工具，用节点自己就能算 selector。

#### 第 4 步：eth_call 读一个 ERC-20 余额

```shell
rpc '{"jsonrpc":"2.0","method":"eth_call","params":[{
  "to":"0xdac17f958d2ee523a2206206994597c13d831ec7",
  "data":"0x70a0823100000000000000000000000047ac0fb4f2d84898e4d9e7b4dab3c24507a6d503"
},"latest"],"id":1}'
```

实测：

```json
{"jsonrpc":"2.0","result":"0x0000000000000000000000000000000000000000000000000020a1b4f32940f6","id":1}
```

再查一次 `decimals()`（selector `0x313ce567`）：

```json
{"jsonrpc":"2.0","result":"0x0000000000000000000000000000000000000000000000000000000000000006","id":1}
```

→ decimals = 6，所以余额 = 9,184,997,800,493,302 ÷ 10⁶ = **9,184,997,800.49 USDT**。

**这一步走完了完整的读路径**：拼 selector → 左填充地址 → eth_call → 按 decimals 解码。整个稳定币对账 demo 的读侧，就是把这个模式循环几百个地址、几百个合约。

#### 第 5 步：eth_getLogs 抓真实转账

见 [§4.1](#read-path)，那里有完整命令和逐字段解读。这里补一个**必须知道的量级**——同样是 USDT 的 Transfer 事件，只带 `topic0` 过滤，实测响应体积：

| 区块跨度 | 命中条数 | 响应体积 |
| --- | --- | --- |
| 1 个区块 | 280 | 178 KB |
| 10 个区块 | 1,371 | 872 KB |
| 100 个区块 | 12,117 | **7.7 MB** |
| 1,000 个区块 | — | **curl 120 秒都没拉完** |

每条日志稳定在 636 字节，所以体积是线性增长的。**一个热门 ERC-20、1000 个区块，就是几十 MB 的 JSON。** 详见 [§7.2](#pitfall-getlogs)。

#### 第 6 步：验证一笔交易的完整生命周期

拿第 5 步日志里的 `transactionHash` 反查：

```shell
rpc '{"jsonrpc":"2.0","method":"eth_getTransactionByHash","params":["0x93ae3b9fe8d67562b206e9c70c7074c96035553d9912995445962014b39134b3"],"id":1}'
```

实测（节选）：

```json
{
  "type": "0x0",
  "chainId": "0x1",
  "nonce": "0x8",
  "from": "0xf8187396b02917730870cd7771e15dc9395fe503",
  "to": "0xdac17f958d2ee523a2206206994597c13d831ec7",
  "value": "0x0",
  "gas": "0xd9c2",
  "gasPrice": "0xa4f1b0ba",
  "maxPriorityFeePerGas": null,
  "maxFeePerGas": null,
  "v": "0x25",
  "r": "0x34c34b44d44d5900998282df50b5d3ec3eb9b1b424ce205ee63999191453eb4a",
  "s": "0x132f2eca15d976dfc37547a8d2e62d3a566abd1a606536fe5a47f598570f4db3"
}
```

再查收据：

```json
{"status":"0x1","blockNumber":"0x1967129","gasUsed":"0xb411","effectiveGasPrice":"0xa4f1b0ba",
 "cumulativeGasUsed":"0x15821","type":"0x0","contractAddress":null,"logs":["…"]}
```

（为省篇幅略去了 `transactionHash`、`blockHash`、`logsBloom` 等字段，`logs` 数组里实际是那 1 条 Transfer 日志的完整对象，形态见 [§4.1](#read-path)。）

**这说明了什么**：这是一笔 `type 0x0` 的传统交易，所以 `maxFeePerGas` 和 `maxPriorityFeePerGas` 都是 **`null`**，只有 `gasPrice`（= 2,767,302,842 wei ≈ 2.77 gwei），且 `effectiveGasPrice` 与 `gasPrice` 相等。`value` 是 `0x0`——转 USDT 不动 ETH，价值全在 `input` 的 ABI 编码里。`gasUsed` = 46,097，比纯转账的 21,000 多，因为执行了合约逻辑。

**代码里必须处理 `maxFeePerGas: null`**，否则一读历史交易就 NPE。

#### 第 7 步：批量请求

```shell
rpc '[{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1},
      {"jsonrpc":"2.0","method":"eth_chainId","params":[],"id":2},
      {"jsonrpc":"2.0","method":"net_version","params":[],"id":3}]'
```

实测：

```json
[{"jsonrpc":"2.0","id":1,"result":"0x1967157"},
 {"jsonrpc":"2.0","id":2,"result":"0x1"},
 {"jsonrpc":"2.0","id":3,"result":"1"}]
```

**注意最后两个**：同一条链的 ID，`eth_chainId` 返回十六进制 `"0x1"`，`net_version` 返回十进制字符串 `"1"`。两个方法都对，但**编码不同**——这是规范的历史包袱，混用会出诡异 bug。

数组形式就是批量请求，一次往返发多个调用，靠 `id` 配对。是否支持、单次上限多少，各端点不同（见 [§7.5](#pitfall-batch)）。

### 演练二：写路径（需要 Foundry）{#walkthrough-write}

> **本节命令未在本文写作环境实测**（本机没有 Foundry 工具链）。命令形态依据 [Foundry 文档](https://book.getfoundry.sh/) 和 [开发网络](../以太坊技术栈/开发网络.md)，请你本地跑通后再信。

**为什么写路径不能只用 curl**：第 ② 步签名需要 keccak256 哈希 + secp256k1 椭圆曲线运算。curl 只能拼 JSON，做不了密码学。所以要么用库（Go 的 `go-ethereum`、Python 的 `eth_account`、JS 的 `ethers`），要么用 `cast`（Foundry 自带）。**这个限制本身就是那一课的重点**：签名必须在能算密码学的地方做，而那个地方应该是你自己的进程，不是节点。

用 [anvil](https://book.getfoundry.sh/anvil/) 起一条本地链（[职业规划 3.12](../Web3%20职业规划.md) 的 M1–6 就是用本地 devnet 替代主网全节点）：

```shell
anvil    # 默认监听 127.0.0.1:8545，chainId 31337
```

启动时它会打印 10 个已注资的测试账户和对应私钥。取第一个，然后：

```shell
# ① + ② 本地签名，输出 raw transaction（不广播）
RAW=$(cast mktx 0x70997970C51812dc3A010C7d01b50e0d17dc79C8 \
        --value 0.1ether \
        --rpc-url http://127.0.0.1:8545 \
        --private-key 0xac0974bec39a17e36ba4a6b4d238ff944bacb478cbed5efcae784d7bf4f2ff80)

# ③ 用 curl 广播——这一步才是 JSON-RPC
curl -s -H "Content-Type: application/json" -X POST \
  --data "{\"jsonrpc\":\"2.0\",\"method\":\"eth_sendRawTransaction\",\"params\":[\"$RAW\"],\"id\":1}" \
  http://127.0.0.1:8545

# ④ 拿返回的哈希轮询收据
curl -s -H "Content-Type: application/json" -X POST \
  --data '{"jsonrpc":"2.0","method":"eth_getTransactionReceipt","params":["<上一步的哈希>"],"id":1}' \
  http://127.0.0.1:8545
```

`cast mktx` 和 `cast send` 的区别：`mktx` 只签名并打印 raw 字节，`send` 签名后直接广播。用 `mktx` + curl 是为了**把签名的 RPC 调用两步显式拆开**——这正是本演练要你看清的东西。

部署合约同理，只是 `to` 留空、`data` 填「创建字节码 + 构造函数参数」。实践中用 `forge create` 最省事，它会替你编译、部署并打印合约地址：

```shell
forge create src/Storage.sol:Storage --rpc-url http://127.0.0.1:8545 --private-key $PK
```

部署完，合约地址就在收据的 `contractAddress` 字段里（`to` 为 `null`）。之后就能用演练一的 `eth_call` / `eth_getLogs` 读它了——**读写两条路径在这里接上**。

> **原 ethereum.org 页面这里有一个用 `geth --dev` + `solc 0.4.20` 部署 `Multiply7` 合约的演练。** 本文把它换掉了，因为那套在 2026 年跑不通：Solidity 0.4.20 需要专门装老版本编译器；`web3.sha3` 在新版 web3.js 里已改名 `web3.utils.keccak256`；合约签名 `function multiply(uint) returns (uint)` 缺 `public` 可见性修饰符，0.5+ 直接编译失败；交易用的是 `eth_sendTransaction`（要求节点持私钥解锁账户，见 [§8.5](#dangerous-methods)）；而且原文的地址前后不一致——部署用 `0x9b1d35635cc34752ca54713bb99d38614f63c955`，交互却换成 `0xeb85a5557e5bdc18ee1934a89d8bb402398ee26a` / `0x6ff93b4b46b41c0c3c9baee01c255d3b4675963d`。它教的费用模型也还是 `gasPrice` 单字段，没有 EIP-1559。
>
> 那次演练里唯一仍然值得记住的，是**函数选择器和事件 topic 的推导方式**——本文已经用 `web3_sha3` 在 [§4.1](#read-path) 和 [§5 第 3 步](#walkthrough-read) 重做了一遍，而且是对着真实主网合约做的。

## 6. 费用与 Gas：EIP-1559 实测验算 {#eip1559}

这是原文档最大的时代缺口——通篇没有 `maxFeePerGas` 一个字。费用模型在 2021 年伦敦升级后就换了；实测抽样的那一个主网区块里，363 笔交易有 325 笔（89.5%）是 `type 0x2`。

### 6.1 三个字段的算式 {#fee-formula}

一笔 EIP-1559 交易，你填两个字段：

- **`maxPriorityFeePerGas`**（小费）— 愿意额外付给验证者的部分，直接决定你的交易被打包的优先级
- **`maxFeePerGas`**（上限）— 你愿意为每单位 Gas 支付的**总价天花板**

区块头里还有一个你填不了、由协议算出来的：

- **`baseFeePerGas`**（基础费）— 每个区块动态调整，**这部分被销毁**，不给任何人

结算时：

```
effectiveGasPrice = baseFeePerGas + min(maxPriorityFeePerGas, maxFeePerGas - baseFeePerGas)
预付上限        = maxFeePerGas × gas + value   ← 从余额里先冻结这么多；gas 是交易的 Gas 上限
实付            = effectiveGasPrice × gasUsed   ← gasUsed 来自收据，≤ gas
退款            = 预付上限 - 实付
约束            = baseFeePerGas + maxPriorityFeePerGas ≤ maxFeePerGas，否则交易直接不被接受
```

**注意 `gas`（上限，交易里填的）和 `gasUsed`（实际用量，收据里给的）是两个不同的数**——混用会把退款算错一个量级，见下面的实测。

**主网实测验算**（交易 `0x9e456510a5b69358222fc33782747708b48ffa7abd621d7663aa3d705d785b31`，区块 26,636,605）：

| 字段 | 十六进制 | wei | gwei |
| --- | --- | --- | --- |
| `baseFeePerGas`（区块头） | `0x33a643c1` | 866,534,337 | 0.87 |
| `maxPriorityFeePerGas` | `0xd09dc300` | 3,500,000,000 | 3.50 |
| `maxFeePerGas` | `0x10e5d4642` | 4,535,961,154 | 4.54 |
| `effectiveGasPrice`（收据） | `0x1044406c1` | 4,366,534,337 | 4.37 |
| `gas`（Gas 上限，交易里填的） | `0x9a2e8` | 631,528 | — |
| `gasUsed`（实际用量，收据里给的） | `0x61694` | 398,996 | — |
| `value`（转账金额） | `0x0` | 0 | — |

验算，分三段看：

```
① 单价：866,534,337 + 3,500,000,000 = 4,366,534,337  ✓ 与 effectiveGasPrice 完全相等

② 实付 = effectiveGasPrice × gasUsed
       = 4,366,534,337 × 398,996 = 1,742,229,734,325,652 wei = 0.001742 ETH
   这笔钱拆成两份，去向完全不同：
     ├ 销毁的基础费 = 866,534,337   × 398,996 =   345,743,734,325,652 wei = 0.000346 ETH（不给任何人）
     └ 给验证者的小费 = 3,500,000,000 × 398,996 = 1,396,486,000,000,000 wei = 0.001396 ETH

③ 预付上限 = maxFeePerGas × gas + value
           = 4,535,961,154 × 631,528 + 0 = 2,864,586,475,663,312 wei = 0.002865 ETH
   真实退款 = 预付上限 - 实付 = 1,122,356,741,337,660 wei = 0.001122 ETH
   退款来自两个独立原因：
     ├ Gas 没用满     = maxFeePerGas × (gas - gasUsed)  = 1,054,756,119,061,928 wei = 0.001055 ETH（占 94%）
     └ baseFee buffer = (maxFeePerGas - effectiveGasPrice) × gasUsed = 67,600,622,275,732 wei = 0.000068 ETH（占 6%）
```

**注意 ② 和 ③ 的层级**：销毁的基础费和给验证者的小费是**实付**的两个组成部分，不是退款的组成部分。把资金流讲反在链下系统里就是账不平。

这笔交易的 Gas 上限是 631,528，实际只用了 398,996（**36.8% 没用上**），所以退款的大头来自「没用满」而不是「buffer」。`maxFeePerGas - baseFeePerGas - maxPriorityFeePerGas` = 0.169 gwei，是钱包留的 **baseFee 上涨缓冲**：交易在交易池里等的时候 baseFee 可能涨，buffer 让它仍能被接受。**buffer 留太小 → 交易卡住；留太大 → 只是多冻结一点余额，结算时退回**。

### 6.2 怎么拿到当前该填多少 {#fee-estimation}

| 方法 | 返回 | 实测值 |
| --- | --- | --- |
| [eth_gasPrice](#eth-gasprice) | 单个数值，「一个能用的单价」，不区分 base 和 tip | `0x3a19acf2` = 974,761,202 wei ≈ 0.97 gwei |
| `eth_maxPriorityFeePerGas` | 单个数值，建议的小费 | `0x31` = **49 wei** |
| `eth_feeHistory` | 最近 N 个区块的 baseFee 数组 + 各分位数的实际小费 | 见下 |

`eth_feeHistory` 请求最近 3 个区块的 50/90 分位小费（`params: ["0x3","latest",[50,90]]`），实测返回：

```json
{"oldestBlock":"0x1967259",
 "baseFeePerGas":["0x28c9e0c3","0x287bd914","0x2490c94f","0x277517ed"],
 "reward":[["0xbebc200","0x77359400"],["0x2faf080","0x59682f00"],["0x2faf080","0x77359400"]]}
```

换算：baseFee 依次为 684,318,915 / 679,205,140 / 613,468,495 / 661,985,261 wei（**4 个值对应 3 个区块**——按规范末尾多给一个，是下一个区块的预估 baseFee）；p50 小费 200,000,000 / 50,000,000 / 50,000,000 wei（0.05–0.2 gwei）；p90 小费 2,000,000,000 / 1,500,000,000 / 2,000,000,000 wei（1.5–2.0 gwei）。

> **一个必须知道的坑**：同一时刻、同一个节点，`eth_maxPriorityFeePerGas` 说小费给 **49 wei** 就够，而 `eth_feeHistory` 的 p50 说实际被打包的交易给的是 **50,000,000 wei**——相差约 100 万倍。照前者填，交易极可能长期躺在交易池里不上链。**正确做法是用 `eth_feeHistory` 的分位数自己算**，比如「p50 小费 + 2× 当前 baseFee 作为 `maxFeePerGas`」，不要直接信 `eth_maxPriorityFeePerGas`。
>
> 这两个方法都不在本文 §8 的方法列表里——原 ethereum.org 页面就没收录，属于本文相对上游的一处缺口。它们在 [execution-apis 规范](https://github.com/ethereum/execution-apis)中，以上实测确认公共端点支持。

### 6.3 legacy 与 1559 的字段差异 {#legacy-vs-1559}

实测对照（都是同一天的主网真实交易）：

| | `type 0x0`（legacy） | `type 0x2`（EIP-1559） |
| --- | --- | --- |
| `gasPrice` | `0xa4f1b0ba`（2,767,302,842） | `0x1044406c1`（**等于 effectiveGasPrice**） |
| `maxFeePerGas` | **`null`** | `0x10e5d4642` |
| `maxPriorityFeePerGas` | **`null`** | `0xd09dc300` |
| `effectiveGasPrice`（收据） | 等于 `gasPrice` | `baseFee + priorityFee` |
| 实测占比（同一个区块共 363 笔） | 34 / 363 = 9.4% | 325 / 363 = 89.5% |

余下 4 笔是 `type 0x3` blob 交易（1 笔 = 0.3%）和 `type 0x4` set-code 交易（3 笔 = 0.8%）。这只是**单个区块**的抽样，不是全网统计，但足以说明主流是 `0x2`。

两个必须处理的点：

1. **legacy 交易的 1559 字段是 `null`，不是 0。** 反序列化时用可选类型，别用默认值。
2. **`type 0x2` 的交易里 `gasPrice` 字段仍然存在**，值是 `effectiveGasPrice`。这是为了向后兼容——很多老库只读 `gasPrice`。所以**读费用时优先用收据的 `effectiveGasPrice`**，它在两种类型下都是「实际每单位 Gas 付了多少」，语义统一。

### 6.4 eth_estimateGas 的陷阱 {#estimategas-trap}

`eth_estimateGas` 估的是**上限**，不是精确值。实测两个对照：

| 交易 | 返回 | 十进制 |
| --- | --- | --- |
| 转到普通 EOA | `0x5208` | **21,000**（协议规定的纯转账固定成本） |
| 转到 `0x0000…0001`（ecrecover 预编译合约） | `0x5f12` | 24,338 |

第二行说明：**21,000 只是「什么都不执行」的底价**。目标是合约（哪怕是预编译）就会加上执行成本。别把 21000 写进代码当常量。

其他坑：

- 估算基于**当前状态**，等交易真上链时状态可能变了，实际需要更多 Gas → 通常加 10–20% buffer
- 未指定 gas 上限时，Geth 以待处理区块的 gas 上限为上限；**所需 Gas 超过该上限时，返回的估算值可能不足以执行这笔交易**
- 估算会**真的在 EVM 里跑一遍**，所以交易要 revert 的话，`eth_estimateGas` 也会失败并带上 revert reason——这反而是个免费的「预执行检查」，发交易前先调一次能提前发现问题

## 7. 工程坑清单 {#pitfalls}

这一节的每一条都是实测出来的，或者会在生产上直接造成故障。

### 7.1 公共 RPC 不是归档节点 {#pitfall-archive}

实测：

| 调用 | 结果 |
| --- | --- |
| `eth_getBalance(addr, "latest")` | ✓ 正常 |
| `eth_getBalance(addr, "0x1967000")` — **仅 342 个区块之前** | ✗ `-32602 "Archive requests require a personal token"` |
| `eth_getBalance(addr, "earliest")` | ✗ 同上 |
| `eth_getCode(WETH, "0x5daf3b")` — 区块 6,139,707，**上游文档示例用的就是这个高度** | ✗ `-32602 "Archive requests require a personal token"` |
| `eth_getBlockByNumber("0xec82e0" = 15,500,000, false)` | **✓ 正常返回**（285 笔交易）——比链头早 1113 万个区块 |
| `eth_getBlockByNumber("0xec82df" = 15,499,999, false)` | ✗ `4444 "pruned history unavailable: requested 15499999, earliest available 15500000"` |
| `eth_getBlockByNumber("0x100000" = 1,048,576, false)` | ✗ 同上（`requested 1048576, earliest available 15500000`） |

**关键区别在于「历史状态」和「历史数据」是两回事**：

- **历史数据**（区块头、区块体、交易、收据）是只追加的文件，全节点会保留一段。这个端点的保留边界实测精确落在 **15,500,000**：该区块查得到，前一个区块（15,499,999）就被裁剪了
- **历史状态**（某个高度上每个账户的余额、每个合约的存储）是一棵会被覆写的树，全节点**只保留最新的一份**。查任意历史高度的状态需要[归档节点](../基础主题/节点和客户端/归档节点.md)

所以「查 342 个区块前的余额」失败，而「查 1113 万个区块前的区块体」成功——不是矛盾，是两类数据。边界也不是「多久之前」，而是「哪一类」。

**对做对账/索引的人**：这意味着**你不能靠回放历史状态来对账**，只能靠 `eth_getLogs` 把事件流增量攒下来自己维护账本。这也是为什么 [§4.1](#read-path) 的读路径以 `eth_getLogs` 为核心而不是 `eth_getBalance`。

> 顺带一个教训：**公共端点的错误消息不一定准确。** `eth_getLogs` 跨度开到 20,000 个区块时（起点仍远在 15,500,000 之后），它同样回「Archive requests require a personal token」——真实原因是跨度超限，跟归档无关。别照着 message 去猜根因。

### 7.2 eth_getLogs 必须分页 {#pitfall-getlogs}

[§5 第 5 步](#walkthrough-read) 的实测体积表说明了一切：单个热门 ERC-20，100 个区块 = 7.7 MB，1000 个区块拉 120 秒都拉不完。

分页策略：

1. **按区块跨度切**，从一个小区间开始（比如 10 块），成功了再指数扩大，失败/超时就减半重试
2. **别按固定跨度硬编码**。日志密度随合约和网络拥堵剧烈变化——同样是 100 个区块，USDT 有 12,117 条，冷门合约可能 0 条
3. **各家 RPC 的跨度上限不同且会变**，且超限时的报错千奇百怪（见 §7.1 末尾）。把上限做成配置项，不要写死
4. **游标用 `(blockNumber, logIndex)`**，不要用 `transactionHash`——一笔交易能发多条日志
5. 全量历史回填时，`eth_getLogs` 会很慢。真要扫全链，考虑[数据与分析](数据与分析/数据与分析.md)里的索引服务，或者直接跑归档节点

### 7.3 区块参数决定缓存策略 {#pitfall-blocktag}

见 [§1.5](#block-parameter) 的表。落到工程上：

- **能永久缓存**：`finalized` 区块的任何结果、指定区块号的任何结果
- **不能缓存**：`latest`、`pending`
- **可短期缓存**：`safe`

以及一个隐蔽的 bug 来源：**同一个业务操作里的多个查询要用同一个区块高度**。先查 `eth_getBalance(latest)` 再查 `eth_getTransactionCount(latest)`，两次 `latest` 之间可能已经出了新区块，于是你拿到的是两个不同世界的数据，nonce 就会错。正确做法是先 `eth_blockNumber` 固定一个高度 N，后续全部显式传 `N`。

### 7.4 filter 轮询 vs eth_subscribe {#pitfall-subscribe}

监听新事件有两条路：

| | **filter 系列**（`eth_newFilter` + `eth_getFilterChanges` 轮询） | **`eth_subscribe`**（WebSocket） |
| --- | --- | --- |
| 传输 | HTTP 可用 | 只能 WebSocket / IPC |
| 模型 | 拉：过滤器状态存在**节点内存里** | 推：服务端主动发 |
| 失效 | **长时间不轮询会自动超时**，过滤器被静默删除 | 连接断了就断，需重连 |
| 多节点 | **致命**：过滤器 ID 只在创建它的那个节点上有效 | 无此问题 |

filter 的第二个缺陷在真实部署里几乎必踩：如果你的 HTTP 请求经过负载均衡打到多个节点，`eth_newFilter` 在节点 A 上创建了 ID `0x1`，下一次 `eth_getFilterChanges` 被路由到节点 B，节点 B 上没有这个 ID → 报错或返回空。**要么用粘性会话，要么干脆别用 filter**。

现代做法：WebSocket 上用 `eth_subscribe`，或者直接用 `eth_getLogs` 按区块高度轮询（无状态、可水平扩展、断点续传简单）。`eth_getLogs` 轮询的代价是延迟（一个轮询周期）和重复扫描，但对账类场景通常可以接受。

`removed: true` 的日志表示 reorg 撤销，无论用哪种方式都要处理。

> `eth_subscribe` 不在本文 §8 的方法列表里（上游页面也没收录），规范见 [execution-apis](https://github.com/ethereum/execution-apis)。

### 7.5 限流与批量请求 {#pitfall-batch}

公共端点都会限流，实测 `cloudflare-eth.com` 连续两次调用第二次就被拒（`-32046`）。应对：

- **批量请求**：JSON 数组形式一次发多个（[§5 第 7 步](#walkthrough-read) 实测可用）。省往返，但注意各端点对单次批量的条数有上限，且**批量里单个调用失败不会让整批失败**——要逐个检查 `result`/`error`
- **指数退避 + 抖动**：遇到 429 或 `-32046` 时重试，别用固定间隔
- **多端点故障转移**：但注意 [§7.4](#pitfall-subscribe) 说的状态不共享问题，以及不同端点的链头高度可能差一两个区块
- **生产环境自建或用付费服务**：见[节点即服务](../基础主题/节点和客户端/节点即服务.md)

### 7.6 客户端差异 {#pitfall-client-diff}

同一份规范，各家实现有差异。下表区分「本文实测」和「引自上游文档」：

| 现象 | 证据 | 来源 |
| --- | --- | --- |
| `web3_clientVersion` | publicnode 返回 `reth/v2.12.1-…`——**不是** Geth，而上游文档所有示例都写 Geth | 本文实测 |
| `eth_protocolVersion` | 上游说「在 Geth 中不可用」，但 publicnode（reth）返回 `0x5`。**可用性取决于客户端** | 本文实测 |
| 日志对象的扩展字段 | reth 多返回一个 `blockTimestamp`，规范里没有 | 本文实测 |
| `totalDifficulty` 字段 | reth 对合并后的区块**整个字段都不返回**（不是返回 null） | 本文实测 |
| 错误码 | `4444` 是 reth 私有；`-32603` 被复用表示「方法未实现」 | 本文实测 |
| `eth_syncing` 返回字段 | 除规范要求的 `startingBlock`/`currentBlock`/`highestBlock`，Geth 还返回 `healedTrienodes`、`syncedAccounts` 等快照同步字段；Besu 返回 `pulledStates`、`knownStates`。见 [§8.2](#eth-syncing) | **引自上游文档**，本文只实测到 `false`（已同步），未见过这两个客户端的同步中返回 |

**结论：不要把返回对象当成封闭结构反序列化。** 用宽松模式（忽略未知字段），并且只对规范里明确列出的字段做逻辑分支。

### 7.7 地址、哈希与大小写 {#pitfall-case}

见 [§1.4](#unformatted-data-encoding)。补充两条：

- **入库前统一小写**，否则同一个地址会变成两条记录，对账直接崩
- 展示给用户时用 EIP-55 校验和大小写（能检出输入错误），内部计算和比对用小写

### 7.8 别用需要节点持私钥的方法 {#pitfall-private-key}

`eth_sign`、`eth_signTransaction`、`eth_sendTransaction`、`personal_*`、`admin_*`、`debug_*`、`txpool_*` 这些命名空间要么要求节点管账户，要么能泄露交易池信息、要么能直接搞挂节点。**在生产节点上按命名空间白名单启用 RPC**，只开 `eth`、`net`、`web3`，其余全关。各客户端的启动参数见[运行节点](../基础主题/节点和客户端/运行节点.md)。详见 [§8.5](#dangerous-methods)。

## 8. 方法参考手册 {#json-rpc-methods}

从这里开始是查询用的参考资料，不必通读。每个方法保留原锚点，可以直接链接到具体条目。

调用格式统一为：

```shell
curl -H "Content-Type: application/json" -X POST \
  --data '{"jsonrpc":"2.0","method":"<方法名>","params":[…],"id":67}' \
  127.0.0.1:8545
```

URL/IP 和端口必须作为 curl 的最后一个参数（例如 `127.0.0.1:8545`，公共端点则用完整 HTTPS URL）。下文示例为省篇幅省略了 `-H` 和端点。

> **关于示例数据的来源**：本节标了「实测」的输出都是 2026-12-15 打主网得到的真值；其余沿用上游 ethereum.org 的示例值，**其中若干处不符合本文 [§1.4](#conventions) 讲的编码规则**——例如 [eth_getBalance](#eth-getbalance) 示例返回 `"0x0234c8a3397aab58"` 带前导零（QUANTITY 不允许），[eth_sendRawTransaction](#eth-sendrawtransaction) 示例的交易哈希只有 63 个十六进制字符、[eth_getFilterChanges](#eth-getfilterchanges) 示例里的哈希更短（DATA 32 字节必须是 64 个字符）。这些是上游遗留的笔误，真实节点不会这么返回；保留原值是为了和上游对照，不要照着它们的长度去写校验逻辑。

### 8.1 方法速查表 {#method-cheatsheet}

「类别」列沿用 [§3](#gossip-state-history) 的 Gossip / 状态 / 历史 三分法，并补了两个上游没归类的值：**配置**（静态链参数）和**自省**（节点自身状态）。上游那三张清单只覆盖 20 个方法，本表把 43 个全部归了位。

| 方法 | 类别 | 作用 | 层级 |
| --- | --- | --- | --- |
| [eth_chainId](#eth-chainid) | 配置 | 链 ID（十六进制），防重放。静态值，与消息传播无关 | ★ 高频 |
| [eth_blockNumber](#eth-blocknumber) | Gossip | 当前链头高度 | ★ 高频 |
| [eth_syncing](#eth-syncing) | 自省 | 是否在同步；`false` 才是好事 | ★ 高频 |
| [eth_gasPrice](#eth-gasprice) | 历史 | 当前 Gas 单价估算（从最近若干区块算出） | ★ 高频 |
| [eth_getBalance](#eth-getbalance) | 状态 | 账户余额（wei） | ★ 高频 |
| [eth_call](#eth-call) | 状态 | 本地执行调用，不上链 | ★ 高频 |
| [eth_estimateGas](#eth-estimategas) | 状态 | 估算 Gas 上限 | ★ 高频 |
| [eth_getCode](#eth-getcode) | 状态 | 地址上的合约字节码 | ★ 高频 |
| [eth_getStorageAt](#eth-getstorageat) | 状态 | 读某个存储槽 | ★ 高频 |
| [eth_getTransactionCount](#eth-gettransactioncount) | 状态 | nonce | ★ 高频 |
| [eth_sendRawTransaction](#eth-sendrawtransaction) | Gossip | 广播已签名交易 | ★ 高频 |
| [eth_getTransactionReceipt](#eth-gettransactionreceipt) | 历史 | 交易收据（成败、Gas、日志、合约地址） | ★ 高频 |
| [eth_getTransactionByHash](#eth-gettransactionbyhash) | 历史 | 交易详情 | ★ 高频 |
| [eth_getBlockByNumber](#eth-getblockbynumber) | 历史 | 区块详情 | ★ 高频 |
| [eth_getLogs](#eth-getlogs) | 历史 | 按条件查日志（无状态） | ★ 高频 |
| [eth_getBlockByHash](#eth-getblockbyhash) | 历史 | 同上，按哈希 | 按需 |
| [eth_newFilter](#eth-newfilter) | 历史 | 创建日志过滤器（有状态） | 按需 |
| [eth_newBlockFilter](#eth-newblockfilter) | Gossip | 监听新区块 | 按需 |
| [eth_newPendingTransactionFilter](#eth-newpendingtransactionfilter) | Gossip | 监听新待处理交易 | 按需 |
| [eth_getFilterChanges](#eth-getfilterchanges) | 历史 | 轮询过滤器增量 | 按需 |
| [eth_getFilterLogs](#eth-getfilterlogs) | 历史 | 取过滤器全部匹配日志 | 按需 |
| [eth_uninstallFilter](#eth-uninstallfilter) | 历史 | 删除过滤器 | 按需 |
| [web3_clientVersion](#web3-clientversion) | — | 客户端版本 | 按需 |
| [web3_sha3](#web3-sha3) | — | Keccak-256 哈希 | 按需 |
| [net_version](#net-version) | — | 网络 ID（**十进制字符串**） | 按需 |
| [net_listening](#net-listening) | — | 是否在监听网络 | 按需 |
| [net_peerCount](#net-peercount) | — | 对等节点数 | 按需 |
| [eth_getBlockTransactionCountByHash](#eth-getblocktransactioncountbyhash) | 历史 | 区块内交易数 | 变体 |
| [eth_getBlockTransactionCountByNumber](#eth-getblocktransactioncountbynumber) | 历史 | 同上，按高度 | 变体 |
| [eth_getTransactionByBlockHashAndIndex](#eth-gettransactionbyblockhashandindex) | 历史 | 按区块+索引取交易 | 变体 |
| [eth_getTransactionByBlockNumberAndIndex](#eth-gettransactionbyblocknumberandindex) | 历史 | 同上 | 变体 |
| [eth_protocolVersion](#eth-protocolversion) | — | 协议版本 | ⚠ PoW 遗产 |
| [eth_hashrate](#eth-hashrate) | — | 算力（恒为 0） | ⚠ PoW 遗产 |
| [eth_mining](#eth-mining) | — | 是否在挖矿 | ⚠ PoW 遗产 |
| [eth_coinbase](#eth-coinbase) | — | 挖矿收益地址 | ⚠ 已弃用 |
| [eth_getUncleCountByBlockHash](#eth-getunclecountbyblockhash) | 历史 | 叔块数（恒为 0） | ⚠ PoW 遗产 |
| [eth_getUncleCountByBlockNumber](#eth-getunclecountbyblocknumber) | 历史 | 同上 | ⚠ PoW 遗产 |
| [eth_getUncleByBlockHashAndIndex](#eth-getunclebyblockhashandindex) | 历史 | 叔块详情 | ⚠ PoW 遗产 |
| [eth_getUncleByBlockNumberAndIndex](#eth-getunclebyblocknumberandindex) | 历史 | 同上 | ⚠ PoW 遗产 |
| [eth_accounts](#eth-accounts) | — | 节点持有的账户 | ⛔ 别用 |
| [eth_sign](#eth-sign) | — | 节点替你签名 | ⛔ 别用 |
| [eth_signTransaction](#eth-signtransaction) | — | 节点替你签交易 | ⛔ 别用 |
| [eth_sendTransaction](#eth-sendtransaction) | — | 节点签名并广播 | ⛔ 别用 |

### 8.2 高频方法 {#core-methods}

#### web3_clientVersion {#web3-clientversion}

返回当前客户端版本。**参数**：无。**返回**：`String`。

```shell
curl -X POST --data '{"jsonrpc":"2.0","method":"web3_clientVersion","params":[],"id":67}'
// 上游文档示例： "Geth/v1.12.1-stable/linux-amd64/go1.19.1"
// 实测 publicnode： "reth/v2.12.1-749867f/x86_64-unknown-linux-gnu"
```

排查问题时第一件事——不同客户端行为和错误消息都不一样（[§7.6](#pitfall-client-diff)）。

#### web3_sha3 {#web3-sha3}

返回给定数据的 Keccak-256（*非*标准化的 SHA3-256）。**参数**：1. `DATA` — 要哈希的数据。**返回**：`DATA`。

```shell
curl -X POST --data '{"jsonrpc":"2.0","method":"web3_sha3","params":["0x68656c6c6f20776f726c64"],"id":64}'
{"id":64,"jsonrpc":"2.0","result":"0x47173285a8d7341e5e972fc677286384f802f8ef42a5ec5f03bbfa254cb01fad"}
```

主要用途是推导函数选择器和事件 topic，见 [§4.1](#read-path)。

#### net_version {#net-version}

返回当前网络 ID。**参数**：无。**返回**：`String`（**十进制**，不是十六进制）。

```shell
curl -X POST --data '{"jsonrpc":"2.0","method":"net_version","params":[],"id":67}'
{"id":67,"jsonrpc":"2.0","result":"1"}   // 实测主网；与 eth_chainId 的 "0x1" 是同一条链，编码不同
```

完整网络 ID 列表见 [chainlist.org](https://chainlist.org)。常见：`1` 主网、`11155111` Sepolia、`560048` Hoodi。

#### net_listening {#net-listening}

客户端正在主动监听网络连接时返回 `true`。**参数**：无。**返回**：`Boolean`。实测 `true`。

#### net_peerCount {#net-peercount}

返回当前连接的对等节点数量。**参数**：无。**返回**：`QUANTITY`。实测 `0x23` = 35。

> **注意**：返回 0 或个位数说明节点网络异常，此时链头数据可能严重滞后。健康检查里应该有这个指标。

#### eth_chainId {#eth-chainid}

返回当前链 ID。交易签名时带上链 ID，可以防止签名被拿到其他链上重放。**参数**：无。**返回**：`QUANTITY`（十六进制）。

```shell
curl -X POST --data '{"jsonrpc":"2.0","method":"eth_chainId","params":[],"id":67}'
{"id":67,"jsonrpc":"2.0","result":"0x1"}
```

#### eth_syncing {#eth-syncing}

返回同步状态对象，或者 `false`。**参数**：无。**返回**：`Object|Boolean`。

已同步完成时所有客户端都返回 `false`；同步中时都会返回：

- `startingBlock`: `QUANTITY` — 开始导入的区块（只有在同步到达其头部后才会重置）
- `currentBlock`: `QUANTITY` — 当前区块，与 `eth_blockNumber` 相同
- `highestBlock`: `QUANTITY` — 估计的最高区块

各客户端还会返回额外字段。Geth：

```json
{"currentBlock":"0x3cf522","healedBytecodeBytes":"0x0","healedBytecodes":"0x0",
 "healedTrienodes":"0x0","healingBytecode":"0x0","healingTrienodes":"0x0",
 "highestBlock":"0x3e0e41","startingBlock":"0x3cbed5","syncedAccountBytes":"0x0",
 "syncedAccounts":"0x0","syncedBytecodeBytes":"0x0","syncedBytecodes":"0x0",
 "syncedStorage":"0x0","syncedStorageBytes":"0x0"}
```

Besu：

```json
{"startingBlock":"0x0","currentBlock":"0x1518","highestBlock":"0x9567a3",
 "pulledStates":"0x203ca","knownStates":"0x200636"}
```

同步策略见[节点和客户端](../基础主题/节点和客户端/节点和客户端.md#sync-modes)。

#### eth_gasPrice {#eth-gasprice}

返回当前每单位 Gas 价格的估算值（单位 wei）。例如 Besu 默认检查最近 100 个区块，返回 Gas 单价的中位数。**参数**：无。**返回**：`QUANTITY`。

实测 `0x3a19acf2` = 974,761,202 wei ≈ 0.97 gwei。EIP-1559 下更推荐 `eth_feeHistory`，见 [§6.2](#fee-estimation)。

#### eth_blockNumber {#eth-blocknumber}

返回最新区块的编号。**参数**：无。**返回**：`QUANTITY`。

```shell
curl -X POST --data '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":83}'
{"id":83,"jsonrpc":"2.0","result":"0x1967156"}   // 实测 = 26,636,630
```

#### eth_getBalance {#eth-getbalance}

返回给定地址的账户余额。**参数**：1. `DATA`，20 字节 — 地址；2. [区块参数](#block-parameter)。

```js
params: ["0x407d73d8a49eeb85d32cf465507dd71d507100c1", "latest"]
```

**返回**：`QUANTITY` — 余额，单位 wei。

```shell
curl -X POST --data '{"jsonrpc":"2.0","method":"eth_getBalance","params":["0x407d73d8a49eeb85d32cf465507dd71d507100c1","latest"],"id":1}'
{"id":1,"jsonrpc":"2.0","result":"0x0234c8a3397aab58"}   // 158972490234375000 wei
```

单位换算：÷10¹⁸ 得 ETH，÷10⁹ 得 gwei。**查历史高度需要归档节点**（[§7.1](#pitfall-archive)）。

#### eth_getCode {#eth-getcode}

返回给定地址的字节码。**参数**：1. `DATA`，20 字节 — 地址；2. [区块参数](#block-parameter)。**返回**：`DATA`。

```shell
curl -X POST --data '{"jsonrpc":"2.0","method":"eth_getCode","params":["0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2","latest"],"id":1}'
{"id":1,"jsonrpc":"2.0","result":"0x6060604052600436106100af576000357c0100000000000000000000000000000000000000000000000000000000900463ffffffff16806306fdde03146100b9578063095ea7b31461014757806318160ddd146101a157…"}
```

上面是 WETH 合约字节码的开头（实测全长 **3,124 字节**，为省篇幅此处截断）。里面能直接看到 `06fdde03`（`name()`）、`095ea7b3`（`approve(address,uint256)`）、`18160ddd`（`totalSupply()`）这些选择器——**字节码里嵌着函数分发表**，反编译工具就是从这里还原出 ABI 的。

作为对照，USDT 合约实测 11,075 字节。

**返回 `0x` 说明这是个 EOA（外部账户），不是合约**——实测对 `0x47ac0Fb4F2D84898e4D9E7b4DaB3C24507a6D503` 调用返回 `"0x"`。这是判断「地址是不是合约」最快的方法。

> **本文这里改过区块参数**：上游示例用的是 `"0x5daf3b"`（区块 6,139,707）。实测在公共端点上该调用直接报 `-32602 "Archive requests require a personal token"`——查历史高度的**状态**需要归档节点（[§7.1](#pitfall-archive)），所以那个示例今天在公共 RPC 上**复现不了**，换成 `"latest"` 才行。按原理，已部署的合约代码不可变（可升级代理合约变的是代理指向的实现，不是这个地址上的代码），所以两次拿到的字节码应当是同一份——但本文**没有实测比对过**，因为历史值本身就取不到。

#### eth_getStorageAt {#eth-getstorageat}

返回给定地址某个存储位置的值。**参数**：1. `DATA`，20 字节 — 地址；2. `QUANTITY` — 存储位置；3. [区块参数](#block-parameter)。**返回**：`DATA`（32 字节）。

槽位计算方式见 [§4.1](#read-path)。实测 USDT 槽 0 返回其 owner 地址 `0xc6cde7c39eb2f0f0095f41570af89efc2c1ea828`。

#### eth_getTransactionCount {#eth-gettransactioncount}

返回从某个地址_发出_的交易数量，也就是它的 **nonce**。**参数**：1. `DATA`，20 字节 — 地址；2. [区块参数](#block-parameter)。

```js
params: ["0x407d73d8a49eeb85d32cf465507dd71d507100c1", "latest"]
```

**返回**：`QUANTITY`。

```shell
curl -X POST --data '{"jsonrpc":"2.0","method":"eth_getTransactionCount","params":["0x407d73d8a49eeb85d32cf465507dd71d507100c1","latest"],"id":1}'
{"id":1,"jsonrpc":"2.0","result":"0x1"}
```

发交易时的 nonce 管理见 [§4.2](#write-path)——`latest` 和 `pending` 的取舍是个真坑。

#### eth_call {#eth-call}

立即执行一次消息调用，**不在链上创建交易、不消耗 Gas**。所有只读合约函数（如 ERC-20 的 `balanceOf`）都走它。[在演练场中尝试](https://ethereum-json-rpc.com/?method=eth_call)

**参数**：1. 交易调用对象；2. [区块参数](#block-parameter)。

调用对象字段：

- `from`: `DATA`，20 字节 —（可选）发送方地址。有些合约会按 `msg.sender` 做权限判断，这时必须填
- `to`: `DATA`，20 字节 — 目标合约地址（必填）
- `gas`: `QUANTITY` —（可选）`eth_call` 不实际消耗 Gas，但某些执行需要这个上限才不会提前中断
- `gasPrice`: `QUANTITY` —（可选）
- `value`: `QUANTITY` —（可选）随调用发送的 wei
- `input`: `DATA` —（可选）方法选择器 + ABI 编码参数，见 [Solidity ABI 规范](https://docs.soliditylang.org/en/latest/abi-spec.html)

**返回**：`DATA` — 合约返回值，需按 ABI 解码。

```shell
curl -X POST --data '{"jsonrpc":"2.0","method":"eth_call","params":[{"to":"0xdac17f958d2ee523a2206206994597c13d831ec7","data":"0x70a0823100000000000000000000000047ac0fb4f2d84898e4d9e7b4dab3c24507a6d503"},"latest"],"id":1}'
{"jsonrpc":"2.0","result":"0x0000000000000000000000000000000000000000000000000020a1b4f32940f6","id":1}
```

**坑**：合约 revert 时现代客户端返回的是 `error` 而不是 `result`。实测传一个不存在的 selector `0xdeadbeef` 得到：

```json
{"jsonrpc":"2.0","id":1,"error":{"code":3,"message":"execution reverted","data":"0x"}}
```

注意这里 `data` 是**空的**——目标合约没有 fallback 逻辑去抛带原因的错误。当合约用 `require(cond, "reason")` 抛错时，`data` 里才会是 ABI 编码的 `Error(string)`，解出来就是那句 reason；`message` 本身永远只有 "execution reverted" 这句废话，**信息全在 `data` 里**。

旧文档说的「静默返回 `0x`」已不是主流行为，但老客户端仍可能这样。**永远先检查 `error` 字段，别直接把 `result` 拿去解码。**

#### eth_estimateGas {#eth-estimategas}

估算完成这笔交易所需的 Gas，交易不上链。[在演练场中尝试](https://ethereum-json-rpc.com/?method=eth_estimateGas)

**参数**：同 [eth_call](#eth-call)，但所有字段可选。未指定 gas 上限时，Geth 以待处理区块的 gas 上限为上限；因此当所需 Gas 超过该上限时，返回的估算值可能不足以执行这笔交易。

**返回**：`QUANTITY` — 估算的 Gas 量。

```shell
curl -X POST --data '{"jsonrpc":"2.0","method":"eth_estimateGas","params":[{"from":"0x47ac…","to":"0x899e…","value":"0x1"}],"id":1}'
{"id":1,"jsonrpc":"2.0","result":"0x5208"}   // 实测 21000（纯转账）
```

陷阱与实测对照见 [§6.4](#estimategas-trap)。

#### eth_sendRawTransaction {#eth-sendrawtransaction}

提交一笔**已签名**的交易，可以是消息调用，也可以是合约创建。

**参数**：1. `DATA` — 已签名的交易数据（`0x02` 开头是 EIP-1559，`0x03` 是 blob 交易，无前缀是 legacy RLP）。

**返回**：`DATA`，32 字节 — 交易哈希；如果交易尚不可用，则为零哈希。

如果创建的是合约，等交易打包进区块后，用 [eth_getTransactionReceipt](#eth-gettransactionreceipt) 获取合约地址。

```shell
curl -X POST --data '{"jsonrpc":"2.0","method":"eth_sendRawTransaction","params":["0x02f8…"],"id":1}'
{"id":1,"jsonrpc":"2.0","result":"0xe670ec64341771606e55d6b4ca35a1a6b75ee3d5145a99d05921026d1527331"}
```

**返回哈希只代表这个节点收下了，不代表会上链。** 后续流程见 [§4.2](#write-path)。

#### eth_getTransactionByHash {#eth-gettransactionbyhash}

通过交易哈希返回交易信息。[在演练场中尝试](https://ethereum-json-rpc.com/?method=eth_gettransactionbyhash)

**参数**：1. `DATA`，32 字节 — 交易哈希。**返回**：`Object`，未找到时为 `null`。字段见 [§8.6](#tx-object)。

实测返回（一笔 legacy 交易）见 [§5 第 6 步](#walkthrough-read)。

> **坑**：返回 `null` 有三种可能——交易从未存在、还在交易池但该节点不返回 pending 交易、或者被 reorg 掉了。不能只凭 `null` 判定「发送失败」。

#### eth_getTransactionReceipt {#eth-gettransactionreceipt}

通过交易哈希返回交易收据。**待处理的交易没有收据。**

**参数**：1. `DATA`，32 字节 — 交易哈希。**返回**：`Object`，未找到时为 `null`。字段见 [§8.6](#receipt-object)。

这是判断交易成败的**唯一**权威来源：`status` `0x1` 成功 / `0x0` 失败（失败也已上链也已扣 Gas）；`contractAddress` 给出新建合约地址；`logs` 是这笔交易产生的全部事件。

#### eth_getBlockByNumber {#eth-getblockbynumber}

按区块号返回区块信息。[在演练场中尝试](https://ethereum-json-rpc.com/?method=eth_getblockbynumber)

**参数**：1. [区块参数](#block-parameter)；2. `Boolean` — `true` 返回完整交易对象，`false` 只返回交易哈希。

```js
params: ["0x1b4", true]
```

**返回**：区块对象，字段见 [§8.6](#block-object)。

> **性能提示**：一个主网区块可能有几百笔交易，`true` 会返回全部完整对象。只想要交易哈希列表时用 `false`，或者直接用 [eth_getBlockTransactionCountByNumber](#eth-getblocktransactioncountbynumber)。

#### eth_getLogs {#eth-getlogs}

返回与给定过滤条件匹配的所有日志。**无状态**，不依赖节点内存，可水平扩展——这是它优于 filter 系列的地方。

**参数**：1. `Object` — 过滤器选项：

- `fromBlock` / `toBlock`: `QUANTITY|TAG` —（可选，默认 `"latest"`）区块范围
- `address`: `DATA|Array`，20 字节 —（可选）合约地址或地址列表
- `topics`: `Array of DATA` —（可选）最多 4 个 32 字节主题，位置敏感，每个位置可以是单值、数组（「或」）或 `null`（通配）。规则详见 [§4.1](#read-path)
- `blockHash`: `DATA`，32 字节 —（可选，EIP-234）限定单个区块。**与 `fromBlock`/`toBlock` 互斥**；等价于 `fromBlock = toBlock =` 该哈希对应的区块号

**返回**：日志对象数组，字段见 [§8.6](#log-object)。

```shell
curl -X POST --data '{"jsonrpc":"2.0","method":"eth_getLogs","params":[{"topics":["0x000000000000000000000000a94f5374fce5edbc8e2a8697c15331677e6ebf0b"]}],"id":74}'
```

**必须分页**，实测体积见 [§5 第 5 步](#walkthrough-read) 和 [§7.2](#pitfall-getlogs)。

### 8.3 按需使用的方法 {#secondary-methods}

#### eth_getBlockByHash {#eth-getblockbyhash}

按哈希返回区块信息。**参数**：1. `DATA`，32 字节 — 区块哈希；2. `Boolean` — 是否返回完整交易对象。**返回**：区块对象（[§8.6](#block-object)），未找到为 `null`。[在演练场中尝试](https://ethereum-json-rpc.com/?method=eth_getblockbyhash)

#### eth_getBlockTransactionCountByHash {#eth-getblocktransactioncountbyhash}

返回给定哈希区块中的交易数量。**参数**：`DATA`，32 字节。**返回**：`QUANTITY`。[演练场](https://ethereum-json-rpc.com/?method=eth_getblocktransactioncountbyhash)

#### eth_getBlockTransactionCountByNumber {#eth-getblocktransactioncountbynumber}

同上，按区块号。**参数**：[区块参数](#block-parameter)。**返回**：`QUANTITY`。[演练场](https://ethereum-json-rpc.com/?method=eth_getblocktransactioncountbynumber)

```shell
curl -X POST --data '{"jsonrpc":"2.0","method":"eth_getBlockTransactionCountByNumber","params":["0x13738ca"],"id":1}'
{"id":1,"jsonrpc":"2.0","result":"0x8b"}   // 139
```

#### eth_getTransactionByBlockHashAndIndex {#eth-gettransactionbyblockhashandindex}

按区块哈希 + 交易索引取交易。**参数**：1. `DATA`，32 字节；2. `QUANTITY` — 索引。**返回**：同 [eth_getTransactionByHash](#eth-gettransactionbyhash)。[演练场](https://ethereum-json-rpc.com/?method=eth_gettransactionbyblockhashandindex)

#### eth_getTransactionByBlockNumberAndIndex {#eth-gettransactionbyblocknumberandindex}

同上，按区块号。**参数**：1. [区块参数](#block-parameter)；2. `QUANTITY`。**返回**：同 [eth_getTransactionByHash](#eth-gettransactionbyhash)。[演练场](https://ethereum-json-rpc.com/?method=eth_gettransactionbyblocknumberandindex)

#### eth_newFilter {#eth-newfilter}

按过滤选项创建一个**有状态**的过滤器，之后用 [eth_getFilterChanges](#eth-getfilterchanges) 轮询增量。

**参数**：`Object`，字段与 [eth_getLogs](#eth-getlogs) 相同（`fromBlock`、`toBlock`、`address`、`topics`）。**返回**：`QUANTITY` — 过滤器 ID。

`topics` 的匹配规则（顺序敏感）：日志主题 `[A, B]` 会匹配 `[]`、`[A]`、`[null, B]`、`[A, B]`、`[[A, B], [A, B]]`——完整表见 [§4.1](#read-path)。

```shell
curl -X POST --data '{"jsonrpc":"2.0","method":"eth_newFilter","params":[{"topics":["0x12341234"]}],"id":73}'
{"id":1,"jsonrpc":"2.0","result":"0x1"}
```

> **多节点部署下会踩坑**：过滤器 ID 只在创建它的节点上有效。见 [§7.4](#pitfall-subscribe)。

#### eth_newBlockFilter {#eth-newblockfilter}

创建过滤器，有新区块到达时通知。**参数**：无。**返回**：`QUANTITY` — 过滤器 ID。轮询得到的是**区块哈希数组**（`DATA`，32 字节）。

#### eth_newPendingTransactionFilter {#eth-newpendingtransactionfilter}

创建过滤器，有新的待处理交易到达时通知。**参数**：无。**返回**：`QUANTITY`。轮询得到的是**交易哈希数组**。

> 监听交易池。注意公共 RPC 通常不开放完整的 `txpool_*` 命名空间，待处理数据的可见性因节点而异。

#### eth_getFilterChanges {#eth-getfilterchanges}

轮询过滤器，返回自上次轮询以来新增的内容。**参数**：1. `QUANTITY` — 过滤器 ID。**返回**：`Array`，无变化时为空数组。

返回内容取决于过滤器类型：

- `eth_newBlockFilter` 创建的 → 区块哈希数组，如 `["0x3454645634534…"]`
- `eth_newPendingTransactionFilter` 创建的 → 交易哈希数组
- `eth_newFilter` 创建的 → 日志对象数组（字段见 [§8.6](#log-object)）

```shell
curl -X POST --data '{"jsonrpc":"2.0","method":"eth_getFilterChanges","params":["0x16"],"id":73}'
{"id":1,"jsonrpc":"2.0","result":[{"logIndex":"0x1","blockNumber":"0x1b4",
 "blockHash":"0x8216c5785ac562ff41e2dcfdf5785ac562ff41e2dcfdf829c5a142f1fccd7d",
 "transactionHash":"0xdf829c5a142f1fccd7d8216c5785ac562ff41e2dcfdf5785ac562ff41e2dcf",
 "transactionIndex":"0x0","address":"0x16c5785ac562ff41e2dcfdf829c5a142f1fccd7d",
 "data":"0x0000000000000000000000000000000000000000000000000000000000000000",
 "topics":["0x59ebeb90bc63057b6515673c3ecf9438e5058bca0f92585014eced636878c9a5"]},{…}]}
```

`removed: true` 表示该日志因**链重组**被撤销——对账系统必须能据此回滚已入账记录。

#### eth_getFilterLogs {#eth-getfilterlogs}

返回指定过滤器匹配的**所有**日志（不是增量）。**参数**：`QUANTITY` — 过滤器 ID。**返回**：同 [eth_getFilterChanges](#eth-getfilterchanges)。

#### eth_uninstallFilter {#eth-uninstallfilter}

卸载指定 ID 的过滤器。**不再需要监听时务必调用**；另外长时间不用 [eth_getFilterChanges](#eth-getfilterchanges) 轮询的过滤器会自动超时。**参数**：`QUANTITY`。**返回**：`Boolean`。

#### eth_accounts {#eth-accounts}

返回客户端拥有的地址列表。**参数**：无。**返回**：`Array of DATA`，20 字节。

```shell
curl -X POST --data '{"jsonrpc":"2.0","method":"eth_accounts","params":[],"id":1}'
{"id":1,"jsonrpc":"2.0","result":["0x407d73d8a49eeb85d32cf465507dd71d507100c1"]}   // 上游示例
// 实测公共节点返回 []（节点不管账户）——见 §8.5
```

### 8.4 PoW 遗产与已弃用方法 {#pow-legacy}

合并（[Merge](https://ethereum.org/zh/roadmap/merge/)）之后，这 8 个方法分别以三种方式失效：**报错「未实现」、恒返回 0/`null`、或者还在返回但已无人关心**。**保留在本节只为让你认出来**——新代码不要用，读到旧代码里的调用要知道它是死的。

**2026-12-15 主网实测（publicnode / reth v2.12.1），8 个全部覆盖**：

| 方法 | 实测返回 | 说明 |
| --- | --- | --- |
| [eth_mining](#eth-mining) | `{"code":-32603,"message":"unimplemented"}` | PoS 后无挖矿 |
| [eth_coinbase](#eth-coinbase) | `{"code":-32603,"message":"unimplemented"}` | 上游文档亦注明「自 **v1.14.0** 起弃用，调用返回 Method not supported」 |
| [eth_hashrate](#eth-hashrate) | `"0x0"` | 恒为 0 |
| [eth_protocolVersion](#eth-protocolversion) | `"0x5"` | 唯一还在正常返回值的——上游说「在 Geth 中不可用」，reth 却有返回，**取决于客户端** |
| [eth_getUncleCountByBlockHash](#eth-getunclecountbyblockhash) | `"0x0"` | PoS 无叔块 |
| [eth_getUncleCountByBlockNumber](#eth-getunclecountbyblocknumber) | `"0x0"` | 同上 |
| [eth_getUncleByBlockHashAndIndex](#eth-getunclebyblockhashandindex) | `null` | 索引 0 处没有叔块 |
| [eth_getUncleByBlockNumberAndIndex](#eth-getunclebyblocknumberandindex) | `null` | 同上 |

注意 `eth_getUncle*` 这四个方法**不报错**，它们规规矩矩地返回 `0x0` 和 `null`——所以调用它们不会失败，只会永远得到空结果。这比直接报错更隐蔽。

#### eth_protocolVersion {#eth-protocolversion}

返回当前以太坊协议版本。**参数**：无。**返回**：`String`。上游示例返回 `"54"`（十进制字符串）；实测 reth 返回 `"0x5"`（十六进制 QUANTITY）——**同一个方法，两家连编码都不一样**，而且这两个值也对不上，规范没有明确定义它到底该返回什么。请注意此方法[在 Geth 中不可用](https://github.com/ethereum/go-ethereum/pull/22064#issuecomment-788682924)。

> 别指望从这个值推断有线协议版本（eth/68、eth/69 之类）：`0x5` = 5，而 eth/65 的十六进制是 `0x41`，数值上对不上。要查节点实际支持的协议版本，得看客户端自己的管理接口或启动日志。

#### eth_mining {#eth-mining}

客户端正在挖新区块时返回 `true`。只有工作量证明（PoW）网络才可能返回 `true`；自[合并](https://ethereum.org/zh/roadmap/merge/)后，部分客户端已不再提供此方法。**返回**：`Boolean`。实测：`unimplemented` 错误。

#### eth_hashrate {#eth-hashrate}

返回节点挖矿时每秒的哈希运算次数。只对工作证明网络有意义。**返回**：`QUANTITY`。实测：`"0x0"`。

#### eth_coinbase {#eth-coinbase}

返回客户端的 Coinbase 地址（挖矿收益地址）。**返回**：`DATA`，20 字节。

> **注意**：此方法自 **v1.14.0** 起弃用，不再受支持，调用会返回 "Method not supported" 错误。实测 reth 返回 `unimplemented`。PoS 后对应的概念是区块头里的 `miner`/fee recipient 字段，其值由 Engine API 的 `suggestedFeeRecipient` 决定，见 [Engine API](Engine%20API.md#forkchoice-updated)。

#### eth_getUncleCountByBlockHash {#eth-getunclecountbyblockhash}

返回给定哈希区块中的叔块数量。**参数**：`DATA`，32 字节。**返回**：`QUANTITY`。PoS 后恒为 `0x0`。

> 叔块（uncle）是 PoW 时代因出块竞争产生的「旁支区块」，矿工能拿到部分奖励。PoS 的出块时隙机制从根本上排除了它，所以合并后所有区块的 `uncles` 数组都是空的。概念见[区块](../基础主题/区块.md)。

#### eth_getUncleCountByBlockNumber {#eth-getunclecountbyblocknumber}

同上，按区块号。**参数**：[区块参数](#block-parameter)。**返回**：`QUANTITY`。实测 `"0x0"`。

#### eth_getUncleByBlockHashAndIndex {#eth-getunclebyblockhashandindex}

按哈希和叔块索引返回叔块信息。**参数**：1. `DATA`，32 字节；2. `QUANTITY`。**返回**：同 [eth_getBlockByHash](#eth-getblockbyhash)。**注意：叔块不包含单独的交易。**

#### eth_getUncleByBlockNumberAndIndex {#eth-getunclebyblocknumberandindex}

同上，按区块号。**参数**：1. [区块参数](#block-parameter)；2. `QUANTITY` — 叔块索引。**返回**：同 [eth_getBlockByHash](#eth-getblockbyhash)。**注意：叔块不包含单独的交易。**

实测区块 26,636,630 的相关字段：`uncles: []`、`sha3Uncles: "0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347"`（这是**空列表的 keccak 哈希**，所有 PoS 区块都一样）、`difficulty: "0x0"`、`totalDifficulty: null`、`nonce: "0x0000000000000000"`。

### 8.5 生产环境别用的方法 {#dangerous-methods}

这四个方法都要求**节点持有私钥且账户已解锁**。8545 端口默认无鉴权（[§1.3](#stateless)），所以启用它们等于把资金交给任何能访问该端口的人。正解见 [§4.2](#write-path)：本地签名，只用 `eth_sendRawTransaction` 广播。

| 方法 | 作用 | 为什么危险 |
| --- | --- | --- |
| [eth_accounts](#eth-accounts) | 列出节点持有的地址 | 泄露节点管着哪些钱；实测公共节点返回 `[]` |
| [eth_sign](#eth-sign) | 节点用指定地址签任意消息 | 能签授权、能签交易——**任意签名 = 任意授权** |
| [eth_signTransaction](#eth-signtransaction) | 节点签交易，返回 raw 字节 | 私钥在节点上 |
| [eth_sendTransaction](#eth-sendtransaction) | 节点签名并直接广播 | 最危险：一次调用即转账，无需任何额外凭据 |

#### eth_sign {#eth-sign}

按 `sign(keccak256("\x19Ethereum Signed Message:\n" + len(message) + message))` 计算以太坊专用签名。

给消息加上前缀，签名就能被识别为以太坊专用签名。这样可以防止恶意 dapp 诱导用户签署任意数据（比如一笔交易），再拿签名冒充受害者。**用于签名的地址必须已解锁。**

**参数**：1. `DATA`，20 字节 — 地址；2. `DATA`，N 字节 — 要签名的消息。**返回**：`DATA` — 签名（65 字节：`r` ‖ `s` ‖ `v`）。

> 这个前缀机制本身值得记住——[身份验证](身份验证.md) 里的 SIWE（Sign-In with Ethereum）就建立在它之上。但**签名动作应该由钱包做，不是由节点做**。

#### eth_signTransaction {#eth-signtransaction}

签名一笔交易，之后可用 [eth_sendRawTransaction](#eth-sendrawtransaction) 提交。**参数**：交易对象（字段见 [§8.6](#tx-object)）。**返回**：`DATA` — 由指定账户签名的 RLP 编码交易对象。

#### eth_sendTransaction {#eth-sendtransaction}

创建一笔消息调用交易；如果 `data` 字段包含代码，则创建合约。交易由 `from` 指定的账户签名。

**参数**：`Object` — 交易对象：

- `from`: `DATA`，20 字节 — 发送方地址（**必须已解锁**）
- `to`: `DATA`，20 字节 —（创建合约时可选）目标地址
- `gas`: `QUANTITY` —（可选，默认 90000）Gas 上限，未使用的会退回
- `gasPrice`: `QUANTITY` —（可选）每单位 Gas 价格
- `value`: `QUANTITY` —（可选）随交易发送的 wei
- `input`: `DATA` — 合约字节码，或方法选择器 + 编码参数
- `nonce`: `QUANTITY` —（可选）**设置相同的 nonce 可以覆盖自己仍在待处理的交易**

**返回**：`DATA`，32 字节 — 交易哈希；如果交易尚不可用，则为零哈希。创建合约的交易，等打包进区块后用 [eth_getTransactionReceipt](#eth-gettransactionreceipt) 获取合约地址。

> 注意这个字段表**只有 `gasPrice`，没有 EIP-1559 双字段**——它是伦敦升级前的形态。这也是别用它的另一个理由：用它发出去的是 legacy 交易，费用控制粒度更差。

### 8.6 返回对象字段表 {#objects}

以下字段表按 **2026-12-15 主网实测**更新，并标注了 PoS 后已失效的字段。

#### 区块对象 {#block-object}

[eth_getBlockByHash](#eth-getblockbyhash) / [eth_getBlockByNumber](#eth-getblockbynumber) 返回。未找到区块时返回 `null`。

实测区块 26,636,630 的完整字段名：`baseFeePerGas, blobGasUsed, difficulty, excessBlobGas, extraData, gasLimit, gasUsed, hash, logsBloom, miner, mixHash, nonce, number, parentBeaconBlockRoot, parentHash, receiptsRoot, requestsHash, sha3Uncles, size, stateRoot, timestamp, transactions, transactionsRoot, uncles, withdrawals, withdrawalsRoot`

| 字段 | 类型 | 说明 | 实测值 |
| --- | --- | --- | --- |
| `number` | `QUANTITY` | 区块号；待处理区块为 `null` | `0x1967156` |
| `hash` | `DATA`，32 字节 | 区块哈希；待处理区块为 `null` | — |
| `parentHash` | `DATA`，32 字节 | 父区块哈希 | — |
| `timestamp` | `QUANTITY` | Unix 时间戳 | — |
| `miner` | `DATA`，20 字节 | 受益人地址。PoW 时代是矿工，**PoS 后是提议者**，其值由 Engine API 的 `suggestedFeeRecipient` 决定 | — |
| `gasLimit` | `QUANTITY` | 本区块允许的 Gas 上限 | — |
| `gasUsed` | `QUANTITY` | 本区块所有交易实际用的总 Gas | — |
| `size` | `QUANTITY` | 区块大小（字节） | — |
| `extraData` | `DATA` | 额外数据字段，客户端/构建者常塞标识 | — |
| `stateRoot` | `DATA`，32 字节 | 执行完全部交易后的状态树根 | — |
| `transactionsRoot` | `DATA`，32 字节 | 交易树根 | — |
| `receiptsRoot` | `DATA`，32 字节 | 收据树根 | — |
| `logsBloom` | `DATA`，256 字节 | 区块日志的布隆过滤器，供轻客户端快速判断「这个区块**可能**含我要的日志」；待处理区块为 `null` | `0xd9e9fcefdbdfdffdfc8e4dfef7fddce6f3d5dffd7f67cb3e7fcb73f77f1cfdd7…`（实测 512 个十六进制字符 = 256 字节，此处截断。上游示例里那个全 0 的 bloom 只出现在**空区块**上，有交易的区块几乎不可能全 0） |
| `transactions` | `Array` | 交易对象数组，或 32 字节交易哈希数组，取决于第二个参数 | — |
| **`baseFeePerGas`** | `QUANTITY` | **EIP-1559 基础费**，被销毁的部分。算 `effectiveGasPrice` 必需，见 [§6.1](#fee-formula) | `0x3005a0b2`（805,675,186 wei） |
| **`withdrawals`** | `Array` | **验证者提款列表**（Shanghai 升级后） | — |
| **`withdrawalsRoot`** | `DATA`，32 字节 | 提款树根 | `0x2bd22e1c…` |
| **`blobGasUsed`** | `QUANTITY` | **EIP-4844 blob 消耗的 Gas**；每个 blob 131,072 | `0x1c0000`（1,835,008 = **14 个 blob**） |
| **`excessBlobGas`** | `QUANTITY` | 累计超额 blob Gas，用于算下一个区块的 blob 基础费 | `0xc43386f`（205,731,951） |
| **`parentBeaconBlockRoot`** | `DATA`，32 字节 | **父信标区块的根**——执行层与共识层的显式链接，见 [Engine API](Engine%20API.md) | `0x5dedaf19…` |
| **`requestsHash`** | `DATA`，32 字节 | 执行层请求（EIP-7685，存款/提款/合并请求）的哈希 | — |
| `mixHash` | `DATA`，32 字节 | PoW 时代是 Ethash 混合哈希；**PoS 后复用为 `prevRandao`**，即 RANDAO 揭示的随机数，也是 EVM `PREVRANDAO` 操作码的返回值 | — |
| ⚠ `difficulty` | `QUANTITY` | PoW 难度 | **实测 `0x0`** |
| ⚠ `totalDifficulty` | `QUANTITY` | 截至此区块的链总难度 | **实测 reth 根本不返回这个字段**（对 `latest`、区块 26,636,630、区块 15,500,000 三次查询，字段都不存在）。注意它也不在上面那份实测字段名清单里——用 `jq` 查缺失的键会显示 `null`，很容易误判成「返回了 null」 |
| ⚠ `nonce` | `DATA`，8 字节 | PoW 的工作量证明哈希；待处理区块为 `null`，**PoS 区块恒为 `0x0`** | **实测 `0x0000000000000000`** |
| ⚠ `sha3Uncles` | `DATA`，32 字节 | 叔块数据的 SHA3 哈希 | **实测恒为 `0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347`**（空列表哈希） |
| ⚠ `uncles` | `Array` | 叔块哈希数组 | **实测恒为 `[]`** |

标 ⚠ 的五个字段在 PoS 后已无语义，但**仍然会返回**（为了向后兼容）。别拿它们做任何判断。加粗的七个是上游文档的字段表里**完全没有**的，其中 `baseFeePerGas` 和 blob 相关字段对今天的开发是必需的。

#### 交易对象 {#tx-object}

[eth_getTransactionByHash](#eth-gettransactionbyhash) 等返回。未找到时返回 `null`。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `hash` | `DATA`，32 字节 | 交易哈希 |
| `type` | `QUANTITY` | `0x0` legacy / `0x1` 访问列表 / `0x2` EIP-1559 / `0x3` blob / `0x4` set-code。实测分布见 [§4.2](#write-path) |
| `chainId` | `QUANTITY` | 链 ID，防跨链重放 |
| `nonce` | `QUANTITY` | 发送方在此交易之前发出的交易数 |
| `from` | `DATA`，20 字节 | 发送方地址（由签名恢复得出，不是填进去的） |
| `to` | `DATA`，20 字节 | 接收方地址；**合约创建交易为 `null`** |
| `value` | `QUANTITY` | 转移的 wei |
| `input` | `DATA` | 随交易发送的数据（ABI 编码的调用，或合约字节码） |
| `gas` | `QUANTITY` | 发送方提供的 Gas 上限 |
| `gasPrice` | `QUANTITY` | legacy 交易：实际单价。**`type 0x2` 交易：等于 `effectiveGasPrice`**（见 [§6.3](#legacy-vs-1559)） |
| **`maxFeePerGas`** | `QUANTITY` | EIP-1559 单价上限。**legacy 交易为 `null`** |
| **`maxPriorityFeePerGas`** | `QUANTITY` | EIP-1559 小费。**legacy 交易为 `null`** |
| `accessList` | `Array` | `type 0x1`/`0x2` 可能有：预声明要访问的地址和存储槽，降低 Gas |
| `maxFeePerBlobGas` | `QUANTITY` | `type 0x3`：blob Gas 单价上限 |
| `blobVersionedHashes` | `Array of DATA` | `type 0x3`：blob 的版本化哈希 |
| `v` / `r` / `s` | `QUANTITY` | ECDSA 签名的三个分量。`v` 是恢复 ID |
| `blockHash` | `DATA`，32 字节 | 所在区块哈希；**待处理时为 `null`** |
| `blockNumber` | `QUANTITY` | 所在区块号；**待处理时为 `null`** |
| `transactionIndex` | `QUANTITY` | 在区块中的索引；**待处理时为 `null`** |

**判断交易是否已上链，看 `blockNumber` 是不是 `null`**——比查收据更省一次调用。

#### 收据对象 {#receipt-object}

[eth_getTransactionReceipt](#eth-gettransactionreceipt) 返回。未找到时返回 `null`；**待处理交易没有收据**。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `transactionHash` | `DATA`，32 字节 | 交易哈希 |
| `transactionIndex` | `QUANTITY` | 在区块中的索引 |
| `blockHash` / `blockNumber` | `DATA` / `QUANTITY` | 所在区块 |
| `from` / `to` | `DATA`，20 字节 | 收发方；合约创建时 `to` 为 `null` |
| `status` | `QUANTITY` | **`0x1` 成功，`0x0` 失败**（失败也已上链、已扣 Gas） |
| `root` | `DATA`，32 字节 | 交易后状态根（**拜占庭升级前的旧格式**，与 `status` 二选一） |
| `gasUsed` | `QUANTITY` | 仅此交易用的 Gas。实测 `0xb411` = 46,097（一次 ERC-20 转账） |
| `cumulativeGasUsed` | `QUANTITY` | 本区块中执行到此交易为止累计用的 Gas |
| `effectiveGasPrice` | `QUANTITY` | **实际每单位 Gas 支付的价格** = 基础费 + 优先费。算真实成本用这个，别用交易对象里的 `gasPrice` |
| `contractAddress` | `DATA`，20 字节 | 合约创建交易给出新地址，否则 `null` |
| `logs` | `Array` | 此交易产生的日志对象数组 |
| `logsBloom` | `DATA`，256 字节 | 供轻客户端快速检索相关日志的布隆过滤器 |
| `type` | `QUANTITY` | 交易类型，同交易对象 |

`effectiveGasPrice × gasUsed` 就是这笔交易的实际 ETH 成本。实测验算见 [§6.1](#fee-formula)。

#### 日志对象 {#log-object}

`logs` 数组的元素，也是 [eth_getLogs](#eth-getlogs) / [eth_getFilterChanges](#eth-getfilterchanges) 的返回元素。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `address` | `DATA`，20 字节 | 产生此日志的合约地址 |
| `topics` | `Array of DATA` | 0–4 个 32 字节索引参数。`topics[0]` 是**事件签名的哈希**（如 `keccak256("Transfer(address,address,uint256)")`），除非事件声明了 `anonymous` |
| `data` | `DATA` | 可变长度的**非索引**日志数据（Solidity 里：零个或多个 32 字节的非索引参数） |
| `blockNumber` / `blockHash` | `QUANTITY` / `DATA` | 所在区块；待处理日志为 `null` |
| `transactionHash` / `transactionIndex` | `DATA` / `QUANTITY` | 产生该日志的交易；待处理为 `null` |
| `logIndex` | `QUANTITY` | 在区块中的索引；待处理为 `null` |
| `removed` | `TAG` | **`true` 表示该日志因链重组被撤销**；`false` 表示有效 |
| `blockTimestamp` | `QUANTITY` | ⚠ **非规范字段**，reth 实测会返回。别依赖 |

**全局唯一主键是 `(blockHash, logIndex)`**，不是 `transactionHash`——一笔交易可以发多条日志。

## 相关主题 {#related-topics}

- [JSON-RPC 规范](https://www.jsonrpc.org/specification)
- [执行客户端 API 规范（execution-apis）](https://github.com/ethereum/execution-apis) · [在线检查器](https://ethereum.github.io/execution-apis/) · [演练场](https://ethereum-json-rpc.com)
- [Engine API](Engine%20API.md) — 节点内部那套，`safe`/`finalized` 的数据来源
- [节点与客户端](../基础主题/节点和客户端/节点和客户端.md) · [运行节点](../基础主题/节点和客户端/运行节点.md) · [归档节点](../基础主题/节点和客户端/归档节点.md) · [节点即服务](../基础主题/节点和客户端/节点即服务.md)
- [JavaScript API](JavaScript%20API.md) · [后端 API](后端%20API.md) — 封装了 JSON-RPC 的库
- [Golang](编程语言/Golang.md) · [Java](编程语言/Java.md) — 后端语言的客户端库
- [交易](../基础主题/交易.md) · [Gas](../基础主题/Gas.md) · [账户](../基础主题/账户.md) — 本文假设的前置概念
- [以太坊链下系统全景](../以太坊链下系统全景.md) — 这些方法在真实链下系统里怎么用
- [数据与分析](数据与分析/数据与分析.md) — 全量历史扫描的替代方案
