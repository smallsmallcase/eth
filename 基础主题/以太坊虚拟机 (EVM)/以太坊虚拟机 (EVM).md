---
title: "以太坊虚拟机 (EVM)"
description: "介绍以太坊虚拟机（EVM）：它如何驱动状态转换，以及它与状态、交易和智能合约的关系。"
lang: zh
---

> **本文要点**
> - EVM 是在所有以太坊节点上一致、安全执行代码的确定性环境，智能合约由它执行
> - 以太坊本质上是分布式状态机：旧状态加一组有效交易，确定性地产生新状态
> - EVM 是堆栈机：栈深 1024 项、每项 256 位，配有内存、瞬态存储和持久存储
> - Gas 衡量每条操作码的计算工作量，保障资源分配效率和网络安全

以太坊虚拟机（EVM）是一个去中心化的虚拟执行环境，在所有[以太坊](https://ethereum.org/zh/)节点上一致且安全地执行代码。节点通过运行 EVM 来执行智能合约，并用「[Gas](../Gas.md)」衡量每条[操作](操作码.md)所需的计算工作量，从而实现高效的资源分配、保障网络安全。

## 前提条件 {#prerequisites}

> [!默克尔树，后面再详细研究]
> 需要了解[字节](https://wikipedia.org/wiki/Byte)、[内存](https://wikipedia.org/wiki/Computer_memory)、[堆栈](<https://wikipedia.org/wiki/Stack_(abstract_data_type)>)等计算机基础概念；熟悉[哈希函数](https://wikipedia.org/wiki/Cryptographic_hash_function)和[默克尔树](https://wikipedia.org/wiki/Merkle_tree)会读得更顺。

## 从账本到状态机 {#from-ledger-to-state-machine}

比特币这类区块链常被比作「分布式账本」：它用密码学工具实现去中心化货币，账本上的每条记录都要遵守一组规则，规定修改账本时什么能做、什么不能做。比如，一个比特币地址花掉的钱不能超过它之前收到的钱。这些规则是比特币和许多其他区块链上所有交易的基础。

以太坊也有自己的原生加密货币（以太币），也遵循几乎相同的直观规则，但它多了一个更强大的能力：[智能合约](../../以太坊技术栈/智能合约/智能合约.md)。要描述这个能力，「账本」的比喻就不够用了——以太坊更准确的形象是一台分布式[状态机](https://wikipedia.org/wiki/Finite-state_machine)。以太坊的状态是一个大型数据结构，不仅保存所有账户和余额，还保存一份_机器状态_：它按预定义的规则随区块不断变化，并能执行任意机器代码。而定义「状态如何从一个区块变到下一个区块」的具体规则，正是 EVM。

![EVM 组成结构示意图](https://ethereum.org/content/developers/docs/evm/evm.png)
_图表改编自 [Ethereum EVM illustrated](https://takenobu-hs.github.io/downloads/ethereum_evm_illustrated.pdf)_

## 以太坊状态转换函数 {#the-ethereum-state-transition-function}

EVM 的行为像一个数学函数：给定输入，就产生确定的输出。因此可以把以太坊更形式化地描述为一个**状态转换函数**：

```
Y(S, T)= S'
```

给定一个旧的有效状态 `(S)` 和一组新的有效交易 `(T)`，状态转换函数 `Y(S, T)` 就产生一个新的有效状态 `S'`。

### 状态 {#state}

以太坊的状态是一个巨大的数据结构，称为[修改版默克尔帕特里夏树](../../进阶/数据结构和编码/帕特里夏默克尔前缀树.md)（Merkle Patricia Trie）。它把所有[账户](../账户.md)用哈希链接起来，最终可归结为存储在区块链上的单个根哈希。

### 交易 {#transactions}

交易是账户发出的、经过密码学签名的指令，分两种：触发消息调用的交易，以及触发合约创建的交易。

合约创建会生成一个新的合约账户，其中存放编译好的[智能合约](../../以太坊技术栈/智能合约/智能合约剖析.md)字节码。之后每当有其他账户向这个合约发起消息调用，EVM 就执行它的字节码。

## EVM 指令 {#evm-instructions}

EVM 是一台[堆栈机](https://wikipedia.org/wiki/Stack_machine)，栈深 1024 项，每项是一个 256 位的字。选这个字长是为了方便配合 256 位密码学，比如 Keccak-256 哈希和 secp256k1 签名。

执行期间，EVM 维护一份瞬态_内存_（按字寻址的字节数组），内容不会在交易之间保留。

### 瞬态存储 {#transient-storage}

瞬态存储是作用于单笔交易的键值存储，通过 `TSTORE` 和 `TLOAD` 操作码访问。它在同一笔交易的所有内部调用之间持续存在，交易结束时清空。与内存不同，瞬态存储被建模为 EVM 状态的一部分，而不是执行帧的一部分，但它不会提交到全局状态。它的用途是让交易内部的多个调用共享临时状态，同时节省 Gas。

### 存储 {#storage}

每个合约都有一份持久_存储_：一个按字寻址的字数组，组织成默克尔帕特里夏存储树，与合约账户关联，是全局状态的一部分。它不同于瞬态存储——后者只在单笔交易期间可用，也不属于账户的持久存储树。

### 操作码 {#opcodes}

编译后的智能合约字节码以一系列 EVM [操作码](操作码.md)的形式执行。其中既有 `XOR`、`AND`、`ADD`、`SUB` 这类标准堆栈操作，也有 `ADDRESS`、`BALANCE`、`BLOCKHASH` 这类区块链特有的操作。访问瞬态存储的 `TSTORE` 和 `TLOAD` 也在操作码之列。

![EVM 操作中哪些环节需要消耗 Gas 的示意图](https://ethereum.org/content/developers/docs/gas/gas.png)
_图表改编自 [Ethereum EVM illustrated](https://takenobu-hs.github.io/downloads/ethereum_evm_illustrated.pdf)_

## EVM 实现 {#evm-implementations}

所有 EVM 实现都必须遵守以太坊黄皮书中的规范。在以太坊十余年的历史中，EVM 经历了多次修订，也有多种编程语言的实现。

每个[以太坊执行客户端](../节点和客户端/节点和客户端.md#execution-clients)都内置一个 EVM 实现。此外还有多个独立实现：

- [Py-EVM](https://github.com/ethereum/py-evm) - _Python_
- [evmone](https://github.com/ethereum/evmone) - _C++_
- [ethereumjs-vm](https://github.com/ethereumjs/ethereumjs-vm) - _JavaScript_
- [revm](https://github.com/bluealloy/revm) - _Rust_

## 延伸阅读 {#further-reading}

- [以太坊黄皮书](https://ethereum.github.io/yellowpaper/paper.pdf)
- [Jellopaper（即 KEVM）：用 K 语言描述的 EVM 语义](https://jellopaper.org/)
- [米皮书（The Beigepaper）](https://github.com/chronaeon/beigepaper)
- [EVM 操作码参考](https://www.ethervm.io/)
- [EVM 操作码交互式参考](https://www.evm.codes/)
- [Solidity 文档中的 EVM 简介](https://docs.soliditylang.org/en/latest/introduction-to-smart-contracts.html#index-6)
- [精通以太坊 - 以太坊虚拟机](https://github.com/ethereumbook/ethereumbook/blob/openedition/13evm.asciidoc)

## 相关主题 {#related-topics}

- [Gas](../Gas.md)

## 教程：EVM 与以太坊操作码 {#tutorials}

- [理解黄皮书的 EVM 规范](https://ethereum.org/zh/developers/tutorials/yellow-paper-evm/) _– 带你逐步读懂以太坊黄皮书中的正式 EVM 规范。_
- [逆向工程合约](https://ethereum.org/zh/developers/tutorials/reverse-engineering-a-contract/) _– 如何用 EVM 操作码对已编译的智能合约做逆向工程。_
