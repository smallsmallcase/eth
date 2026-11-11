---
title: "权益证明的奖励与罚没"
description: "以太坊 PoS 的协议内激励机制：奖励如何计算、错过投票的惩罚、罚没与怠工泄漏。"
lang: zh
---

> **本文要点**
> - 验证者靠证明投票、提议区块、参与同步委员会赚取 ETH 奖励，所有奖惩每个时段结算一次
> - 奖励以 base_reward 为基准：与验证者有效余额成正比，与总活跃质押的平方根成反比
> - 错过来源/目标投票会扣掉等值于应得奖励的金额；错过链头投票或未提议区块则不罚
> - 三类不诚实行为触发罚没：立即销毁一笔、36 天退出期内持续流失、第 18 天按「相关性惩罚」加罚
> - 链超过四个时段未最终确定时，怠工泄漏启动，削减不活跃验证者的质押直到活跃多数超过 2/3

[以太坊](https://ethereum.org/zh/)用其原生加密货币 ETH 保障网络安全。想参与验证区块、识别链头的节点运营商，需要把 ETH 存入以太坊上的[存款合约](https://ethereum.org/zh/staking/deposit-contract/)，然后运行验证者软件赚取 ETH 报酬。该软件负责检查点对点网络收到的新区块是否有效，并应用分叉选择算法识别链头。

验证者有两个主要角色：1）检查新区块，有效就对它「证明」；2）从整个验证者池中被随机选中时，提议新区块。被要求时任何一项没完成，就会错失 ETH 报酬。验证者有时还负责签名聚合和参与同步委员会。

另一些行为很难是意外造成的，明显带有恶意意图，例如为同一个时隙（slot）提议多个区块，或为同一个时隙证明多个区块。这些是「可罚没」行为：验证者会被销毁一定数量的 ETH（最多 1 ETH），并被移出网络（整个过程需要 36 天）。被罚没验证者的 ETH 在退出期间慢慢流失，第 18 天还会受到「相关性惩罚」——同一时间前后被罚没的验证者越多，这笔惩罚越重。共识机制的激励结构就是这样奖励诚实行为、惩罚作恶者的。

所有奖励和罚没每个时段（epoch）应用一次。

## 奖励与罚没 {#rewards}

### 奖励 {#rewards-2}

验证者投出与大多数验证者一致的票、提议区块、参与同步委员会时，会获得奖励。每个时段的奖励价值以 `base_reward`（基础奖励）为基准计算，它是其他奖励的计算单位。`base_reward` 代表验证者在最佳条件下每个时段获得的平均奖励，由验证者的有效余额和活跃验证者总数算出：

```
base_reward = effective_balance * (base_reward_factor / (base_rewards_per_epoch * sqrt(sum(active_balance))))
```

其中 `base_reward_factor` 为 64，`base_rewards_per_epoch` 为 4，`sum(active balance)` 是所有活跃验证者质押的 ETH 总额。

这意味着基础奖励与验证者的有效余额成正比，与网络上的验证者数量成反比：验证者越多，整体发行量越大（按 `sqrt(N)` 比例增长），但每个验证者的 `base_reward` 越小（按 `1/sqrt(N)` 比例缩小）。这些因素会影响质押节点的 APR。设计原理见 [Vitalik 的笔记](https://notes.ethereum.org/@vbuterin/serenity_design_rationale?type=view#Base-rewards)。

总奖励是五个组成部分的加权和，每个部分的权重决定它对总奖励的贡献：

```text
1. 来源投票：验证者及时为正确的来源检查点进行了投票
2. 目标投票：验证者及时为正确的目标检查点进行了投票
3. 链头投票：验证者及时为正确的链头区块进行了投票
4. 同步委员会奖励：验证者参与了同步委员会
5. 提议者奖励：验证者在正确的时隙提议了区块
```

各组成部分的权重如下：

```
TIMELY_SOURCE_WEIGHT	uint64(14)
TIMELY_TARGET_WEIGHT	uint64(26)
TIMELY_HEAD_WEIGHT	uint64(14)
SYNC_REWARD_WEIGHT	uint64(2)
PROPOSER_WEIGHT	uint64(8)
```

这些权重总和为 64，奖励的计算方法是适用权重之和除以 64。一个及时投了来源、目标、链头三票，又提议了区块、还参与了同步委员会的验证者，可以拿到 `64/64 * base_reward == base_reward`。不过验证者通常不是区块提议者，所以他们的最大奖励是 `64-8 / 64 * base_reward == 7/8 * base_reward`。既不是区块提议者也不在同步委员会中的验证者，可以拿到 `64-8-2 / 64 * base_reward == 6.75/8 * base_reward`。

为了激励快速证明，还有一项额外奖励：`inclusion_delay_reward`（包含延迟奖励），价值等于 `base_reward` 乘以 `1/delay`，其中 `delay` 是区块提议与证明之间相隔的时隙数。例如，证明在区块提议后一个时隙内提交，证明者获得 `base_reward * 1/1 == base_reward`；下一个时隙才到，就只有 `base_reward * 1/2`，依此类推。

区块提议者每在区块中包含**一个有效证明**，就获得 `8 / 64 * base_reward`，所以实际奖励与参与证明的验证者数量成正比。提议者还可以在自己提议的区块中纳入其他验证者不当行为的证据来增加奖励——这是鼓励验证者互相监督、保持诚实的「甜头」。包含罚没证据的区块提议者将获得 `slashed_validators_effective_balance / 512` 的奖励。

### 惩罚 {#penalties}

上面考虑的都是表现完美的验证者。那些没有及时投链头、来源、目标票，或者投票慢吞吞的验证者会怎样？

错过目标和来源投票的惩罚，等于证明者本来提交这些投票能拿到的奖励：奖励不但不会加进余额，还要从余额中扣除同等金额。错过链头投票没有惩罚（链头投票只奖不罚）。与 `inclusion_delay` 相关也没有惩罚——奖励只是不加进余额而已。未能提议区块同样没有惩罚。

奖励和罚没的更多细节见[共识规范](https://github.com/ethereum/consensus-specs/blob/master/specs/altair/beacon-chain.md)。Bellatrix 升级调整过奖励和罚没，Danny Ryan 和 Vitalik 在这期 [Peep an EIP 视频](https://www.youtube.com/watch?v=iaAEGs1DMgQ)中讨论了相关改动。

## 罚没 {#slashing}

罚没（slashing）是更严厉的措施：验证者被强制移出网络，并损失质押的 ETH。触发罚没的行为有三种，本质上都是不诚实地提议或证明区块：

- 为同一个时隙提议并签名两个不同的区块
- 证明一个「包围」另一个区块的区块（实际上是在篡改历史）
- 为同一个区块的两个候选者证明，即「双重投票」

一旦检测到这些行为，验证者就会被罚没。对一个 32 ETH 的验证者，会立即销毁 0.0078125 ETH（与活跃余额呈线性比例），然后开始为期 36 天的移除期。移除期内，验证者的质押逐渐流失；到中点（第 18 天）再施加一笔额外惩罚，幅度与罚没事件发生前 36 天内所有被罚没验证者质押的 ETH 总额成正比。也就是说，被罚没的验证者越多，罚没幅度越大。最大罚没是所有被罚没验证者的全部有效余额——大量验证者同时被罚没时，他们可能损失全部质押。反过来，单一、孤立的罚没事件只会销毁验证者质押的一小部分。这种与被罚没验证者数量成正比的中间点惩罚，称为「相关性惩罚」。

## 怠工泄漏 {#inactivity-leak}

如果共识层超过四个时段没有实现最终确定性，就会激活一个名为「怠工泄漏（inactivity leak）」的紧急协议，目的是创造链恢复最终确定性所需的条件。如前所述，最终确定性需要占总质押 ETH 2/3 的绝对多数同意来源和目标检查点。如果代表超过总验证者 1/3 的验证者离线或未能提交正确的证明，2/3 绝对多数就无法最终确定检查点。怠工泄漏会让不活跃验证者的质押逐渐流失，直到他们控制的质押少于总质押的 1/3，让剩余的活跃验证者能够最终确定这条链。无论不活跃验证者池有多大，剩余活跃验证者最终都会控制超过 2/3 的质押。质押损失是促使不活跃验证者尽快重新上线的强大动力。Medalla 测试网就遇到过怠工泄漏：当时能对当前链头达成共识的活跃验证者不足 66%，怠工泄漏激活后，最终确定性得以恢复。

共识机制的奖励、惩罚和罚没设计鼓励每个验证者正确行事。这些设计选择还产生了一个系统层面的效果：强烈激励验证者在多个客户端之间均匀分布，并有力抑制单一客户端一家独大。

## 延伸阅读 {#further-reading}

- [升级以太坊：激励层](https://eth2book.info/altair/part2/incentives)
- [以太坊混合 Casper 协议中的激励机制](https://arxiv.org/pdf/1903.04205.pdf)
- [Vitalik 的带注释规范](https://github.com/ethereum/annotated-spec/blob/master/phase0/beacon-chain.md#rewards-and-penalties-1)
- [Eth2 罚没预防提示](https://medium.com/prysmatic-labs/eth2-slashing-prevention-tips-f6faa5025f50)
- [EIP-7251 下的罚没惩罚分析](https://ethresear.ch/t/slashing-penalty-analysis-eip-7251/16509)

_来源_

- _[https://benjaminion.xyz/eth2-annotated-spec/phase0/beacon-chain/](https://benjaminion.xyz/eth2-annotated-spec/phase0/beacon-chain/)_
