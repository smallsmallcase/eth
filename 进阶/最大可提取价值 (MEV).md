---
title: "最大可提取价值 (MEV)"
description: "最大可提取价值（MEV）简介：提取方式、典型示例、影响，以及 PBS 和 Builder API 等缓解方案。"
lang: zh
---

> **本文要点**
> - MEV 指在区块奖励和 Gas 费之外，通过安排交易的包含、排除和顺序，从区块生产中能提取的最大价值
> - 搜索者是 MEV 提取的主力，常见机会有 DEX 套利、清算、三明治交易和 NFT 抢购
> - MEV 既维持了 DeFi 的经济效率，也带来抢跑、拥堵和共识不稳定等负面影响
> - MEV 可能加剧验证者中心化；提议者-构建者分离（PBS）和 Builder API 是两大缓解方案

最大可提取价值（MEV）指在标准区块奖励和 Gas 费之外，通过决定区块中交易的包含、排除和排序，从区块生产中能提取的最大价值。

## 最大可提取价值 {#maximal-extractable-value}

这个概念最早出现在[工作量证明（Proof of Work, PoW）](../基础主题/共识机制/工作量证明%20(PoW)/工作量证明%20(PoW).md)时代，当时叫「矿工可提取价值」——因为矿工控制着交易的包含、排除和排序。[合并](https://ethereum.org/zh/roadmap/merge)之后，[以太坊](https://ethereum.org/zh/)转向权益证明（Proof of Stake, PoS），这些职责由验证者承担，挖矿不再是协议的一部分。但价值提取的手法依然存在，于是改称「最大可提取价值」。

## 前提条件 {#prerequisites}

先熟悉[交易](../基础主题/交易.md)、[区块](../基础主题/区块.md)、[权益证明（PoS）](../基础主题/共识机制/权益证明%20(PoS)/权益证明%20(PoS).md)和 [Gas](../基础主题/Gas.md)；了解[去中心化应用（dapp）](https://ethereum.org/zh/apps/)和[去中心化金融（DeFi）](https://ethereum.org/zh/defi/)会更有帮助。

## MEV 提取 {#mev-extraction}

理论上，MEV 应全部归验证者所有——只有他们能保证有利可图的交易被执行。但实践中，很大一部分 MEV 由独立的网络参与者「搜索者（searcher）」提取。搜索者在区块链数据上运行复杂算法，寻找有利可图的 MEV 机会，再用机器人自动把这些交易提交到网络。

验证者仍能分到一部分：搜索者愿意支付高昂的 Gas 费（归验证者所有），换取自己的交易更大概率被打包进区块。假设搜索者在经济上理性，他们愿意支付的 Gas 费最高可达 MEV 收益的 100%——再高就要亏钱了。

因此，在竞争激烈的机会上（例如 [DEX 套利](#mev-examples-dex-arbitrage)），搜索者可能要把总收入的 90% 甚至更多作为 Gas 费付给验证者：想执行同一笔套利的人太多，而保证执行的唯一办法就是提交 Gas 价格最高的交易。

### Gas 优化（Gas golfing） {#mev-extraction-gas-golfing}

这种动态让「Gas 优化（gas golfing）」——把交易编程到使用尽可能少的 Gas——成为竞争优势：总 Gas 费不变的前提下（Gas 费 = Gas 价格 × 使用的 Gas），用的 Gas 越少，就能把 Gas 价格出得越高。

常见的 Gas 优化技巧包括：使用以一长串零开头的地址（例如 [0x0000000000C521824EaFf97Eac7B73B084ef9306](https://eth.blockscout.com/address/0x0000000000C521824EaFf97Eac7B73B084ef9306)），因为零字节占用的存储和 Gas 更少；在合约里保留少量 [ERC-20](标准/代币标准/ERC-20：同质化代币.md) 代币余额，因为初始化存储槽（余额为 0 的情况）比更新已有存储槽更费 Gas。寻找更多省 Gas 的技巧，是搜索者圈子里活跃的研究方向。

### 广义抢跑者 {#mev-extraction-generalized-frontrunners}

有些搜索者不写复杂的检测算法，而是运行「广义抢跑者（generalized frontrunner）」：一种监视内存池（mempool）、寻找有利可图交易的机器人。它复制潜在盈利交易的代码，把其中的地址换成自己的，先在本地模拟执行，确认修改后的交易真能给自己带来利润。确认后，就提交这笔换了地址、Gas 价格更高的交易，「抢跑」原始交易，把本该属于原搜索者的 MEV 据为己有。

### Flashbots {#mev-extraction-flashbots}

Flashbots 是一个独立项目，它为执行客户端扩展了一项服务：搜索者可以直接向验证者提交 MEV 交易，不必经过公共内存池，从而避免被广义抢跑者抢跑。

## MEV 示例 {#mev-examples}

MEV 在链上有好几种表现形式。

### DEX 套利 {#mev-examples-dex-arbitrage}

[去中心化交易所（DEX）](https://ethereum.org/zh/glossary/#dex)套利是最简单、最著名的 MEV 机会，因此竞争也最激烈。

原理：如果两个 DEX 对同一种代币报价不同，就可以在单笔原子交易中，在便宜的 DEX 买入、在贵的 DEX 卖出。由于区块链的机制，这是真正的无风险套利。

[这里有一笔真实的盈利套利交易](https://eth.blockscout.com/tx/0x5e1657ef0e9be9bc72efefe59a2528d0d730d478cfc9e6cdd09af9f997bb3ef4)：搜索者利用 Uniswap 和 Sushiswap 上 ETH/DAI 交易对的价差，把 1,000 ETH 变成了 1,045 ETH。

### 清算 {#mev-examples-liquidations}

借贷协议的清算是另一个著名的 MEV 机会。

Maker、Aave 这类借贷协议要求用户先存入抵押品（例如 ETH），这些抵押品随后被借给其他用户。借款人可以按需借出资产和代币（比如想参与 MakerDAO 治理提案投票，可以借 MKR），上限是抵押品价值的一定比例。例如上限为 30% 时，存入 100 DAI 的用户最多能借出价值 30 DAI 的其他资产。具体比例由协议决定。

抵押品价值随市场波动，借款能力也随之变化。如果借入资产的价值涨到超过抵押品价值的某个比例（比如 30%，同样由协议决定），协议通常允许任何人清算这笔抵押品、立即偿还贷款人——类似传统金融中[追加保证金](https://www.investopedia.com/terms/m/margincall.asp)的运作方式。被清算的借款人通常要支付高额清算费，其中一部分归清算人所有，这就是 MEV 机会的来源。

搜索者竞相解析区块链数据，找出哪些借款人可以被清算，抢着第一个提交清算交易、收取清算费。

### 三明治交易 {#mev-examples-sandwich-trading}

三明治交易（sandwich trading）是另一种常见的 MEV 手法。

搜索者监视内存池里的大额 DEX 交易。假设有人想在 Uniswap 上用 DAI 买入 10,000 UNI，这种规模的交易会显著推高 UNI/DAI 交易对中 UNI 相对 DAI 的价格。

搜索者算出这笔大单的近似价格影响后，在大单执行_之前_抢先下最优买单，廉价买入 UNI；再在大单执行_之后_立刻卖出，吃掉大单推高的价格。一买一卖把大单「夹」在中间，三明治因此得名。

不过，三明治交易风险更高：它不像 DEX 套利那样是原子的，还可能落入 [Salmonella](https://github.com/Defi-Cartel/salmonella) 这类专门诱捕三明治机器人的陷阱合约。

### NFT MEV {#mev-examples-nfts}

NFT 领域的 MEV 是新兴现象，不一定有利可图。但 NFT 交易和其他以太坊交易发生在同一条链上，搜索者可以把传统 MEV 的类似手法搬到 NFT 市场。

例如，热门 NFT 发行时，想要某个或某组 NFT 的搜索者可以编程让自己成为第一个买家，或在单笔交易中买下整套 NFT。又或者，某个 NFT [被错误地低价挂出](https://www.theblockcrypto.com/post/113546/mistake-sees-69000-cryptopunk-sold-for-less-than-a-cent)，搜索者可以抢在其他买家之前低价扫走。

一个突出的例子：一名搜索者花费 700 万美元，以底价[买下了](https://eth.blockscout.com/address/0x650dCdEB6ecF05aE3CAF30A70966E2F395d5E9E5?tab=txs)每一个 Cryptopunk。一位区块链研究者在[推特上解释了](https://twitter.com/IvanBogatyy/status/1422232184493121538)买家如何与 MEV 提供商合作，对购买行动保密。

### 长尾效应 {#mev-examples-long-tail}

DEX 套利、清算和三明治交易都太出名了，新搜索者很难从中获利。但还存在大量鲜为人知的长尾 MEV 机会（NFT MEV 勉强算其中之一）。刚起步的搜索者在长尾里寻找机会，可能更容易成功。Flashbots 的 [MEV 任务板](https://github.com/flashbots/mev-job-board)列出了一些新兴机会。

## MEV 的影响 {#effects-of-mev}

MEV 并非全是坏事，它对以太坊既有积极影响，也有消极影响。

### 积极影响 {#effects-of-mev-the-good}

许多 DeFi 项目依赖经济理性的参与者来维持协议的实用性和稳定性。DEX 套利让用户拿到最合理的价格；借贷协议依赖快速清算，在借款人抵押不足时保证贷款人收回资金。

如果没有理性的搜索者不断寻找并修复经济上的低效、响应协议的经济激励，DeFi 协议和 dapp 整体可能不会像今天这样稳健。

### 消极影响 {#effects-of-mev-the-bad}

应用层面，三明治交易等 MEV 形式明显损害用户体验：被夹的用户承受更高的滑点和更差的成交。

网络层面，广义抢跑者及其引发的 Gas 价格拍卖（两个或多个抢跑者不断抬高自己交易的 Gas 价格，竞争进入下一个区块）会造成网络拥堵，让其他只想发普通交易的人也不得不面对高昂的 Gas 价格。

MEV 的危害不止于区块_内部_，还会波及区块_之间_。如果某个区块里可提取的 MEV 明显超过标准区块奖励，验证者就有动机重组区块、把 MEV 抢到自己手里，引发区块重组（reorg）和共识不稳定。

这种重组的可能性[早已在比特币上被探讨过](https://dl.acm.org/doi/10.1145/2976749.2978408)：随着区块奖励减半、交易费占比越来越大，矿工放弃下一个区块的奖励、回头重挖手续费更高的旧区块，在经济上是理性的。随着 MEV 增长，以太坊也可能出现类似情况，威胁区块链的完整性。

## MEV 的现状 {#state-of-mev}

MEV 提取在 2021 年初激增，导致当年头几个月 Gas 价格极高。Flashbots 的 MEV 中继出现后，广义抢跑者的有效性下降，Gas 价格拍卖被移到链下，普通用户的 Gas 价格随之回落。

许多搜索者仍从 MEV 中获利丰厚，但随着机会越来越广为人知、竞争同一机会的搜索者越来越多，验证者将捕获越来越大比例的总收入——同样的 Gas 拍卖也在 Flashbots 内部私下进行，产生的 Gas 收入归验证者。MEV 也不是以太坊独有的：随着以太坊上的竞争加剧，搜索者正转向币安智能链等替代区块链，那里有类似的机会，竞争却更少。

另一方面，从 PoW 到 PoS 的过渡，以及用汇总（rollup）扩容以太坊的持续努力，都在以尚不完全清楚的方式改变 MEV 格局。相比 PoW 的概率模型，提前知道确定的区块提议者会如何改变 MEV 提取的动态？实施[单一秘密领导者选举（SSLE）](https://ethresear.ch/t/secret-non-single-leader-election/11789)和[分布式验证者技术（DVT）](https://ethereum.org/zh/staking/dvt/)后又会如何颠覆？目前都没有答案。同样，当大多数用户活动转移到以太坊的二层（L2）汇总和分片上，那里存在哪些 MEV 机会，还有待观察。

## 以太坊权益证明（PoS）中的 MEV {#mev-in-ethereum-proof-of-stake}

如前所述，MEV 对整体用户体验和共识层安全有负面影响。而以太坊向 PoS 共识的过渡（即「合并」）还可能引入新的 MEV 相关风险。

### 验证者中心化 {#validator-centralization}

合并后的以太坊中，验证者（缴纳了 32 ETH 安全押金）就信标链（Beacon Chain）新增区块的有效性达成共识。32 ETH 对许多人来说难以承受，[加入质押池](https://ethereum.org/zh/staking/pools/)是更可行的选择。不过，[独立质押者](https://ethereum.org/zh/staking/solo/)的健康分布仍是理想状态，能缓解验证者中心化、提升以太坊的安全性。

MEV 提取被认为会加速验证者中心化。部分原因是自[合并](https://ethereum.org/zh/roadmap/merge/)后，验证者[提议区块的收入](https://ethereum.org/zh/roadmap/merge/issuance/#how-the-merge-impacts-ETH-supply)低于当年的矿工，MEV 因此[极大影响了验证者的收益](https://github.com/flashbots/eth2-research/blob/main/notebooks/mev-in-eth2/eth2-mev-calc.ipynb)。

大型质押池有更多资源投入捕获 MEV 所需的优化；提取的 MEV 越多，能用来提升提取能力（并增加总收入）的资源就越多，本质上形成[规模经济](https://www.investopedia.com/terms/e/economiesofscale.asp#)。独立质押者资源有限，可能根本无法从 MEV 中获利，于是更有压力加入强大的质押池以提高收益——以太坊的去中心化程度随之下降。

### 许可型内存池 {#permissioned-mempools}

为躲避三明治交易和抢跑攻击，交易者可能开始与验证者做链下交易换取交易隐私：不把潜在的 MEV 交易发进公共内存池，而是直接发给验证者，由验证者打包进区块并分享利润。

「暗池（dark pool）」是这种安排的放大版：一个许可制、仅限访问的内存池，向愿意付费的用户开放。这种趋势会削弱以太坊的无许可性和去信任化，可能把区块链变成有利于出价最高者的「付费参与」机制。

许可型内存池还会加速上一节描述的中心化风险：运行多个验证者的大池，靠向交易者和用户提供交易隐私赚取更多 MEV 收入。

解决合并后以太坊的这些 MEV 问题，是一个核心研究领域。迄今提出的两个主要方案是[**提议者-构建者分离（PBS）**](https://ethereum.org/zh/roadmap/pbs/)和 [**Builder API**](https://github.com/ethereum/builder-specs)。

### 提议者-构建者分离（PBS） {#proposer-builder-separation}

无论 PoW 还是 PoS，构建区块的节点都会向参与共识的其他节点提议把区块加入链中：PoW 中另一个矿工在其之上继续构建，PoS 中收到大多数验证者的证明（attestation），新区块就成为规范链的一部分。

区块生产者和区块提议者两个角色合于一身，正是前面大多数 MEV 问题的根源。例如，共识节点有动机发动[时间强盗攻击](https://www.mev.wiki/attack-examples/time-bandit-attack)，触发链重组来最大化 MEV 收益。

[提议者-构建者分离（PBS）](https://ethresear.ch/t/proposer-block-builder-separation-friendly-fee-market-designs/9725)旨在减轻 MEV 的影响，尤其是共识层面的影响。核心是把区块生产者和区块提议者的职责分开：验证者仍负责提议区块并投票，但交易排序和区块构建交给一类新的专门实体——**区块构建者（block builder）**。

PBS 下，区块构建者创建交易包，出价竞标把它放进信标链区块（作为「执行负载」）。被选中提议下一个区块的验证者比较各家出价，选费用最高的交易包。PBS 本质上创建了一个拍卖市场：构建者竞价，验证者出售区块空间。

当前的 PBS 设计采用[承诺-揭示方案](https://gitcoin.co/blog/commit-reveal-scheme-on-ethereum/)：构建者先只发布对区块内容（区块头）的加密承诺和出价；提议者接受中标后，创建包含区块头的签名区块提案；构建者看到签名提案后，才发布完整区块主体。区块在最终确定之前，还必须收到足够多验证者的[证明](https://ethereum.org/zh/glossary/#attestation)。

#### 提议者-构建者分离如何减轻 MEV 的影响？ {#how-does-pbs-curb-mev-impact}

协议内 PBS 把 MEV 提取从验证者的职权中剥离，从而减少 MEV 对共识的影响——未来捕获 MEV 机会的，是运行专用硬件的区块构建者。

验证者并未完全失去 MEV 相关收入：构建者必须出高价才能让验证者接受自己的区块。但验证者不再直接专注于优化 MEV 收入，时间强盗攻击的威胁随之降低。

PBS 也降低了 MEV 的中心化风险。承诺-揭示方案让构建者不必信任验证者不会窃取自己的 MEV 机会或泄露给其他构建者，降低了独立质押者从 MEV 中受益的门槛——否则构建者会倾向于只跟有链下声誉的大池做链下交易。

同样，验证者也不必信任构建者不会隐瞒区块主体或发布无效区块，因为付款是无条件的：即使提议的区块不可用或被其他验证者判定无效，验证者的费用照常结算。后一种情况下区块被直接丢弃，区块构建者损失全部交易费和 MEV 收入。

### Builder API {#builder-api}

PBS 虽有望减少 MEV 提取的影响，落地却需要修改共识协议——具体说要更新信标链的[分叉选择](../基础主题/共识机制/权益证明%20(PoS)/权益证明%20(PoS).md#fork-choice)规则。[Builder API](https://github.com/ethereum/builder-specs)是一个临时方案：以更高的信任假设为代价，先行提供 PBS 的有效实现。

Builder API 是 [Engine API](https://github.com/ethereum/execution-apis/blob/main/src/engine/common.md) 的修改版——Engine API 本来是共识层客户端向执行层客户端请求执行负载的接口。按[诚实验证者规范](https://github.com/ethereum/consensus-specs/blob/master/specs/bellatrix/validator.md)，被选中执行区块提议职责的验证者向所连的执行客户端请求交易包，放进自己提议的信标链区块。Builder API 同样充当验证者与执行层客户端之间的中间件，区别在于：它允许信标链验证者从外部实体获取区块，而不是用执行客户端在本地构建。

Builder API 的工作流程概述：

1. Builder API 把验证者连接到一个区块构建者网络，这些构建者运行着执行层客户端。与 PBS 一样，构建者是专门参与者，投入资源密集的区块构建业务，用各种策略最大化 MEV + 优先小费的收入。

2. 验证者（运行共识层客户端）向构建者网络请求执行负载和出价。出价包含执行负载头——对负载内容的加密承诺——以及支付给验证者的费用。

3. 验证者比较收到的出价，选费用最高的执行负载，然后创建一个「盲化（blinded）」信标区块提案：只含自己的签名和执行负载头，发给构建者。

4. 运行 Builder API 的构建者看到盲化提案后，应回复完整的执行负载。验证者据此创建「签名」信标区块，向全网广播。

5. 使用 Builder API 的验证者仍应在本地构建区块，以防构建者没有及时响应、错过区块提议奖励。但验证者不能再用已揭示的交易或另一组交易创建第二个区块——那相当于**双重提议（equivocation）**，即在同一个时隙（slot）内签署两个区块，属于会被罚没（slashing）的违规行为。

Builder API 的一个示例实现是 [MEV-Boost](https://github.com/flashbots/mev-boost)，它改进了 [Flashbots 拍卖机制](https://docs.flashbots.net/flashbots-auction/overview)，目标是遏制 MEV 对以太坊的负外部性。Flashbots 拍卖让 PoS 验证者把构建盈利区块的工作外包给称为**搜索者**的专门参与者。

![MEV 流程详解示意图](https://ethereum.org/content/developers/docs/mev/mev.png)

搜索者寻找利润丰厚的 MEV 机会，把交易包连同[密封出价](https://en.wikipedia.org/wiki/First-price_sealed-bid_auction)一起发给区块提议者。运行 mev-geth（Go Ethereum（Geth）客户端的分叉版本）的验证者只需选出利润最高的交易包，放进新区块。为保护区块提议者（验证者）免受垃圾信息和无效交易侵扰，交易包在到达提议者之前会先经过**中继者（relayer）**验证。

MEV-Boost 保留了 Flashbots 拍卖的基本原理，并增加了为以太坊转向 PoS 而设计的新功能。搜索者仍负责寻找盈利交易，但新增了一类专门参与者——**构建者**，负责把交易和交易包聚合成区块。构建者接受搜索者的密封出价，运行优化算法找出最有利可图的排序。

中继者仍负责在交易包传给提议者之前验证它们。MEV-Boost 还引入了**托管（custody）**：存储构建者发来的区块主体和验证者发来的区块头，提供[数据可用性](数据可用性/数据可用性.md)。连接中继的验证者请求可用的执行负载，用 MEV-Boost 的排序算法选出「出价 + MEV 小费」最高的负载头。

#### Builder API 如何减轻 MEV 的影响？ {#how-does-builder-api-curb-mev-impact}

Builder API 的核心优势在于让 MEV 机会的获取民主化。承诺-揭示方案消除了信任假设，降低了验证者从 MEV 中受益的门槛，从而减轻独立质押者为提高 MEV 利润而并入大型质押池的压力。

Builder API 的广泛实施会加剧区块构建者之间的竞争，进而提高抗审查性：验证者同时比较多个构建者的出价，想审查某些用户交易的构建者，必须出价高于所有不审查的构建者才能中标。这大大抬高了审查用户的成本，让这种做法难以为继。

一些项目（如 MEV-Boost）把 Builder API 作为整体架构的一部分，为特定参与者（例如想躲避抢跑/三明治攻击的交易者）提供交易隐私——在用户和区块构建者之间建立私人通信渠道。与前面描述的许可型内存池不同，这种方式有两个好处：

1. 市场上存在多个构建者，审查变得不切实际，用户因此受益。相比之下，中心化、基于信任的暗池把权力集中到少数区块构建者手中，增加了审查的可能性。

2. Builder API 软件开源，任何人都能提供区块构建者服务。用户不必被迫使用任何特定构建者，以太坊的中立性和无许可性得以保持；寻求 MEV 的交易者也不会因为使用私人交易渠道而无意中助长中心化。

## 相关资源 {#related-resources}

- [Flashbots 文档](https://docs.flashbots.net/)
- [Flashbots GitHub](https://github.com/flashbots/pm)
- [mevboost.org](https://www.mevboost.org/) – _提供 MEV-Boost 中继和区块构建者实时统计数据的跟踪器_

## 延伸阅读 {#further-reading}

- [什么是矿工可提取价值（MEV）？](https://blog.chain.link/what-is-miner-extractable-value-mev/)
- [MEV 与我](https://www.paradigm.xyz/2021/02/mev-and-me)
- [以太坊是一片黑暗森林](https://www.paradigm.xyz/2020/08/ethereum-is-a-dark-forest/)
- [逃离黑暗森林](https://samczsun.com/escaping-the-dark-forest/)
- [Flashbots：抢跑 MEV 危机](https://medium.com/flashbots/frontrunning-the-mev-crisis-40629a613752)
- [@bertcmiller 的 MEV 帖子](https://twitter.com/bertcmiller/status/1402665992422047747)
- [MEV-Boost：为合并准备的 Flashbots 架构](https://ethresear.ch/t/mev-boost-merge-ready-flashbots-architecture/11177)
- [什么是 MEV-Boost](https://www.alchemy.com/overviews/mev-boost)
- [为什么要运行 mev-boost？](https://writings.flashbots.net/writings/why-run-mevboost/)
- [以太坊漫游指南](https://members.delphidigital.io/reports/the-hitchhikers-guide-to-ethereum)
