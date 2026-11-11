---
title: "面向 JavaScript 开发者的以太坊"
description: "了解如何使用基于 JavaScript 的项目和工具进行以太坊开发。"
lang: zh
---

> **本文要点**
> - JavaScript 是以太坊生态最主流的语言之一，EthereumJS 团队把协议各层都搬进了 JS
> - 与链交互用 Web3.js、Ethers.js、viem 等 API 库；不写合约也能构建 dapp
> - @ethereumjs/evm 是以太坊虚拟机（EVM）的 JavaScript 实现，适合通过读代码理解协议
> - 想写自己的智能合约，推荐 Solidity——语法与 JavaScript 相近

JavaScript 是以太坊生态中最受欢迎的语言之一。[EthereumJS 团队](https://github.com/ethereumjs)致力于把尽可能多的以太坊组件用 JavaScript 实现，[技术栈的各个层面](../../以太坊技术栈/技术栈简介.md)都有机会编写 JavaScript（或类似语言）。

## 与以太坊交互 {#interact-with-ethereum}

### JavaScript API 库 {#javascript-api-libraries}

想用 JavaScript 查询区块链、发送交易，最方便的方式是使用 [JavaScript API 库](../JavaScript%20API.md)。它们封装了与[以太坊节点](../../基础主题/节点和客户端/节点和客户端.md)交互的细节，让开发者轻松上手。

这些库也能与链上已有的智能合约交互——也就是说，只用 JavaScript 就能构建去中心化应用（dapp），不必自己写合约。

**值得一看：**

- [Web3.js](https://web3js.readthedocs.io)
- [Ethers.js](https://ethers.org) - _以太坊钱包实现与实用工具，提供 JavaScript 和 TypeScript 版本_
- [viem](https://viem.sh) - _以太坊的 TypeScript 接口，提供与以太坊交互的底层无状态原语_
- [Drift](https://ryangoree.github.io/drift/) - _TypeScript 元库，内置缓存、钩子和测试模拟，可跨多个 Web3 库进行以太坊开发_

### 智能合约 {#smart-contracts}

JavaScript 开发者想编写自己的智能合约，可以熟悉一下 [Solidity](https://solidity.readthedocs.io)：它是最受欢迎的智能合约语言，语法与 JavaScript 相近，上手相对容易。

延伸阅读：[智能合约](../../以太坊技术栈/智能合约/智能合约.md)。

## 了解协议 {#understand-the-protocol}

### 以太坊虚拟机 {#the-ethereum-virtual-machine}

[以太坊虚拟机（EVM）](../../基础主题/以太坊虚拟机%20(EVM)/以太坊虚拟机%20(EVM).md)有一个 JavaScript 实现，支持最新的分叉规则——也就是历次计划升级对 EVM 规则的修改。

它拆分成多个 JavaScript 包，分别对应：

- 账户
- 区块
- 区块链本身
- 交易
- 等等

读这些包能帮你回答「账户的数据结构长什么样」这类问题。如果你更喜欢读代码而不是读文档，这个实现是理解协议的绝佳替代材料。

**查看 EVM**  
[`@ethereumjs/evm`](https://github.com/ethereumjs/ethereumjs-monorepo/tree/master/packages/evm)

### 节点和客户端 {#nodes-and-clients}

EthereumJS 客户端正在积极开发中，让你用熟悉的 JavaScript 深入了解以太坊客户端的工作原理。

**查看客户端**  
[`@ethereumjs/client`](https://github.com/ethereumjs/ethereumjs-monorepo/tree/master/packages/client)

## 其他项目 {#other-projects}

以太坊 JavaScript 领域还有许多其他活跃项目，包括：

- 钱包实用工具库
- 生成、导入和导出以太坊密钥的工具
- `merkle-patricia-tree` 的实现——以太坊黄皮书中定义的默克尔帕特里夏树（MPT）数据结构

到 [EthereumJS 仓库](https://github.com/ethereumjs)里深入探索你感兴趣的方向。

## 延伸阅读 {#further-reading}

_知道对你有帮助的社区资源吗？欢迎编辑本页面，把它加进来！_
