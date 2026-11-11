---
title: "Gas 与费用"
metaTitle: "以太坊 Gas 与费用：技术概述"
description: "以太坊 Gas 费详解：计算方式、基础费用与优先费的机制，以及 Gas 在网络安全和交易处理中的作用。"
lang: zh
---

> **本文要点**
> - Gas 衡量执行操作的计算工作量；gas 费 = 消耗的 Gas × 单位 Gas 价格，以 ETH 支付
> - 费用由协议设定的基础费用（销毁）和用户设定的优先费（归验证者）组成
> - 基础费用随区块拥堵程度每个区块最多涨跌 12.5%，让费用可预测、让持续满块不可持续
> - gas 上限防止无限计算：设少了交易被拒，执行中耗尽则回滚但费用照扣
> - L2 扩容是降低 gas 成本的主要方向

Gas 是[以太坊](https://ethereum.org/zh/)网络运行的燃料，就像汽车需要汽油才能行驶。

## 前提条件 {#prerequisites}

建议先读[交易](交易.md)和 [EVM](以太坊虚拟机%20(EVM)/以太坊虚拟机%20(EVM).md)。

## 什么是 Gas？ {#what-is-gas}

Gas 是衡量在以太坊网络上执行特定操作所需计算工作量的单位。

每笔交易都要消耗计算资源，而这些资源必须付费——这样才能确保以太坊不受垃圾信息攻击，也不会陷入无限计算循环。这笔费用就是 gas 费。

gas 费 = **执行操作消耗的 Gas 数量 × 单位 Gas 的价格**。无论交易成功还是失败，都必须支付。

![EVM 操作中需要消耗 gas 的环节示意图](https://ethereum.org/content/developers/docs/gas/gas.png)
_图表改编自[以太坊 EVM 图解](https://takenobu-hs.github.io/downloads/ethereum_evm_illustrated.pdf)_

gas 费必须用以太坊的原生货币以太币（ETH）支付。Gas 价格通常以 gwei 报价：1 gwei = 十亿分之一 ETH（0.000000001 ETH，即 10<sup>-9</sup> ETH）。说「Gas 价格是 1 gwei」，比说「0.000000001 ETH」方便得多。

gwei 是 giga-wei 的缩写，即 10 亿 wei。wei 是 ETH 的最小单位，名字来自 [b-money](https://www.investopedia.com/terms/b/bmoney.asp) 的创造者[戴伟（Wei Dai）](https://wikipedia.org/wiki/Wei_Dai)。

## gas 费是如何计算的？ {#how-are-gas-fees-calculated}

提交交易时，你可以设定愿意支付的费用。这本质上是在竞标「把交易打包进下一个区块」：出价太低，验证者不太可能选你，交易可能延迟执行甚至一直不执行；出价太高，则浪费 ETH。那到底该付多少？

你支付的总费用分两部分：`base fee`（基础费用）和 `priority fee`（优先费）。

基础费用由协议设定，是交易被视为有效的最低门槛。优先费是你加在基础费用之上的小费，让交易对验证者更有吸引力，促使他们把它打包进下一个区块。

只付基础费用的交易在技术上有效，但不太可能被打包——它没给验证者任何选它而不选其他交易的激励。「合适」的优先费取决于发送交易时的网络使用情况：需求旺盛就得出高些，需求清淡时可以少付。

举个例子：Jordan 要给 Taylor 转 1 ETH。一笔 ETH 转账需要 21,000 单位 Gas，基础费用为 10 gwei，Jordan 加了 2 gwei 优先费。总费用为：

`消耗的 gas 单位 × (基础费用 + 优先费)`

其中基础费用由协议设定，优先费由用户设定、作为给验证者的小费。即 `21,000 × (10 + 2) = 252,000 gwei`（0.000252 ETH）。

转账完成后：Jordan 的账户扣除 1.000252 ETH，Taylor 收到 1.0000 ETH，验证者拿到 0.000042 ETH 优先费，0.00021 ETH 的基础费用被销毁。

### 基础费用 {#base-fee}

每个区块都有一个基础费用，相当于底价：每单位 Gas 的出价至少等于它，交易才有资格被包含进区块。基础费用不由当前区块决定，而是由它之前的区块算出，这让交易费对用户更可预测。区块创建时，**基础费用会被「销毁」**，退出流通。

计算公式比较前一个区块的大小（所有交易消耗的 Gas 总量）与目标大小（gas 上限的一半）：高于目标，基础费用上涨；低于目标则下降，每个区块最多涨跌 12.5%。这种指数式增长让区块大小无限期保持高位在经济上不可行。

| 区块号 | 包含的 Gas | 费用涨幅 | 当前基础费用 |
| ------ | ---------: | -------: | -----------: |
| 1 | 18M | 0% | 100 gwei |
| 2 | 36M | 0% | 100 gwei |
| 3 | 36M | 12.5% | 112.5 gwei |
| 4 | 36M | 12.5% | 126.6 gwei |
| 5 | 36M | 12.5% | 142.4 gwei |
| 6 | 36M | 12.5% | 160.2 gwei |
| 7 | 36M | 12.5% | 180.2 gwei |
| 8 | 36M | 12.5% | 202.7 gwei |

上表演示的是 gas 上限为 3600 万的情形。按这个例子，要在第 9 号区块发交易，钱包会明确告知用户：加入下一个区块的**最高基础费用**为 `当前基础费用 × 112.5%`，即 `202.7 gwei × 112.5% = 228.1 gwei`。

同样重要的是：由于满块时基础费用涨得飞快，长时间连续满块的情况不太可能出现。

| 区块号 | 包含的 Gas | 费用涨幅 | 当前基础费用 |
| ------ | ---------: | -------: | -----------: |
| 30 | 36M | 12.5% | 2705.6 gwei |
| ... | ... | 12.5% | ... |
| 50 | 36M | 12.5% | 28531.3 gwei |
| ... | ... | 12.5% | ... |
| 100 | 36M | 12.5% | 10302608.6 gwei |

### 优先费 {#priority-fee}

优先费激励验证者在区块 gas 上限内尽量多打包交易。没有优先费的话，理性的验证者完全可以少打包甚至一笔不打——质押奖励与区块里有多少笔交易无关，执行层和共识层都不会因此施加直接惩罚。优先费还让用户能在同一区块内出价压过其他人、获得优先权，等于发出「我这笔很急」的信号。

### 最大费用 {#maxfee}

用户可以指定愿意为执行交易支付的最大限额，这个可选参数叫 `maxFeePerGas`。要执行交易，最大费用必须超过基础费用与优先费之和；执行后，最大费用与实际费用（基础费用 + 优先费）的差额会退还给发送者。

### 区块大小 {#block-size}

每个区块的目标大小是当前 gas 上限的一半，实际大小随网络需求增减，直到触及区块上限（目标的 2 倍）。协议通过一个_试探（tâtonnement）_过程让平均区块大小稳定在目标附近：区块大于目标，就提高下一个区块的基础费用；小于目标，就降低。

基础费用的调整幅度与当前区块大小偏离目标的程度成正比，是线性计算：空块 -12.5%，恰好达标 0%，达到 gas 上限 +12.5%。gas 上限本身会随验证者的信号和网络升级而波动，可以[在这里查看 gas 上限随时间的变化](https://eth.blockscout.com/stats/averageGasLimit?interval=threeMonths)。

[更多关于区块的信息](区块.md)

### 在实践中计算 gas 费 {#calculating-fees-in-practice}

你可以明确指定愿意为交易付多少费用。不过，大多数钱包会自动设置推荐的交易费（基础费用 + 推荐优先费），减少用户的复杂度负担。

## 为什么存在 gas 费？ {#why-do-gas-fees-exist}

gas 费有助于保持以太坊网络的安全。对网络上执行的每次计算收费，恶意行为者就无法用垃圾信息淹没网络。为了避免代码中意外或恶意的无限循环及其他计算浪费，每笔交易都必须设定可执行的计算步骤上限。计算的基本单位就是 Gas。

虽然交易带有限额，没用完的 Gas 都会退还给用户（例如退还 `最大费用 - (基础费用 + 小费)` 的差额）。

![未使用 gas 退还机制示意图](https://ethereum.org/content/developers/docs/transactions/gas-tx.png)
_图表改编自[以太坊 EVM 图解](https://takenobu-hs.github.io/downloads/ethereum_evm_illustrated.pdf)_

## 什么是 gas 上限？ {#what-is-gas-limit}

gas 上限是你愿意在一笔交易中消耗的最大 Gas 量。涉及[智能合约](../以太坊技术栈/智能合约/智能合约.md)的复杂交易计算量更大，需要比简单转账更高的 gas 上限。标准 ETH 转账需要 21,000 单位 Gas。

举例：给简单 ETH 转账设 50,000 的 gas 上限，EVM 实际消耗 21,000，剩下 29,000 退还给你。但如果设得太少，比如 20,000，交易会在验证阶段失败——被包含进区块之前就被拒绝，不消耗任何 Gas。另一种情况是交易在执行期间耗尽 Gas（比如智能合约中途用光了额度）：EVM 会回滚所有状态变更，但已执行的工作照价收费，提供的 Gas 全部消耗。

## 为什么 gas 费会变得这么高？ {#why-can-gas-fees-get-so-high}

因为以太坊太受欢迎。需求过大时，用户只能提高优先费，在出价上压过其他人的交易，争取进入下一个区块。此外，复杂的智能合约应用为了支撑功能要执行大量操作，本身就消耗大量 Gas。

## 降低 Gas 成本的举措 {#initiatives-to-reduce-gas-costs}

以太坊的[可扩展性升级](https://ethereum.org/zh/roadmap/)最终应解决部分 gas 费问题，让平台每秒处理数千笔交易、扩展到全球规模。

二层（L2）扩容是大幅改善 Gas 成本、用户体验和可扩展性的主要举措。

[更多关于二层（L2）扩容的信息](../进阶/扩容/扩容.md#layer-2-scaling)

## 监控 gas 费 {#monitoring-gas-fees}

想盯紧 Gas 价格、以更低的成本发送 ETH，可以用这些工具：

- [Etherscan](https://etherscan.io/gastracker) _交易 Gas 价格估算器_
- [Blockscout](https://eth.blockscout.com/gas-tracker) _开源交易 Gas 价格估算器_
- [ETH Gas Tracker](https://www.ethgastracker.com/) _监控和跟踪以太坊及 L2 的 Gas 价格，帮你降低交易费、省钱_
- [Blocknative ETH Gas Estimator](https://chrome.google.com/webstore/detail/blocknative-eth-gas-estim/ablbagjepecncofimgjmdpnhnfjiecfm) _Gas 估算 Chrome 扩展，支持类型 0 传统交易和类型 2 EIP-1559 交易_
- [Cryptoneur Gas Fees Calculator](https://cryptoneur.xyz/en/gas-fees-calculator) _按你的当地货币计算主网、Arbitrum 和 Polygon 上不同交易类型的 gas 费_

## 相关工具 {#related-tools}

- [Blocknative 的 Gas 平台](https://www.blocknative.com/gas) _由 Blocknative 全球内存池数据平台提供支持的 Gas 估算 API_
- [Gas Network](https://gas.network) _链上 Gas 预言机，支持 35 条以上的链_

## 延伸阅读 {#further-reading}

- [以太坊 Gas 详解](https://defiprime.com/gas)
- [降低智能合约的 Gas 消耗](https://medium.com/coinmonks/8-ways-of-reducing-the-gas-consumption-of-your-smart-contracts-9a506b339c0a)
- [面向开发者的 Gas 优化策略](https://www.alchemy.com/overviews/solidity-gas-optimization)
- [EIP-1559 文档](https://eips.ethereum.org/EIPS/eip-1559)
- [Tim Beiko 的 EIP-1559 资源](https://hackmd.io/@timbeiko/1559-resources)
- [EIP-1559：将机制与模因分离](https://web.archive.org/web/20241126205908/https://research.2077.xyz/eip-1559-separating-mechanisms-from-memes)