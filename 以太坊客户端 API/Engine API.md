---
title: Engine API（引擎 API）
description: 同一节点内共识客户端驱动执行客户端的内部 JSON-RPC 接口：职责划分、核心方法、版本演进、JWT 鉴权与出块时序。
lang: zh
sidebarDepth: 2
chats:
  - "[节点与客户端](obsidian://vault-operator-chat?id=2026-12-13-73154d629276)"
---

> **本文要点**
> - 「节点」不是一台机器，而是**同一台机器上的两个进程**：执行客户端（EL）+ 共识客户端（CL）
> - Engine API 是这两个进程之间的**内部** JSON-RPC 通道，默认端口 8551，强制 JWT 鉴权，只绑 localhost
> - 方向是单向的：**共识客户端驱动执行客户端**——CL 握着方向盘（链头、出块时机），EL 握着引擎（EVM、状态）
> - 四个核心方法：`forkchoiceUpdated`（告知链头/请求出块）、`getPayload`（取区块）、`newPayload`（验区块）、`exchangeCapabilities`（握手）
> - 每出一个块、每收一个块都要来回调用数次；一个 12 秒的时隙（slot）内时间预算极紧
> - 8551 端口一旦暴露公网，等于把节点的方向盘交出去——谁能调 `forkchoiceUpdated`，谁就能决定你跟随哪条链

## 前提条件 {#prerequisites}

阅读本文前建议先了解[节点架构](../基础主题/节点和客户端/节点架构.md)（执行客户端与共识客户端的分工）、[权益证明（PoS）](../基础主题/共识机制/权益证明%20(PoS)/权益证明%20(PoS).md)，以及[对外 JSON-RPC API](JSON-RPC.md)——后者是本文的对照物。

## 为什么需要这个 API {#why}

### 一个节点 = 两个进程

以太坊语境下的「节点」，指的是**一个执行客户端实例 + 一个共识客户端实例**（想提议区块还要再加一个验证者客户端）。它们是两个独立的软件进程，但按惯例跑在**同一台机器**上，合起来才构成一个节点。

[运行节点](../基础主题/节点和客户端/运行节点.md)里写得很直白：

> 出于安全和稳定性考虑，两个客户端应跑在**同一台机器**上，且都必须知道这个 `jwtsecret` 路径——它用于验证二者之间的本地 RPC 连接。

各客户端的默认配置也印证了这点：Geth 用 `--authrpc.addr localhost --authrpc.vhosts="localhost" --authrpc.port 8551`，Reth 用 `--authrpc.addr 127.0.0.1 --authrpc.port 8551`，Besu 干脆只允许来自 `localhost` 的调用。**全是回环地址，不出网卡。**

### 职责被切开，谁也干不完一整件事

在[工作量证明（PoW）](../基础主题/共识机制/工作量证明%20(PoW)/工作量证明%20(PoW).md)时代，单靠一个执行客户端就能跑起完整节点——它自己挖矿、自己决定链头、自己执行交易。切换到 PoS 之后，这套能力被劈成了两半：

| 执行客户端**有** | 共识客户端**有** |
| --- | --- |
| EVM、交易池、状态树、收据树 | 信标状态、分叉选择算法 |
| 执行/重新执行交易的能力 | 「哪条链是规范链」「现在该出块了」的判断 |
| 生成执行负载（交易列表 + 新状态根） | 跟踪链头、合理化、最终确定性 |
| 对外的 JSON-RPC 接口 | 自己的 P2P 网络（广播区块和证明） |
| | RANDAO 累积的随机性 |

于是出现了一个尴尬的局面：

- **执行客户端有「算力」但没有「方向盘」**。它能执行交易、算出新状态根，但 PoS 之后它**无从得知**当前链头是哪个区块、该在哪个父区块上继续、这一轮该不该由自己出块。这些判断依赖验证者有效余额、证明权重、分叉选择规则——全部在共识客户端手里。
- **共识客户端有「方向盘」但没有「引擎」**。它知道该出块了，可它**没有 EVM**，无法执行交易、算不出状态根。而信标区块里必须包含 `execution_payload`。

两者必须高频对话。[节点架构](../基础主题/节点和客户端/节点架构.md)用的词是「**驱动**」：

> 共识客户端通过 Engine API 的本地 RPC 连接来驱动执行客户端。

注意方向——是 CL 指挥 EL，不是平等协商。合并之后，执行客户端从「自己决定一切」降级成了「听命于共识层的引擎」。这也是它叫 **Engine** API 的原因。

### 那为什么不合成一个程序？

既然要这么密集地通信，写成一个进程不是更省事？这正是[节点和客户端](../基础主题/节点和客户端/节点和客户端.md#what-are-nodes-and-clients)里讲的**「封装复杂性」**设计哲学，收益远大于这条内部 API 的成本：

- **让合并平滑落地**——原有的执行客户端（Geth 等）不必重写成 PoS，只要加一个 Engine API 端点；PoS 逻辑全部放进新的共识客户端
- **客户端多样性**——6 个执行客户端 × 6 个共识客户端可以**任意组合**，而不需要 36 个独立实现。任何一边出 bug，另一边还能兜住
- **语言多样性**——Rust 的 Lighthouse 可以配 Go 的 Geth，Java 的 Teku 可以配 Rust 的 Reth
- **可复用**——执行客户端能单独拿去用在[二层（L2）生态](https://ethereum.org/zh/layer-2/)中

## 三套 API 的边界 {#three-apis}

一个节点上同时存在三套 RPC 接口，很容易混淆。这张表是本文的定位坐标：

| | **JSON-RPC** | **Engine API** | **信标 API（Beacon API）** |
| --- | --- | --- | --- |
| 谁暴露 | 执行客户端 | 执行客户端 | 共识客户端 |
| 谁来调用 | dapp、钱包、MetaMask、索引器 | **只有共识客户端** | 验证者客户端、区块浏览器、监控工具 |
| 典型端口 | 8545（HTTP）/ 8546（WS） | **8551** | 5052 |
| 鉴权 | 通常无（所以暴露公网极危险） | **jwtsecret 强制鉴权** | 视配置而定 |
| 面向对象 | 外部世界 | **节点内部** | 外部世界 |
| 规范 | [execution-apis](https://github.com/ethereum/execution-apis) | [execution-apis/src/engine](https://github.com/ethereum/execution-apis/blob/main/src/engine/common.md) | [beacon-APIs](https://ethereum.github.io/beacon-APIs/) |
| 本库文档 | [JSON-RPC.md](JSON-RPC.md) | 本文 | — |

三者形式上都是 JSON-RPC，区别只在**谁有权调用、调用什么、走哪个端口**。Engine API 本质上是 JSON-RPC 的一个受限子集，方法名统一以 `engine_` 前缀命名。

## 核心方法 {#methods}

### engine_exchangeCapabilities {#exchange-capabilities}

握手用。双方交换自己支持的方法列表，协商出本次连接可用的 Engine API 版本（V1/V2/V3/V4）。共识客户端启动时第一件事就是调它——如果版本对不上，节点根本跑不起来（典型症状是 CL 一直报 `SYNCING` 或连接被拒）。

### engine_forkchoiceUpdated {#forkchoice-updated}

**最重要、调用最频繁的方法**，承担两个职责：

1. **告知链头**——CL 把自己分叉选择的结果同步给 EL：`headBlockHash`、`safeBlockHash`、`finalizedBlockHash`。EL 据此切换规范链、重新组织本地状态、修剪分叉。这正是 [JSON-RPC](JSON-RPC.md#block-parameter) 里 `eth_getBalance` 能接受 `"safe"` 和 `"finalized"` 这两个区块参数的**数据来源**——没有 Engine API，执行客户端根本不知道哪个区块是「已最终确定」的。
2. **请求出块**——如果附带了 `payloadAttributes` 参数，就等于对 EL 说「顺便开始给我攒一个区块」。该对象包含：
   - `timestamp`——区块时间戳
   - `prevRandao`——RANDAO 揭示值，取代了 PoW 时代的 `difficulty` 字段，同时充当 EVM 里 `PREVRANDAO` 操作码的返回值
   - `suggestedFeeRecipient`——提议者收取优先小费的地址
   - `withdrawals`——本次要处理的验证者提款列表（Shanghai 升级后）

返回值是 `ForkchoiceState` 加上一个 **`payloadId`**——一张「取货凭证」，稍后用它调 `getPayload`。

### engine_getPayload {#get-payload}

凭 `payloadId` 取货。EL 返回打包好的**执行负载（ExecutionPayload）**：交易列表、`stateRoot`、`receiptsRoot`、`gasUsed`、`blockHash` 等，外加 `payloadValue`（本区块能为提议者带来多少收益）和 `blobsBundle`（Cancun 之后的 blob 数据）。

CL 拿到后把它塞进 `BeaconBlockBody.execution_payload` 字段。参见[区块提议](../基础主题/共识机制/权益证明%20(PoS)/区块提案.md#how-is-a-block-created)。

### engine_newPayload {#new-payload}

方向反过来——**验证别人提议的区块**。CL 从自己的 P2P 网络收到新区块后，把里面的执行负载丢给 EL：「你执行一遍，告诉我合不合法」。EL 在 EVM 中重放全部交易，校验状态根和收据根，返回三态之一：

- `VALID`——执行通过，状态根匹配
- `INVALID`——区块非法，CL 必须丢弃它（并可能据此罚没提议者）
- `SYNCING`——EL 还没同步到那个高度，暂时无法判断，CL 应稍后重试

这是「不要信任，要验证」在节点内部的具体落地：共识客户端**从不**相信对等节点发来的执行负载，一律交给本地 EVM 重算。

### 其他方法 {#other-methods}

- `engine_getPayloadBodiesByHashV1` / `engine_getPayloadBodiesByRangeV1`——按哈希或高度区间批量取执行负载主体，供 CL 做历史同步和检查点同步
- `engine_getBlobsV1`——V4 新增，让 CL 充当 blob 构建者时取 blob 数据
- `engine_exchangeTransitionConfigurationV1`——合并过渡期用的，**现已弃用**

### 版本演进 {#versions}

Engine API 的版本与网络升级一一对应，每次升级都在 `payloadAttributes` 和 `ExecutionPayload` 里加字段：

| 版本 | 对应升级 | 主要新增 |
| --- | --- | --- |
| **V1** | 合并（Paris / Bellatrix） | 基础四方法 |
| **V2** | Shanghai / Capella | `withdrawals`——验证者提款 |
| **V3** | Cancun / Deneb | `blobsBundle`、blob gas、`parentBeaconBlockRoot`、`getPayloadBodies*` |
| **V4** | Prague / Pectra | EIP-7685 执行请求（存款/提款/整合请求） |

## 一个时隙内的完整时序 {#slot-sequence}

以太坊用**时隙（slot）**计量时间：每个时隙 **12 秒**，32 个时隙（6.4 分钟）组成一个时段（epoch）。每个时隙都是一次向链上添加新区块的机会，且只选一名提议者。

时序图见 [[Engine API 时序图.drawio.svg]]，下面是文字版。

> **图中配色**：🟦 蓝 = 共识客户端动作 · 🟩 绿 = 执行客户端动作 · 🟪 紫 = 验证者客户端动作 · 🔷 青 = CL → EL 调用 · 🟧 橙 = EL → CL 返回 · 🟨 黄 = 分支判断

### 路径 A：本节点是提议者 {#proposer-path}

1. **验证者客户端**发现自己在本时隙被选为提议者——这个结果**提前两个时段**就由 RANDAO 确定了，所以有充足时间准备
2. **CL** 运行分叉选择算法，确定当前 `head` / `safe` / `finalized`
3. **CL → EL**：`engine_forkchoiceUpdated(fcs, payloadAttributes)`——既同步链头，又下达出块指令
4. **EL** 返回 `payloadId`，随即在后台从交易池打包交易、在 EVM 中执行、生成后状态（post-state）
5. **CL → EL**：`engine_getPayload(payloadId)`——按[诚实验证者规范](https://github.com/ethereum/consensus-specs/blob/master/specs/bellatrix/validator.md)，这一步在时隙开始后约 **T/3（4 秒）** 处发起。实践中许多提议者会等得更久，好让 EL 多收一些交易和 MEV 机会
6. **EL → CL**：返回完整的 `ExecutionPayload`
7. **CL** 组装 `BeaconBlockBody`，填入 `execution_payload`、`randao_reveal`、`attestations`、`proposer_slashings`、`attester_slashings`、`deposits`、`voluntary_exits`、`sync_aggregate`
8. **验证者客户端**用 BLS 私钥签名，得到 `SignedBeaconBlock`
9. **CL** 通过**共识层 P2P 网络** gossip 广播出去
10. **CL → EL**：再调一次 `engine_forkchoiceUpdated`，把 `headBlockHash` 指向刚提议的区块——让 EL 也切到新链头

### 路径 B：本节点收到别人的区块 {#attester-path}

1. **CL** 从共识层 gossip 网络收到 `SignedBeaconBlock`（即路径 A 第 9 步的产物）
2. **CL** 先验证共识层字段：父区块是否正确、是否对应正确的时隙、提议者索引是否符合预期、RANDAO 揭示是否有效、签名是否合法、提议者是否已被罚没
3. **CL → EL**：`engine_newPayload(executionPayload, versionedHashes, parentBeaconBlockRoot)`
4. **EL** 在 EVM 中重放全部交易，校验状态根与收据根
5. **EL → CL**：返回 `VALID` / `INVALID` / `SYNCING`
6. **CL** 据此决策：`VALID` 则更新分叉选择、把区块加入规范链；`INVALID` 则丢弃
7. **CL → EL**：`engine_forkchoiceUpdated` 切换链头
8. 本节点的验证者在时隙的 **2T/3（8 秒）** 处对新的 `head` 发出**证明（attestation）**，通过共识层 P2P 广播

> **时间预算有多紧**：从时隙开始到区块必须被广播出去，只有几秒；到证明截止只有 8 秒。这中间要完成分叉选择、一次 `forkchoiceUpdated` 往返、EL 打包并执行最多上百万 gas 的交易、一次 `getPayload` 往返、签名、gossip 传播。**这也是为什么两个客户端必须跑在同一台机器上**——跨机器走网络，光是 RTT 就可能吃掉宝贵的几百毫秒，导致错过提议或验证超时。

## 鉴权：jwtsecret {#authentication}

Engine API 的权限大到离谱：谁能调 `engine_forkchoiceUpdated`，谁就能让你的节点跟随他指定的链头；谁能调 `engine_newPayload`，谁就能让你的 EVM 去执行任意垃圾数据。所以它**必须**鉴权。

机制是 [JWT（HS256）](https://jwt.io/)：

```shell
openssl rand -hex 32 > jwtsecret
```

执行客户端在一个已知路径生成这个 32 字节的共享密钥，共识客户端配置同一个路径。每次调用 Engine API 时，CL 用该密钥签一个 JWT 放在 `Authorization: Bearer` 头里；EL 校验签名，并检查 `iat`（签发时间）声明——**超出 ±60 秒即拒绝**，以此防重放。

各客户端的配置标志（详见[运行节点](../基础主题/节点和客户端/运行节点.md)）：

| 客户端 | 标志 |
| --- | --- |
| Geth | `--authrpc.addr localhost --authrpc.vhosts="localhost" --authrpc.port 8551 --authrpc.jwtsecret=/path/to/jwtsecret` |
| Besu | `--engine-rpc-enabled=true --engine-jwt-enabled=true --engine-jwt-secret=/path/to/jwtsecret` |
| Erigon | `--authrpc.jwtsecret=/path/to/jwtsecret` |
| Nethermind | `--JsonRpc.JwtSecretFile=/path/to/jwtsecret` |
| Reth | `--authrpc.jwtsecret /path/to/jwtsecret --authrpc.addr 127.0.0.1 --authrpc.port 8551` |

**安全红线**：8551 端口绝不能暴露到公网。绑定地址必须是 `localhost` / `127.0.0.1`，`--authrpc.vhosts` 不要设成 `"*"`。

## 部署形态 {#deployment}

### 能不能分两台机器？

**技术上可以，实践上不建议。** Engine API 走 HTTP，跨机器能通。但：

- **延迟**——见上文的时间预算，出块窗口以秒计
- **安全**——JWT 令牌要在网络上传输，8551 要对外开放，攻击面陡增
- 所以官方文档和各客户端默认配置都是 localhost

### 真正会被拆开的是别处

- **验证者客户端 ↔ 共识客户端**：[Teku](../基础主题/节点和客户端/节点和客户端.md#teku) 明确支持「信标节点和验证者客户端可以作为单个进程一起运行，这对独立质押者很方便；也可以分开运行，以应对复杂的质押操作」，并配合 [Web3Signer](https://github.com/ConsenSys/web3signer/) 做远程签名和罚没保护
- **MEV-Boost 中间件**：插在 CL 和 EL 之间，见下节

### MEV-Boost：Engine API 的「劫持者」 {#mev-boost}

[最大可提取价值（MEV）](../进阶/最大可提取价值%20(MEV).md#builder-api)里提到：

> Builder API 是 Engine API 的修改版——Engine API 本来是共识层客户端向执行层客户端请求执行负载的接口。

MEV-Boost 正是这样工作的：CL 以为自己在跟本地 EL 说话，实际上请求被 MEV-Boost 截获，转发给外部**区块构建者（block builder）**网络。构建者竞价，MEV-Boost 选出「出价 + MEV 小费」最高的**盲化执行负载头**返回给 CL；CL 签名后，构建者才揭示完整负载。

本地 EL 在这套流程里退化成**兜底方案**——万一构建者没及时响应，提议者还能用本地构建的区块，避免白白错过提议奖励。

这也从侧面说明了 Engine API 设计得好：接口足够干净，以至于可以在不改共识客户端的前提下整个替换掉「区块从哪来」这件事。

## 延伸阅读 {#further-reading}

- [Engine API 规范（execution-apis）](https://github.com/ethereum/execution-apis/blob/main/src/engine/common.md)
- [Engine API 鉴权规范](https://github.com/ethereum/execution-apis/blob/main/src/engine/authentication.md)
- [诚实验证者规范（Bellatrix）](https://github.com/ethereum/consensus-specs/blob/master/specs/bellatrix/validator.md)
- [封装复杂性 – Vitalik Buterin，2022](https://vitalik.eth.limo/general/2022/02/28/complexity.html)
- [合并](https://ethereum.org/zh/roadmap/merge/)

## 相关主题 {#related-topics}

- [节点架构](../基础主题/节点和客户端/节点架构.md)——执行客户端、共识客户端、验证者的分工
- [JSON-RPC API](JSON-RPC.md)——执行客户端对外的公共接口
- [节点和客户端](../基础主题/节点和客户端/节点和客户端.md)——客户端清单与多样性
- [运行节点](../基础主题/节点和客户端/运行节点.md)——含各客户端的 jwtsecret 配置示例
- [区块提议](../基础主题/共识机制/权益证明%20(PoS)/区块提案.md)——信标区块的完整字段
- [区块](../基础主题/区块.md)
- [弱主观性](../基础主题/共识机制/权益证明%20(PoS)/弱主观性.md)——检查点同步的信任假设
- [最大可提取价值（MEV）](../进阶/最大可提取价值%20(MEV).md)
