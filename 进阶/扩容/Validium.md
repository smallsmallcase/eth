---
title: Validium
description: "Validium：用有效性证明保证交易正确、但把交易数据放在链下的扩容方案。"
lang: zh
sidebarDepth: 3
---

> **本文要点**
> - Validium 像零知识汇总一样用有效性证明校验交易，但交易数据存在链下，不上以太坊主网
> - 链下数据换来约 9,000+ TPS 的高吞吐量和低费用，代价是数据可用性风险
> - 数据可用性管理者（DAC 或质押参与者）负责保管数据；他们隐瞒数据时，用户可能提不了款
> - Volition 把零知识汇总和 Validium 结合，让用户按交易自选数据可用性模式

Validium 是一种[扩容方案](扩容.md)：像[零知识汇总](零知识汇总.md)一样用有效性证明强制保证交易的完整性，但不把交易数据存在[以太坊](https://ethereum.org/zh/)主网上。链下数据可用性带来一些权衡，也换来了可扩展性的大幅提升——Validium 每秒可处理[约 9,000 笔甚至更多交易](https://blog.matter-labs.io/zkrollup-vs-validium-starkex-5614e38bc263)。

## 前提条件 {#prerequisites}

先读懂[以太坊扩容](扩容.md)和[二层网络](https://ethereum.org/zh/layer-2)两篇，再来看本篇。

## 什么是 Validium？ {#what-is-validium}

Validium 采用链下数据可用性和链下计算，在主网之外处理交易以提高吞吐量。和零知识汇总一样，Validium 发布[零知识证明](https://ethereum.org/zh/glossary/#zk-proof)，在以太坊上验证链下交易，防止无效状态转换，增强链的安全保障。

这些「有效性证明」可以是 ZK-SNARK（零知识简洁非交互式知识论证）或 ZK-STARK（零知识可扩展透明知识论证）。延伸阅读：[零知识证明](https://consensys.net/blog/blockchain-explained/zero-knowledge-proofs-starks-vs-snarks/)。

Validium 用户的资金由以太坊上的智能合约控制。和零知识汇总一样，Validium 的提款近乎即时：提款请求的有效性证明在主网验证通过后，用户提供[默克尔证明](https://ethereum.org/zh/developers/tutorials/merkle-proofs-for-offline-data-integrity/)，证明自己的提款交易包含在已验证的批次中，链上合约即可处理提款。

但 Validium 用户的资金也可能被冻结、提款受限：如果链上的数据可用性管理者向用户隐瞒链下状态数据，用户拿不到交易数据，就算不出证明资金所有权、执行提款所需的默克尔证明。

这正是 Validium 与零知识汇总的主要区别——两者在数据可用性光谱上的位置不同。数据存储方式不同，安全性和免信任程度也随之不同。

## Validium 如何与以太坊交互？ {#how-do-validiums-interact-with-ethereum}

Validium 是构建在以太坊之上的扩容协议：交易在链下执行，但整条链由部署在主网上的一组智能合约管理，包括：

1. **验证者合约**：状态更新时，验证运营者提交的证明——既包括证明链下交易正确性的有效性证明，也包括验证链下交易数据确实存在的数据可用性证明。

2. **主合约**：存储区块生产者提交的状态承诺（默克尔根），在有效性证明通过链上验证后更新 Validium 状态，并处理存款和提款。

Validium 还依赖以太坊主链提供两样东西：

### 结算 {#settlement}

Validium 上的交易，要等父链验证其有效性后才算完全确认；链上发生的一切业务最终都必须在主网结算。以太坊还给 Validium 用户提供「结算保证」：链下交易一旦提交上链，就无法撤销或更改。

### 安全性 {#security}

以太坊作为结算层，同时保证 Validium 状态转换的有效性：链下交易由以太坊基础层上的智能合约验证。

链上验证者合约认定证明无效，交易就被拒绝。运营者想更新 Validium 状态，必须先满足以太坊协议强制执行的有效性条件。

## Validium 如何工作？ {#how-does-validium-work}

### 交易 {#transactions}

用户把交易提交给运营者——负责在 Validium 链上执行交易的节点。有的 Validium 用单一运营者运行整条链，有的靠[权益证明（PoS）](../../基础主题/共识机制/权益证明%20(PoS)/权益证明%20(PoS).md)机制轮换运营者。

运营者把交易聚合成批次，送进证明电路。电路以交易批次（及其他相关数据）为输入，输出一个有效性证明，验证这些操作是否正确执行。

### 状态承诺 {#state-commitments}

Validium 的状态哈希成一棵默克尔树，树根存在以太坊的主合约里。这个默克尔根（也叫状态根）是对链上账户和余额当前状态的密码学承诺。

执行状态更新时，运营者在执行交易后计算新状态根，提交给链上合约。有效性证明验证通过，提议的状态就被接受，Validium 切换到新状态根。

### 存款和提款 {#deposits-and-withdrawals}

用户向链上合约存入 ETH（或任何兼容 ERC 的代币），资金就从以太坊进入 Validium。合约把存款事件中继到链下，用户地址记入等额金额；运营者还会把这笔存款交易纳入新批次。

要把资金转回主网，用户发起提款交易提交给运营者，运营者验证后纳入批次。用户在 Validium 上的资产在退出系统前会被销毁。批次对应的有效性证明验证通过后，用户调用主合约，提取初始存款的剩余部分。

作为抗审查机制，Validium 允许用户绕过运营者、直接从合约提款：向验证者合约提供默克尔证明，证明自己的账户包含在状态根中；证明被接受后，调用主合约的提款功能即可退出资金。

### 批次提交 {#batch-submission}

执行完一批交易，运营者把有效性证明提交给验证者合约，并向主合约提议新状态根。证明有效，主合约就更新 Validium 状态，最终确定该批次交易的结果。

与零知识汇总不同，Validium 的区块生产者不必发布批次的交易数据（只发布区块头）。所以 Validium 是纯链下扩容协议，而不是用 Blob、calldata 或两者结合在主链上发布状态数据的「混合」扩容协议（即[二层（L2）](https://ethereum.org/zh/layer-2/)）。

### 数据可用性 {#data-availability}

Validium 采用链下数据可用性模型：运营者把所有交易数据存在以太坊主网之外。链上数据占用少了，可扩展性就高了（吞吐量不再受以太坊数据处理能力限制），用户费用也低了（上链发布数据的成本下降）。

但链下数据可用性有个隐患：创建或验证默克尔证明所需的数据可能拿不到。运营者一旦作恶，用户可能无法从链上合约提取资金。

各种 Validium 方案的对策是把状态数据的存储去中心化：强制区块生产者把底层数据发给「数据可用性管理者」，由他们存储链下数据，并在用户请求时提供。

数据可用性管理者对每个 Validium 批次签名，证明链下交易数据可用。这些签名构成「可用性证明」，链上验证者合约批准状态更新前会先检查它。

各方案的管理方式不同：有的依赖受信任方存储状态数据，有的随机分配验证者承担这一任务。

#### 数据可用性委员会（DAC） {#data-availability-committee}

一些 Validium 指定一组受信任实体，统称数据可用性委员会（DAC），负责存储状态副本、提供数据可用性证明。DAC 实现简单，成员少，需要协调的也少。

但用户必须信任 DAC 会在需要时（比如生成默克尔证明）提供数据。委员会成员有可能[被恶意行为者攻破](https://notes.ethereum.org/DD7GyItYQ02d0ax_X-UbWg?view)，进而隐瞒链下数据。

[了解更多：Validium 中的数据可用性委员会](https://medium.com/starkware/data-availability-e5564c416424)。

#### 绑定数据可用性 {#bonded-data-availability}

另一些 Validium 要求数据存储参与者先在智能合约中质押（锁定）代币，才能承担角色。质押是「保证金」，担保数据可用性管理者诚实行事，降低信任假设；未能证明数据可用，保证金就被罚没。

在绑定数据可用性方案中，任何人提供所需质押，都可能被分配去保管链下数据。合格管理者的范围扩大了，DAC 的中心化问题随之缓解。更重要的是，它靠密码经济学激励防范作恶，比指定受信任方保管离线数据安全得多。

[了解更多：Validium 中的绑定数据可用性](https://blog.matter-labs.io/zkporter-a-breakthrough-in-l2-scaling-ed5e48842fbf)。

## Volition 与 Validium {#volitions-and-validium}

Validium 优势不少，权衡也明显（尤其是数据可用性）。和许多扩容方案一样，Validium 适合特定用例——Volition 因此而生。

Volition 把零知识汇总和 Validium 链结合起来，允许用户在两种方案之间切换：某些交易用 Validium 的链下数据可用性，需要时又能切换到链上数据可用性（零知识汇总）。用户由此可以按自己的具体情况自由选择权衡。

去中心化交易所（DEX）做高价值交易时，可能更青睐 Validium 的可扩展性，以及它限制公众访问交易数据的能力。注意：把数据留在链下只是限制了谁能看到它，并不等于密码学意义上的隐私——机密性取决于部署的访问控制和隐私机制，数据对运营者和任何持有者仍然可见。DEX 也可以为追求更高安全保证和免信任性的用户提供零知识汇总模式。

## Validium 与 EVM 兼容性 {#validiums-and-evm-compatibility}

和零知识汇总一样，Validium 主要适合代币交换、支付这类简单应用。在零知识证明电路里证明 [EVM](../../基础主题/以太坊虚拟机%20(EVM)/以太坊虚拟机%20(EVM).md) 指令的开销巨大，想支持通用计算和智能合约执行很难。

一些 Validium 项目绕道而行：把兼容 EVM 的语言（如 Solidity、Vyper）编译成专为高效证明优化的自定义字节码。缺点是新造的零知识友好虚拟机可能缺少重要的 EVM 操作码，开发者必须直接用高级语言写代码才有最佳体验。这又引出更多问题：开发者被迫用全新的开发栈构建去中心化应用（dapp），与现有以太坊基础设施的兼容性也被破坏。

另一些团队则在为 ZK 证明电路优化现有 EVM 操作码，目标是零知识以太坊虚拟机（zkEVM）：兼容 EVM、能生成证明验证程序执行正确性的虚拟机。有了 zkEVM，Validium 链就能在链下执行智能合约，再提交有效性证明供以太坊验证链下计算（无需重新执行）。

[了解更多：zkEVM](https://www.alchemy.com/overviews/zkevm)。

## Validium 如何扩展以太坊？ {#scaling-ethereum-with-validiums}

### 1. 链下数据存储 {#offchain-data-storage}

二层扩容项目（如乐观汇总和零知识汇总）在一层（L1）上发布部分交易数据，用纯链下协议（如 [Plasma](等离子体.md)）的无限可扩展性换取安全性。代价是汇总的可扩展性受以太坊主网数据带宽限制——[数据分片](https://ethereum.org/zh/roadmap/danksharding/)提议提升以太坊的数据存储能力，正是为此。

Validium 把所有交易数据留在链下，只在向主链中继状态更新时发布状态承诺（和有效性证明）。有效性证明的存在，又让 Validium 比 Plasma、[侧链](侧链.md)等纯链下方案更安全。以太坊在验证链下交易前要处理的数据量减少了，主网吞吐量因此大幅扩展。

### 2. 递归证明 {#recursive-proofs}

递归证明是「验证其他证明」的有效性证明：递归聚合多个证明，直到生成一个能验证所有先前证明的最终证明。每个证明能覆盖的交易更多，区块链的处理速度随之提升。

通常，Validium 运营者提交给以太坊的每个有效性证明只验证单个区块的完整性。而一个递归证明可以同时确认多个 Validium 区块——证明电路把几个区块证明递归聚合成一个最终证明。链上验证者合约接受递归证明后，所有底层区块立即最终确定。

## Validium 的优缺点 {#pros-and-cons-of-validium}

| 优点 | 缺点 |
| --- | --- |
| 有效性证明强制保证链下交易的完整性，运营者无法最终确定无效状态更新。 | 生成有效性证明需要专用硬件，带来中心化风险。 |
| 资金效率更高：提款回以太坊没有延迟。 | 对通用计算/智能合约的支持有限，开发需要专门语言。 |
| 在高价值应用中，不易受到欺诈证明系统面临的某些经济攻击。 | 生成 ZK 证明算力要求高，低吞吐量应用不划算。 |
| 不向以太坊主网发布调用数据，用户 Gas 费用更低。 | 主观最终性较慢（生成 ZK 证明需 10~30 分钟），但完全最终性更快，因为没有争议期延迟。 |
| 适合优先考虑交易隐私和可扩展性的用例，如交易、区块链游戏。 | 用户可能被阻止提款：生成所有权默克尔证明需要链下数据始终可用。 |
| 链下数据可用性带来更高吞吐量和可扩展性。 | 安全模型依赖信任假设和密码经济学激励，不像零知识汇总那样纯粹依赖密码学安全机制。 |

### 使用 Validium/Volition {#use-validium-and-volitions}

多个项目提供 Validium 和 Volition 实现，可以集成到你的 dapp 中：

**StarkWare StarkEx**——*基于有效性证明的以太坊二层可扩展性方案，可在零知识汇总或 Validium 数据可用性模式下运行。*

- [文档](https://docs.starkware.co/starkex-v4/starkex-deep-dive/data-availability-modes#validium)
- [网站](https://starkware.co/starkex/)

**Matter Labs zkPorter**——*二层扩容协议，用结合 zkRollup 与分片思想的混合方法解决数据可用性问题；支持任意数量的分片，每个分片有自己的数据可用性策略。*

- [博客](https://blog.matter-labs.io/zkporter-a-breakthrough-in-l2-scaling-ed5e48842fbf)
- [文档](https://docs.zksync.io/zksync-protocol/rollup/data-availability)
- [网站](https://zksync.io/)

## 延伸阅读 {#further-reading}

- [Validium 与二层「二乘二矩阵」——第 99 期](https://www.buildblockchain.tech/newsletter/issues/no-99-validium-and-the-layer-2-two-by-two)
- [零知识汇总与 Validium](https://blog.matter-labs.io/zkrollup-vs-validium-starkex-5614e38bc263)
- [Volition 与新兴的数据可用性光谱](https://medium.com/starkware/volition-and-the-emerging-data-availability-spectrum-87e8bfa09bb)
- [以太坊汇总实用指南](https://web.archive.org/web/20241108192208/https://research.2077.xyz/the-practical-guide-to-ethereum-rollups)
