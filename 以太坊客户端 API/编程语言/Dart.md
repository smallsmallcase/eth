---
title: "适合 Dart 开发者的以太坊"
description: "学习如何使用 Dart 语言进行以太坊开发"
lang: zh
incomplete: true
---

> **本文要点**
> - Dart（配合 Flutter）可以构建以太坊去中心化应用（dapp）：合约用 Solidity 写，界面用 Dart 写
> - 教程从 Hello World 到 MetaMask 钱包集成都有，含视频和训练营课程
> - 两个活跃维护的 Dart 库 web3dart 和 ethereum 封装了以太坊 JSON-RPC API
> - 更多地址处理、行情查询类库可在 pub.dev 上检索

本页汇总 Dart 开发者的以太坊资源：入门教程、客户端库和相关工具。

## 智能合约与 Solidity 语言入门 {#getting-started-with-smart-contracts-and-solidity}

Dart 本身不用于编写智能合约：合约一般用 Solidity 编写，Dart 负责应用端。下面的教程会带你把两者串起来。

## 教程 {#tutorials}

- [Flutter 与区块链——Hello World 去中心化应用（dapp）](https://www.geeksforgeeks.org/flutter-and-blockchain-hello-world-dapp/)：手把手走完入门全流程：
  1. 用 [Solidity](https://soliditylang.org/) 编写智能合约
  2. 用 Dart 编写用户界面
- [用 Flutter 构建移动端 dapp](https://medium.com/dash-community/building-a-mobile-dapp-with-flutter-be945c80315a)：篇幅短得多，适合已经了解基础知识的读者
- 喜欢看视频学习？[构建你的第一个区块链 Flutter 应用](https://www.youtube.com/watch?v=3Eeh3pJ6PeA)时长约一小时
- 想更快上手，可以看[用 Flutter 和 Dart 在以太坊上构建区块链 dapp](https://www.youtube.com/watch?v=jaMFEOCq_1s)，只要二十分钟左右
- [在 Flutter 应用中通过 WalletConnect 的 Web3Modal 集成 MetaMask](https://www.youtube.com/watch?v=v_M2buHCpc4)：短视频，演示如何用 [Web3Modal](https://pub.dev/packages/web3modal_flutter) 库把 MetaMask 钱包接进 Flutter 应用
- [Solidity + Flutter 移动端区块链开发训练营](https://youtube.com/playlist?list=PL4V4Unlk5luhQ26ERO6hWEbcUwHDSSmVH)：全栈移动端区块链开发课程播放列表

## 使用以太坊客户端 {#working-with-ethereum-clients}

用 Dart 构建 dapp 时，可以通过库来调用以太坊的 [JSON-RPC API](../JSON-RPC.md)。目前至少有两个仍在维护的 Dart 库：

1. [web3dart](https://pub.dev/packages/web3dart)（来自 pwa.ir）
2. [Ethereum 5.0.0](https://pub.dev/packages/ethereum)（来自 darticulate.com）

还有一些库专注于特定功能，比如操作以太坊地址、查询加密货币价格。[完整列表见 pub.dev](https://pub.dev/dart/packages?q=ethereum)。
