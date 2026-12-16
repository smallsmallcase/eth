---
title: "后端 API 库"
description: "从后端应用读写以太坊：节点、JSON-RPC、各语言库怎么选，附免费公共端点的实测能力对比。"
lang: zh
---

> **本文要点**
> - 应用要读写以太坊必须连节点；所有客户端实现同一套 JSON-RPC，所以换端点只改一行 URL
> - 库的作用是把 JSON-RPC 请求包成类型安全的单行调用，并处理 ABI 编解码
> - **免费公共端点的能力差异极大且互补**：publicnode 跨度最宽但无归档；drpc/tenderly/blastapi 有归档，跨度分别是 100 / 1,500 / 10 块，而 tenderly 另有 20,000 条结果上限——**回填该选谁由两个上限共同决定，不是只看跨度**。实测数据见 §3
> - 各语言库现状：Go 只有 `go-ethereum`；Rust 用 `alloy`（`ethers-rs` 已维护模式）；JS 用 `viem`；Java 用 `web3j`；Python 用 `web3.py`
> - 原 upstream 页面的 40 家供应商清单压缩成表格保留在 §5，其中 10 条链接已失效或改名，逐条标注

本篇是[《Web3 职业规划》](<../Web3 职业规划.md>)S1 阶段的指定读物之一。upstream ethereum.org 这一页原本是 40 家供应商的平铺清单——它回答"有哪些选择"，但不回答"我该用哪个"。下面 §1–§4 补的是决策层（含 2026-12-16 的实测数据），§5 起保留完整供应商清单并做了时效修订。

**按你要做的事直接跳**

| 你要做的事 | 去 |
| --- | --- |
| 决定用哪个端点（免费能做到什么） | [§3](#免费公共端点实测对比) |
| 决定用哪个语言的库 | [§4](#各语言库现状推荐) |
| 理解为什么要有库这一层 | [§2](#why-use-a-library) |
| 查某家供应商的官网/文档/社区 | [§5](#available-libraries) |
| 看哪些链接已经失效 | [§5.4](#失效与改名清单) |

---

## 前提条件 {#prerequisites}

了解[以太坊技术栈](../以太坊技术栈/技术栈简介.md)和[以太坊客户端](../基础主题/节点和客户端/节点和客户端.md)的基本概念会有帮助。如果你已经读过 [JSON-RPC](JSON-RPC.md)，本篇的 §2 可以跳过——那一节讲的就是 JSON-RPC 为什么需要被封装。

## 为什么要使用库？ {#why-use-a-library}

软件应用要与[以太坊](https://ethereum.org/zh/)区块链交互——读取链上数据、向网络发送交易——就必须连接一个以太坊节点。

每个以太坊客户端都实现了 [JSON-RPC](JSON-RPC.md) 规范，因此应用可以依赖一组统一的[方法](JSON-RPC.md#json-rpc-methods)，不必关心背后是哪种客户端实现。这一点对后端工程师特别友好：**它的抽象边界和你熟悉的"换一个数据库驱动"是同一个形状**。实测三个不同实现的端点（reth、Geth、Tenderly 自研），同一套 `eth_getLogs` 请求都能正常工作，差别只在各自的限制策略上（§3）。

无论你用哪种编程语言，生态中都有便利的库可用。它们把底层的 JSON-RPC 请求封装成直观的单行调用，具体做四件事：

| 库帮你做的事 | 不用库的话你要自己写 |
| --- | --- |
| 类型安全的请求/响应结构体 | 手拼 JSON、手工 `map[string]interface{}` 取值 |
| ABI 编解码 | 手工 keccak256 算选择器、按 32 字节切分、处理大端整数 |
| 单位与数值处理 | `wei ↔ gwei ↔ ether` 换算，以及 `big.Int` 的边界 |
| 连接管理 | HTTP/WebSocket 切换、重连、订阅恢复 |

**但库不是必须的。** [S1 验收](<../Web3 职业规划.md>)要求你"手写 `eth_getLogs`"——先裸调一次 JSON-RPC 再用库，你会真正理解库在替你做什么。裸调用只需一条 curl：

```bash
curl -s https://ethereum-rpc.publicnode.com \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"eth_blockNumber","params":[]}'
# {"jsonrpc":"2.0","id":1,"result":"0x19672d0"}     <- 十六进制区块号，2026-12-16 实测
```

## 免费公共端点实测对比

**这一节是全篇最该看的部分**，因为它决定了你的索引器能做什么、不能做什么。所有数据于 2026-12-16 对真实端点测得。

### 三个决定性的实测结论

**结论一：免费端点的能力是互补的，没有全能选项。**

| 端点 | `eth_getLogs` 实测最大通过跨度 | 归档深度 | 历史状态 `eth_call` | 单请求延迟中位 | `web3_clientVersion` |
| --- | --- | --- | --- | --- | --- |
| `ethereum-rpc.publicnode.com` | **5,000 块**（未见硬性跨度上限，见下注） | 仅最近 **10,000 块** | 仅最近约 **100 块** | 3.1s @200块 | `reth/v2.12.1` |
| `eth.drpc.org` | **100 块**（硬上限） | **通到 2016 年**（块 1,637,192） | ✓ | 1.28s @100块 | `Geth/v10.0.0/drpc` |
| `mainnet.gateway.tenderly.co` | **1,500 块** + 单次 **20,000 条**结果上限 | 通到 2016 年 | ✓ | 1.06s @1500块稀疏 / 2.76s @180块密集 | `Tenderly/1.0` |
| `eth-mainnet.public.blastapi.io` | **仅 10 块** | 通到 2016 年 | ✓ | — | `reth/v2.12.1` |
| `rpc.flashbots.net` | 200 块以上可用 | 仅最近约 1 万块 | ✗ | 1.13s | `Geth/v1.17.9` |

> [!NOTE]
> **publicnode 那一格是"我测到 5,000 块能过"，不是"上限是 5,000 块"。** 追加实测：5,001 块跨度带完整 USDC 数据 → HTTP 200、**293 MB、461,434 条**；用零结果地址测 8,000 块与 9,900 块跨度 → 均 HTTP 200。也就是说在 10,000 块保留窗口内**没有跨度上限**，真正的瓶颈是响应体积。别把"实测通过到 N"写成"上限是 N"——这是本文第一版犯过的错。
>
> 同理，publicnode 的「历史状态」不是全 ✗：`eth_getStorageAt @head-1` 到 `@head-100` 返回 200，`@head-200` 起才 403。"不支持归档"和"完全查不了历史状态"是两件事。

跨度超限时的**真实报错文本**（要写重试逻辑就得认得它们）：

```
drpc      : ranges over 100 blocks are not supported on free plan
blastapi  : You can make eth_getLogs requests with up to a 10 block range.
tenderly  : "invalid params"（message）                 <- 别停在这里，真正的原因在 data 字段
publicnode: Archive requests require a personal token.  <- 深度越界；但也会对近期块误报，见下
```

> [!IMPORTANT]
> **tenderly 这一条我第一版写反了。** 原文注的是「不告诉你原因，最难排查」——**恰恰相反**，它的 `message` 确实只有干巴巴的 `invalid params`，但 `error.data` 字段把原因、上限数值、以及一个可直接使用的区间建议全给了：
>
> ```json
> {"code":-32602,"message":"invalid params",
>  "data":"Block range too large: maximum 1500 blocks without an access key. Try [0x196868e, 0x1968c6a], or use an access key for larger ranges."}
> ```
>
> 通用教训：**JSON-RPC 的错误信息不止 `message` 一个字段**。只看 `message` 会得出"这端点报错没用"的错误结论，进而写出错误的重试策略。解析错误时把 `error.data` 一起打出来。

**结论二：`cloudflare-eth.com` 已不可用。** 实测返回 `Cannot fulfill request`。本仓库 [ERC-20 篇](<../进阶/标准/代币标准/ERC-20：同质化代币.md>)的 Web3.py 示例**原本**用它，已替换为 publicnode 并在该篇 §5 留了 WARNING——上游 ethereum.org 的原文仍在用，照抄会直接失败。同一批实测中还发现 `eth.llamarpc.com` 返回 Cloudflare 质询 HTML（不是 JSON）、`rpc.eth.gateway.fm` 明确回复 "This endpoint is no longer available"、`rpc.ankr.com/eth` 需要 API key。完整的失效与改名清单见 §5.4。

**网上教程里的公共端点地址过期得很快，用之前先 `eth_blockNumber` 探一下。** 要探的不是"通不通"而是"能回溯多深"——同一个端点上 `eth_getLogs`、区块体、历史状态 `eth_call` 三者的边界互不相同，二分探边界的具体做法见 [Golang 篇 §7](<编程语言/Golang.md>)。

> [!NOTE]
> **上表的延迟列只能当量级用。** 同一端点、同一 200 块跨度、同一天，我在三个批次实测到 2.53s / 3.13s / 3.55s——公共端点是负载均衡的节点池，落在哪个后端节点、当时有没有别人在拉大区间，都会让延迟波动 ±40%。估回填耗时请按上界算，别按最好的一次。

**结论三：`publicnode` 的 archive 报错有两种，只有一种该重试。** 本文第一版写的是「近期区块有 5%–10% 概率误报」，**该比例后续三批共 186 次采样零复现，已撤回**。真实情况是：① 窗口内（深度 < 10,000 块）的偶发 archive 报错确实存在但很罕见，重试即可；② 贴着 `head-10000` 边界的查询会 **100% 失败且永久失败**——因为保留窗口跟着 head 移动，12s/块，探针跑几分钟区间就整体滑出去了。所以**判据不是"看是否稳定失败"，而是拿新鲜的 `eth_blockNumber` 算深度**：真越界要换归档端点，重试无效。完整数据与判据代码见 [Golang 篇 §7](<编程语言/Golang.md#工程坑（全部带实测数据）>)。

### 那"回填全链历史"到底可不可行？

这是 S5"某发行方全链 USDC 转账数据集"能不能成立的关键问题。用实测数据算一遍：

- **USDC 合约部署区块 = 6,082,465**（用 `eth_getCode` 二分查找最早有字节码的区块。边界干净：6,082,464 返回 `0x`、6,082,465 返回 2,186 字节，每个点两次独立调用结果一致）
- 当前 head ≈ 26,643,711 → USDC 全链历史 ≈ **2,056 万个区块**

> [!WARNING]
> **这一条我第一版写错了，错法值得单独记下来。** 原文写的是「部署区块 ≈6,083,548，drpc / tenderly / blastapi 三个归档端点独立测出同一结果，交叉验证成立」——**那个交叉验证是假的**。二分脚本里判断"这个块有没有字节码"的辅助函数写成 `r.get("result", "0x")`，于是**任何错误应答都被静默当成 `0x`（即"没有代码"）**。而当时 drpc 正在限速，返回的是 HTTP 403 `error code: 1015`，blastapi 也一样。二分于是收敛到限速模式决定的任意位置，三个端点"一致"只是因为它们都在报同一种错。
>
> 教训：**探测类脚本必须区分"查到了空"和"没查到"**。写成 `if "result" not in resp: raise` 而不是给个默认值。这和 `jq` 对缺失键也输出 `null` 是同一个坑——你看到 `0x`/`null`/空字符串时，先确认它是被测出来的，不是被兜出来的。

**两个约束同时存在，而且对不同的查询绑定在不同的那一个上：**

| 端点 | 跨度上限 | 单次结果条数上限 | 对 USDC 回填的实际约束 |
| --- | --- | --- | --- |
| `eth.drpc.org` | **100 块**（硬上限，报错逐字见下） | 未触及 | 跨度 |
| `mainnet.gateway.tenderly.co` | **1,500 块** | **20,000 条** | **密集区是结果条数，稀疏区才是跨度** |

tenderly 的两条报错都会精确告诉你原因并给出可用区间，`data` 字段原文：

```
Block range too large: maximum 1500 blocks without an access key. Try [0x196868e, 0x1968c6a], or use an access key for larger ranges.
Query returned more than 20000 results. Try with this block range [0x1968ad9, 0x1968ba7].
```

所以**页大小必须随日志密度自适应，固定值会间歇性失败**：实测 230 块页在某些窗口返回 18,418 条能过、下一个窗口就超 20,000 被拒。USDC 的 Transfer 密度剖面（2026-12-16 实测，每档取样）：

| 区块区间 | 年代 | 条/块 | 可用页大小 |
| --- | --- | --- | --- |
| 6.1M–21M | 2018–2025 初 | 0.3 → 8.5 | **1,500 块**（跨度上限，结果远不到 20,000） |
| 22M | 2025 中 | 17.2 | ≈980 块 |
| 23M | 2025 末 | 36.3 | ≈460 块 |
| 24M | — | 41.6 | ≈400 块 |
| 25M | — | 77.3 | ≈215 块 |
| 26M–head | 2026 | 82–86 | **≈180 块**（留余量；230 块会间歇性撞上限） |

按这个剖面分段累加：

| 方案 | 请求数 | 单线程耗时 | 5 路并发 | 备注 |
| --- | --- | --- | --- | --- |
| **tenderly**（自适应页 180–1500） | **≈24,536** | **≈13.8 小时** | **≈2.8 小时** | 加权均延 2.02s（稀疏页 1.06s / 密集页 2.76s） |
| drpc（100 块固定页） | 205,613 | ≈73 小时（3 天） | ≈15 小时 | 均延 1.28s，连发 30 次**零限流** |
| blastapi（10 块/次） | ≈2,056,000 | 不可行 | — | 跨度过窄 |
| publicnode | — | **不可行** | — | 无归档，深度只有 1 万块 |

**tenderly 比 drpc 少 8.4 倍请求、快 5.3 倍**——免费回填的最优解不是跨度限制最松的那个，而是「跨度 × 结果条数」两个上限乘起来最大的那个。

**还有个比耗时更要紧的数：全链约 3.38 亿条 Transfer 日志，原始 JSON 约 215 GB**（按实测 636 字节/条）。S5 那个"公开可查询的数据集"真正的成本不在拉取，在**存下 3.4 亿行并让它可查**——这决定了你该用列存/分区表而不是 SQLite，也决定了"只存聚合后的每日流量"是不是更聪明的范围。

**结论：技术上可行，工程上要当成一个项目来做。** 即便走最快的 tenderly，13.8 小时的单线程回填也意味着你必须处理断点续传、失败重试、进程重启——这恰好就是 S2 索引器骨架要练的东西，不是额外负担。

> [!WARNING]
> **两点诚实提示。** ① 上面的"零限流"只测了 30 次连发的短时突发，**持续跑十几到几十小时是否触发免费层的日配额未经验证**，实际跑之前先用小批量试探。② 免费端点的策略随时会变（本文测到的跨度限制、归档深度都可能在几周后失效），跑长任务前重新探一次。

### 选型建议

| 你的场景 | 选什么 |
| --- | --- |
| 学习期、写第一个 `getLogs` | **publicnode**：跨度最宽（5000 块），代码最简单，不用处理跨度限制 |
| 要查历史状态、做全链回填 | **drpc**：有归档 + 跨度 100 块，是免费选项里唯一能实际跑完的 |
| 生产环境、对账 demo 要稳定 | **付费服务商**（Alchemy / QuickNode / Infura，见 §5.1）：有 SLA、有 WS 订阅、有明确的限流契约 |
| 想彻底不受第三方限制 | **自建节点**：但大陆家宽同步主网按周计，见[运行节点](<../基础主题/节点和客户端/运行节点.md>)和[归档节点](<../基础主题/节点和客户端/归档节点.md>) |

**多端点故障转移是免费的可靠性。** 端点会挂、会限流、会误报，生产代码应该配一组端点轮询。Go 侧只需换 `ethclient.Dial` 的 URL：

```go
endpoints := []string{
    "https://ethereum-rpc.publicnode.com",
    "https://eth.drpc.org",
    "https://rpc.flashbots.net",
}
// 每个端点建一个 client，请求失败就换下一个
```

注意不同端点的限制策略不同（跨度 100 vs 1,500 vs 10，tenderly 还另有一条 20,000 结果上限），所以**故障转移要连页大小一起换**：按最保守的 drpc 设 100 块，切过去不会失败，但跑 tenderly 就白白多花 8 倍请求；按 tenderly 的自适应页跑，切到 drpc 会全量失败。稳妥做法是给每个端点各存一份页大小配置，切换时一起换，而不是全局取最小值。

## 各语言库现状推荐

原 upstream 页面按"基础设施 / 开发工具 / 区块链服务"分类，但没告诉你**在你的语言里该用哪个**。按 2026 年的现状：

| 语言 | 推荐 | 状态与理由 |
| --- | --- | --- |
| **Go** | [`go-ethereum/ethclient`](https://pkg.go.dev/github.com/ethereum/go-ethereum/ethclient) | **唯一选项，无需纠结**。官方实现，也是 Geth 自己的库。注意 `accounts/abi/bind`（v1 绑定运行时）**已整体弃用**，用 `abigen --v2`。详见 [Golang 篇](<编程语言/Golang.md>) |
| **Rust** | [`alloy`](https://github.com/alloy-rs/alloy) | **新项目用 alloy**。`ethers-rs` 已进入维护模式（不再加新功能），网上大量教程仍在教它，注意甄别 |
| **TypeScript / JS** | [`viem`](https://viem.sh) | 新项目主流，类型推导强。`web3.js` 和 `ethers` 仍广泛使用（ethers v6 仍在维护），存量项目多 |
| **Java / Kotlin** | [`web3j`](https://github.com/web3j/web3j) | 事实标准。Kotlin 协程场景可看 [`ethers-kt`](https://github.com/Kr1ptal/ethers-kt) |
| **Python** | [`web3.py`](https://github.com/ethereum/web3.py) | 事实标准，适合脚本与数据分析；不适合高吞吐索引器（GIL + 序列化开销） |

**对你的路径（Java 后端转 Go 写索引器）的建议**：Go 侧直接用 `ethclient`，不要为了"少写代码"去引入第三方封装。`ethclient` 就是 JSON-RPC 的薄封装，你已经理解协议了，多一层反而多一层调试成本。

> [!NOTE]
> **本仓库的语言篇目质量不均。** [Golang](<编程语言/Golang.md>) 已补充完整教学主线；[Rust](<编程语言/Rust.md>)、[Java](<编程语言/Java.md>)、[JavaScript](<编程语言/JavaScript.md>) 三篇仍是 upstream 的外链清单形态，读它们时请直接参考本节的状态判断，不要照抄清单里的项目选择。

## 可用的库 {#available-libraries}

以下是 upstream 页面的完整供应商清单，压缩成表格。**全部条目保留，未删除任何一家**；失效或改名的在链接后标注，并汇总在 [§5.4](#失效与改名清单)。

### 基础设施和节点服务 {#infrastructure-and-node-services}

这一类提供节点即服务（RPC 端点），是你不想自建节点时的选择。

| 服务 | 一句话定位 | 链接 |
| --- | --- | --- |
| **Alchemy** | 以太坊开发平台，功能最全，免费额度够学习用 | [官网](https://www.alchemy.com/) · [文档](https://www.alchemy.com/docs/) · [GitHub](https://github.com/alchemyplatform) · [Discord](https://discord.com/invite/alchemyplatform) |
| **QuickNode** | 区块链基础设施即服务，多链覆盖 | [官网](https://quicknode.com) · [文档](https://www.quicknode.com/docs/welcome) · [Discord](https://discord.gg/quicknode) |
| **Infura** | 以太坊 API 即服务，历史最久 | [官网](https://infura.io) · [文档](https://docs.infura.io/) ← **原链接 `/api` 路径已 404** · [GitHub](https://github.com/INFURA) |
| **All That Node** | 节点即服务 | [官网](https://www.allthatnode.com/) · [文档](https://docs.allthatnode.com) · [Discord](https://discord.gg/GmcdVEUbJM) |
| **Blast**（Bware Labs） | 面向主网和测试网的去中心化 API。**注意与 `blastapi.io` 的免费公共端点同源**，后者实测限 10 块跨度 | [官网](https://blastapi.io/) · [文档](https://docs.blastapi.io) · [Discord](https://discord.gg/SaRqmRUjjQ) |
| **BlockPi** | 主打性能与速度的 RPC 服务 | [官网](https://blockpi.io/) · [文档](https://docs.blockpi.io/) · [GitHub](https://github.com/BlockPILabs) · [Discord](https://discord.com/invite/xTvGVrGVZv) |
| **Cloudflare 以太坊网关** | 曾提供免密钥公共端点。**实测 `cloudflare-eth.com` 已返回 "Cannot fulfill request"，不可用** | [产品页](https://www.cloudflare.com/products/web3/) ← 原 `/application-services/products/web3/` 已重定向 |
| **GetBlock** | 区块链即服务 | [官网](https://getblock.io/) · [文档](https://docs.getblock.io/) |
| **Node RPC** | 高性价比 EVM JSON-RPC 提供商。**实测域名 A 记录解析到 `127.0.0.1`，SSL 握手失败，判定已失效** | ~~[官网](https://www.noderpc.xyz/)~~ · ~~[文档](https://docs.noderpc.xyz/node-rpc)~~ |
| **NOWNodes** | 全节点和区块浏览器。**文档已从 gitbook 迁走** | [官网](https://nownodes.io/) · [文档](https://nownodes.io/docs) ← 原 `nownodes.gitbook.io/documentation` 已 404 |
| **Rivet** | 基于开源软件的以太坊/以太经典 API。**实测返回 HTTP 525（Cloudflare 回源 SSL 握手失败），源站已停** | ~~[官网](https://rivet.cloud)~~ · ~~[文档](https://rivet.cloud/docs/)~~ |
| **SolidRPC** | EVM JSON-RPC，提供全节点、归档节点和免密钥公共访问 | [官网](https://solidrpc.io/) · [文档](https://solidrpc.io/docs) · [GitHub](https://github.com/SolidRPC) |
| **Zmok** | 以速度见长，提供 JSON-RPC / WebSocket | [官网](https://zmok.io/) · [文档](https://docs.zmok.io/) · [GitHub](https://github.com/zmok-io) · [Discord](https://discord.gg/fAHeh3ka6s) |
| **Etherscan** | 区块浏览器 + 交易 API。**注意它是浏览器 API，不是通用 JSON-RPC**，查内部交易/代币转移更方便 | [文档](https://docs.etherscan.io/) |
| **Blockscout** | 开源区块浏览器，可自建 | [文档](https://docs.blockscout.com/) |

> [!NOTE]
> **本文 §3 实测过的免费端点，多数不在这份 upstream 清单里**——因为它们不是商业服务商，而是社区/公司提供的公共福利：`ethereum-rpc.publicnode.com`（AllNodes 运营）、`eth.drpc.org`、`mainnet.gateway.tenderly.co`、`rpc.flashbots.net`。免费端点的清单会变动，用之前先探活。

### 开发工具 {#development-tools}

这一类是各语言的客户端库。

| 库 | 语言 | 链接 |
| --- | --- | --- |
| **go-ethereum** | Go | 见 [Golang 篇](<编程语言/Golang.md>)；**Go 侧唯一推荐** |
| **alloy** | Rust | [GitHub](https://github.com/alloy-rs/alloy) — 新项目主流，`ethers-rs` 已维护模式 |
| **viem** | TypeScript | [viem.sh](https://viem.sh) — TS 新项目主流 |
| **web3j** | Java / Android / Kotlin / Scala | [GitHub](https://github.com/web3j/web3j) · [文档](https://docs.web3j.io/) · [Gitter](https://app.gitter.im/#/room/#web3j_web3j:gitter.im) |
| **ethers-kt** | Kotlin / Java / Android | [GitHub](https://github.com/Kr1ptal/ethers-kt) · [示例](https://github.com/Kr1ptal/ethers-kt/tree/master/examples) · [Discord](https://discord.gg/rx35NzQGSb) — 异步高性能，Kotlin 协程场景优于 web3j |
| **Nethereum** | .NET / C# | [GitHub](https://github.com/Nethereum/Nethereum) · [文档](https://docs.nethereum.com/docs/getting-started/welcome/) · [Discord](https://discord.com/invite/jQPrR58FxX) |
| **web3.py** | Python | [官网](https://snakecharmers.ethereum.org/) · [GitHub](https://github.com/ethereum/web3.py) · [Gitter](https://app.gitter.im/#/room/#ethereum_web3.py:gitter.im) |
| **eth.zig** | Zig | [GitHub](https://github.com/StrobeLabs/eth.zig) · [文档](https://ethzig.org) · [示例](https://github.com/StrobeLabs/eth.zig/tree/main/examples) — 支持编译时 ABI 编码 |
| **Tatum** | 多语言 SDK | [官网](https://tatum.io/) · [GitHub](https://github.com/tatumio/) · [文档](https://docs.tatum.io/) · [Discord](https://discord.gg/EDmW3kjTC9) — 一站式平台，抽象层级较高 |

### 区块链服务 {#blockchain-services}

这一类不是节点，而是**已经索引好的数据 API**——你查"某地址的全部代币转账"时，它们比裸 JSON-RPC 方便得多。做对账 demo 时值得对照：它们提供的正是你想自建的东西。

| 服务 | 定位 | 链接 |
| --- | --- | --- |
| **Moralis** | 企业级 EVM API。**已改名，官网跳转到 `developers.moralis.com`；原 GitHub 组织 `MoralisWeb3` 返回 404** | [官网](https://developers.moralis.com/) · [文档](https://docs.moralis.io/) · [论坛](https://forum.moralis.io/) |
| **Covalent / Goldrush** | 支持 200+ 条链的数据 API。**已改名 Goldrush，文档跳转到 `goldrush.mintlify.app`** | [官网](https://www.covalenthq.com/) · [文档](https://goldrush.mintlify.app/docs/api-reference/foundational-api/cross-chain/get-address-activity) · [Discord](https://www.covalenthq.com/discord/) |
| **Codex** | 覆盖数十条链的实时数据 API | [官网](https://www.codex.io/) · [文档](https://docs.codex.io) · [浏览器](https://docs.codex.io/explore) · [GitHub](https://github.com/Codex-Data) · [Discord](https://discord.com/invite/mFpUhT3vAq) |
| **Chainbase** | 一站式 Web3 数据基础设施 | [官网](https://chainbase.com/) · [文档](https://docs.chainbase.com/) · [Discord](https://discord.gg/Wx6qpqz4AF) |
| **Chainstack** | 弹性、专用的节点即服务 | [官网](https://chainstack.com) · [文档](https://docs.chainstack.com/) · [API 参考](https://docs.chainstack.com/reference/ethereum-getting-started) |
| **Coinbase Cloud Node** | 区块链基础设施 API（原 Coinbase Developer Platform） | [官网](https://www.coinbase.com/developer-platform) · [文档](https://docs.cdp.coinbase.com/) |
| **DataHub**（Figment） | 支持主网和测试网的 Web3 API | [官网](https://www.figment.io/) · [文档](https://docs.figment.io/) |
| **BlockCypher** | 以太坊 Web API，老牌服务 | [官网](https://www.blockcypher.com/) · [文档](https://www.blockcypher.com/dev/ethereum/) |
| **Tokenview** | 通用多链 API 平台 | [官网](https://services.tokenview.io/) · [文档](https://services.tokenview.io/docs/?type=api) · [GitHub](https://github.com/Tokenview) |
| **NFTPort** | 数据和 NFT 铸造 API。**实测 TLS 协议版本告警，CNAME 指向 Webflow，站点已下架；GitHub 组织亦 404** | ~~[官网](https://www.nftport.xyz/)~~ · ~~[文档](https://docs.nftport.xyz/)~~ |
| **Watchdata** | 区块链 API 访问。**实测 SSL 证书不匹配，域名解析到裸 IP（非 CDN），判定已易主或停用** | ~~[官网](https://watchdata.io/)~~ · ~~[文档](https://docs.watchdata.io/)~~ |

### 失效与改名清单

2026-12-16 逐条实测（curl + `dig` 区分真死与 DNS 污染）的结果汇总。**原清单 97 条链接中 10 条失效、3 家改名。**

**判定已失效（建议不要再访问）**

| 域名 | 实测证据 | 判定依据 |
| --- | --- | --- |
| `www.noderpc.xyz` / `docs.noderpc.xyz` | `dig` 返回 **A 记录 = 127.0.0.1**；SSL `SSL_ERROR_SYSCALL` | 解析到本地回环，典型的域名劫持/停放特征，非 DNS 污染 |
| `rivet.cloud` | HTTP **525**（Cloudflare 回源 SSL 握手失败），IP 为 Cloudflare 段 | CDN 在、源站已停 |
| `watchdata.io` | SSL 证书不匹配；解析到 `87.228.8.93`（德国 ISP 裸 IP，非 CDN） | 域名已易主或停用 |
| `www.nftport.xyz` / `docs.nftport.xyz` | TLS `tlsv1 alert protocol version`；CNAME → `proxy-ssl.webflow.com` | Webflow 站点已下架 |
| `cloudflare-eth.com` | **同一域名在不同探测方式下有三种表现**（本表为全仓库唯一权威，其余篇目一律指向这里）：① 发 JSON-RPC 请求 → HTTP 200 但响应体是 `Cannot fulfill request`，或 JSON-RPC 错误 `-32046 Cannot fulfill request`；② 直接 GET 根路径 → 301 跳到 `www.cloudflare.com/products/web3/` 产品介绍页；③ 浏览器访问 → 落到 Cloudflare 的 Web3 产品营销页 | 服务已下线，域名被复用为产品页。**注意 HTTP 200 不代表可用**——必须校验响应体是不是合法 JSON-RPC |
| `rpc.eth.gateway.fm` | 响应体：`This endpoint is no longer available. Contact sales...` | 官方明示停用 |
| `eth.llamarpc.com` | 返回 Cloudflare 质询 HTML 而非 JSON | 需浏览器过质询，程序不可直连 |
| `nownodes.gitbook.io/documentation` | HTTP 404 | 文档已迁至 `nownodes.io/docs` |
| `docs.infura.io/api` | HTTP 404（但 `docs.infura.io/` = 200） | 路径迁移 |
| `github.com/MoralisWeb3` / `github.com/nftport` | HTTP 404 | 组织已改名/删除 |

**改名但仍在运营（链接需更新）**

| 原名 | 现名 | 实测重定向 |
| --- | --- | --- |
| Moralis | Moralis Developers | `moralis.io` → `developers.moralis.com` |
| Covalent | Goldrush | `covalenthq.com/docs/api/` → `goldrush.mintlify.app` |
| Gitter 频道 | 同域名 | `gitter.im/...` → `app.gitter.im/#/room/#...`（Gitter 已进入维护模式） |

> [!WARNING]
> **核验链接别只信命令行。** 本机 `curl` 会因 DNS 污染给出假失败——`blockscout.com` 曾被解析到 Facebook 的 IP 段。反过来也成立：`curl` 返回 000 或 SSL 错误时，要用 `dig +short A <域名> @1.1.1.1` 分辨"解析到 127.0.0.1 / 无关 IP"（真死或被劫持）和"解析正常但握手失败"（可能是本地网络问题）。本节的判定都附了 `dig` 证据。

## 延伸阅读 {#further-reading}

- [JSON-RPC](JSON-RPC.md) — 所有这些库的底层协议，含方法分层与实测返回
- [Golang：面向 Go 开发者的以太坊](<编程语言/Golang.md>) — Go 侧完整教学主线与可跑演练
- [节点和客户端](../基础主题/节点和客户端/节点和客户端.md) — 自建节点时的客户端选型
- [归档节点](../基础主题/节点和客户端/归档节点.md) — 为什么"历史状态"需要单独的节点类型（对应 §3 的三条边界）
- [开发网络](../以太坊技术栈/开发网络.md) — 本地起链，不依赖任何公共端点

_知道对你有帮助的社区资源？欢迎编辑本页补充。_

## 相关主题 {#related-topics}

- [节点和客户端](../基础主题/节点和客户端/节点和客户端.md)
- [开发框架](../以太坊技术栈/开发框架.md)
- [数据与分析](数据与分析/数据与分析.md) — 已经索引好的数据服务，与本篇 §5.3 同类

## 相关教程 {#related-tutorials}

- [设置 Web3.js 以在 JavaScript 中使用以太坊区块链](https://ethereum.org/zh/developers/tutorials/set-up-web3js-to-use-ethereum-in-javascript/) _——在项目中设置 Web3.js 的步骤。新项目建议改用 [viem](https://viem.sh)，见 §4_
- [从 JavaScript 调用智能合约](https://ethereum.org/zh/developers/tutorials/calling-a-smart-contract-from-javascript/) _——以 DAI 代币为例，学习用 JavaScript 调用合约函数_
