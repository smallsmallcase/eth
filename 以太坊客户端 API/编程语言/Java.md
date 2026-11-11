---
title: "以太坊 Java 开发者指南"
description: "了解如何使用基于 Java 的项目和工具在以太坊上进行开发"
lang: zh
incomplete: true
---

> **本文要点**
> - Java 生态两大主力：Web3j（与以太坊交互的库）和 Hyperledger Besu（Java 编写的客户端）
> - ethers-kt 为 Kotlin/JVM/Android 提供异步、高性能的 EVM 链交互能力
> - 教程覆盖账户管理、合约包装器生成、事件监听、集成测试中运行 Besu 节点
> - 配套工具还有 Eventeum（事件监听）和 Mahuta（IPFS 存储）

你可以用以太坊构建去中心化应用（dapp），发挥加密货币和区块链技术的优势。这类应用无须信任（trustless）：一旦部署到以太坊上，就会始终按代码运行。它们能直接控制数字资产，催生新型金融应用；它们也是去中心化的，没有单一实体或个人能控制它们，几乎无法被审查。

## 智能合约与 Solidity 语言入门 {#getting-started-with-smart-contracts-and-solidity}

**迈出将 Java 与以太坊集成的第一步。**

还需要补基础？先看 [ethereum.org/learn](https://ethereum.org/zh/learn/) 或 [ethereum.org/developers](https://ethereum.org/zh/developers/)。

- [区块链解释](https://kauri.io/article/d55684513211466da7f8cc03987607d5/blockchain-explained)
- [理解智能合约](https://kauri.io/article/e4f66c6079e74a4a9b532148d3158188/ethereum-101-part-5-the-smart-contract)
- [编写你的第一个智能合约](https://kauri.io/article/124b7db1d0cf4f47b414f8b13c9d66e2/remix-ide-your-first-smart-contract)
- [学习如何编译和部署 Solidity](https://kauri.io/article/973c5f54c4434bb1b0160cff8c695369/understanding-smart-contract-compilation-and-deployment)

## 使用以太坊客户端 {#working-with-ethereum-clients}

Java 生态有两个主力工具：[Web3j](https://github.com/web3j/web3j)（与以太坊客户端交互的库）和 Hyperledger Besu（Java 编写的以太坊客户端）。下面的教程带你上手：

- [用 Java、Eclipse 和 Web3j 连接以太坊客户端](https://kauri.io/article/b9eb647c47a546bc95693acc0be72546/connecting-to-an-ethereum-client-with-java-eclipse-and-web3j)
- [用 Java 和 Web3j 管理以太坊账户](https://kauri.io/article/925d923e12c543da9a0a3e617be963b4/manage-an-ethereum-account-with-java-and-web3j)
- [从智能合约生成 Java 包装器](https://kauri.io/article/84475132317d4d6a84a2c42eb9348e4b/generate-a-java-wrapper-from-your-smart-contract)
- [与以太坊智能合约交互](https://kauri.io/article/14dc434d11ef4ee18bf7d57f079e246e/interacting-with-an-ethereum-smart-contract-in-java)
- [监听以太坊智能合约事件](https://kauri.io/article/760f495423db42f988d17b8c145b0874/listening-for-ethereum-smart-contract-events-in-java)
- [在 Linux 上使用 Java 以太坊客户端 Besu（原 Pantheon）](https://kauri.io/article/276dd27f1458443295eea58403fd6965/using-pantheon-the-java-ethereum-client-with-linux)
- [在 Java 集成测试中运行 Besu（原 Pantheon）节点](https://kauri.io/article/7dc3ecc391e54f7b8cbf4e5fa0caf780/running-a-pantheon-node-in-java-integration-tests)
- [Web3j 备忘单](<https://kauri.io/web3j-cheat-sheet-(java-ethereum)/5dfa1ea941ac3d0001ce1d90/c>)

也可以用 [ethers-kt](https://github.com/Kr1ptal/ethers-kt)：这是一个异步、高性能的 Kotlin 库，用于与基于以太坊虚拟机（EVM）的区块链交互，目标平台为 JVM 和 Android。示例：

- [转账 ERC-20 代币](https://github.com/Kr1ptal/ethers-kt/blob/master/examples/src/main/kotlin/io/ethers/examples/abi/TransferERC20.kt)
- [带事件监听的 UniswapV2 兑换](https://github.com/Kr1ptal/ethers-kt/blob/master/examples/src/main/kotlin/io/ethers/examples/tokenswapwitheventlistening/TokenSwapWithEventListening.kt)
- [ETH / ERC-20 余额追踪器](https://github.com/Kr1ptal/ethers-kt/blob/master/examples/src/main/kotlin/io/ethers/examples/balancetracker/BalanceTracker.kt)

## 进阶文章 {#intermediate-articles}

- [用 IPFS 管理 Java 应用的存储](https://kauri.io/article/3e8494f4f56f48c4bb77f1f925c6d926/managing-storage-in-a-java-application-with-ipfs)
- [用 Web3j 在 Java 中管理 ERC-20 代币](https://kauri.io/article/d13e911bbf624108b1d5718175a5e0a0/manage-erc20-tokens-in-java-with-web3j)
- [Web3j 交易管理器](https://kauri.io/article/4cb780bb4d0846438d11885a25b6d7e7/web3j-transaction-managers)

## 高级使用模式 {#advanced-use-patterns}

- [用 Eventeum 构建 Java 智能合约数据缓存](https://kauri.io/article/fe81ee9612eb4e5a9ab72790ef24283d/using-eventeum-to-build-a-java-smart-contract-data-cache)

## Java 项目和工具 {#java-projects-and-tools}

- [Web3j](https://github.com/web3j/web3j) - _与以太坊客户端交互的库_
- [ethers-kt](https://github.com/Kr1ptal/ethers-kt) - _面向 EVM 链的异步、高性能 Kotlin/Java/Android 库_
- [Eventeum](https://github.com/ConsenSys/eventeum) - _事件监听器_
- [Mahuta](https://github.com/ConsenSys/mahuta) - _IPFS 开发工具_

寻找更多资源？请查看 [ethereum.org/developers](https://ethereum.org/zh/developers/)。

## Java 社区贡献者 {#java-community-contributors}

- [IO Builders](https://io.builders)
- [Kauri](https://kauri.io)
