---
title: "面向 Go 开发者的以太坊"
description: "了解如何使用基于 Go 的项目和工具进行以太坊开发"
lang: zh
incomplete: true
---

> **本文要点**
> - Go 是以太坊基础设施的主力语言：官方客户端 Geth 和高性能客户端 Erigon 都用 Go 编写
> - 学习资源从 Geth 入门视频、goethereumbook 电子书到 Erigon 源码级指南
> - 项目清单覆盖客户端、矿池、HD 钱包、Plasma 扩容实现和各类 SDK
> - 社区入口包括 Geth Discord/Gitter、Gophers Slack 的 #ethereum 频道

你可以用以太坊构建去中心化应用（dapp）。这类应用无须信任（trustless）：一旦部署到以太坊上，就会始终按代码运行。它们运行在点对点网络上，没有单点故障，也没有任何单一实体或个人能控制它们，几乎无法被审查。它们还能直接控制数字资产，催生新型应用。

## 智能合约与 Solidity 语言入门 {#getting-started-with-smart-contracts-and-solidity}

**迈出将 Go 与以太坊集成的第一步。**

还需要补基础？先看 [ethereum.org/learn](https://ethereum.org/zh/learn/) 或 [ethereum.org/developers](https://ethereum.org/zh/developers/)。

- [区块链解释](https://kauri.io/article/d55684513211466da7f8cc03987607d5/blockchain-explained)
- [了解智能合约](https://kauri.io/article/e4f66c6079e74a4a9b532148d3158188/ethereum-101-part-5-the-smart-contract)
- [编写你的第一个智能合约](https://kauri.io/article/124b7db1d0cf4f47b414f8b13c9d66e2/remix-ide-your-first-smart-contract)
- [学习如何编译和部署 Solidity](https://kauri.io/article/973c5f54c4434bb1b0160cff8c695369/understanding-smart-contract-compilation-and-deployment)
- [合约教程](https://github.com/ethereum/go-ethereum/wiki/Contract-Tutorial)

## 初学者文章和书籍 {#beginner-articles-and-books}

- [Geth 入门](https://medium.com/@tzhenghao/getting-started-with-geth-c1a30b8d6458)
- [用 Go 连接以太坊](https://www.youtube.com/watch?v=-7uChuO_VzM)
- [用 Go 部署以太坊智能合约](https://www.youtube.com/watch?v=pytGqQmDslE)
- [在 Go 中测试和部署以太坊智能合约的分步指南](https://hackernoon.com/a-step-by-step-guide-to-testing-and-deploying-ethereum-smart-contracts-in-go-9fc34b178d78)
- [电子书：使用 Go 进行以太坊开发](https://goethereumbook.org/) - _系统讲解如何用 Go 开发以太坊应用_

## 进阶文章和文档 {#intermediate-articles-and-docs}

- [Geth 文档](https://geth.ethereum.org/docs) - _以太坊官方 Go 客户端 Geth 的文档_
- [Erigon 程序员指南](https://github.com/ledgerwatch/erigon/blob/devel/docs/programmers_guide/guide.md) - _图解状态树、多重证明和交易处理_
- [Erigon 与无状态以太坊](https://youtu.be/3-Mn7OckSus?t=394) - _2020 年以太坊社区大会（EthCC 3）演讲_
- [Erigon：优化以太坊客户端](https://www.youtube.com/watch?v=CSpc1vZQW2Q) - _2018 年 Devcon 4 演讲_
- [Geth GoDoc](https://godoc.org/github.com/ethereum/go-ethereum)
- [用 Geth 和 Go 创建 dapp](https://kauri.io/#collections/A%20Hackathon%20Survival%20Guide/creating-a-dapp-in-go-with-geth/)
- [用 Go 和 Geth 在以太坊私有网络上工作](https://myhsts.org/tutorial-learn-how-to-work-with-ethereum-private-network-with-golang-with-geth.php)
- [用 Go 对以太坊上的 Solidity 合约做单元测试](https://medium.com/coinmonks/unit-testing-solidity-contracts-on-ethereum-with-go-3cc924091281)
- [把 Geth 当作库使用的快速参考](https://medium.com/coinmonks/web3-go-part-1-31c68c68e20e)

## 高级使用模式 {#advanced-use-patterns}

- [Geth 模拟后端（simulated backend）](https://kauri.io/#collections/An%20ethereum%20test%20toolkit%20in%20Go/the-geth-simulated-backend/#_top)
- [基于以太坊和 Quorum 的区块链即服务应用](https://blockchain.dcwebmakers.com/blockchain-as-a-service-apps-using-ethereum-and-quorum.html)
- [在以太坊应用中使用分布式存储：IPFS 与 Swarm](https://blockchain.dcwebmakers.com/work-with-distributed-storage-ipfs-and-swarm-in-ethereum.html)
- [移动客户端：库与进程内以太坊节点](https://github.com/ethereum/go-ethereum/wiki/Mobile-Clients:-Libraries-and-Inproc-Ethereum-Nodes)
- [原生 dapp：以太坊合约的 Go 绑定](https://github.com/ethereum/go-ethereum/wiki/Native-DApps:-Go-bindings-to-Ethereum-contracts)

## Go 项目和工具 {#go-projects-and-tools}

- [Geth（go-ethereum）](https://github.com/ethereum/go-ethereum) - _以太坊协议的官方 Go 实现_
- [go-ethereum 代码分析](https://github.com/ZtesoftCS/go-ethereum-code-analysis) - _Geth 源码的审查与分析_
- [Erigon](https://github.com/ledgerwatch/erigon) - _从 Geth 衍生的高性能客户端，专注于归档节点_
- [Golem](https://github.com/golemfactory/golem) - _构建全球算力市场的项目_
- [Quorum](https://github.com/jpmorganchase/quorum) - _支持数据隐私的以太坊许可型实现_
- [Prysm](https://github.com/prysmaticlabs/prysm) - _以太坊 2.0（路线图代号 Serenity）的 Go 实现_
- [Eth Tweet](https://github.com/yep/eth-tweet) - _去中心化推特：运行在以太坊区块链上的微博服务_
- [Plasma MVP（Go）](https://github.com/kyokan/plasma) - _最小可行 Plasma（MVP）规范的 Go 实现与扩展；Plasma 是一种链下扩容方案_
- [open-ethereum-pool](https://github.com/sammy007/open-ethereum-pool) - _开源的以太坊矿池_
- [go-ethereum-hdwallet](https://github.com/miguelmota/go-ethereum-hdwallet) - _Go 实现的以太坊 HD（分层确定性）钱包派生_
- [Multi Geth](https://github.com/multi-geth/multi-geth) - _支持多种以太坊网络的 Geth 分支_
- [Geth 轻客户端](https://github.com/zsfelfoldi/go-ethereum/wiki/Geth-Light-Client) - _轻量级以太坊子协议的 Geth 实现_
- [goether（以太坊 Go SDK）](https://github.com/everFinance/goether) - _Go 实现的轻量以太坊钱包与实用工具_
- [Covalent Go SDK](https://github.com/covalenthq/covalent-api-sdk-go) - _通过 Go SDK 高效访问 200 多条区块链的数据_

寻找更多资源？请查看 [ethereum.org/developers](https://ethereum.org/zh/developers/)。

## Go 社区贡献者 {#go-community-contributors}

- [Geth Discord](https://discordapp.com/invite/nthXNEv)
- [Geth Gitter](https://gitter.im/ethereum/go-ethereum)
- [Gophers Slack](https://invite.slack.golangbridge.org/) - [#ethereum 频道](https://gophers.slack.com/messages/C9HP1S9V2)
- [以太坊 StackExchange](https://ethereum.stackexchange.com/)
- [Multi Geth Gitter](https://gitter.im/ethoxy/multi-geth)
- [以太坊 Gitter](https://gitter.im/ethereum/home)
- [Geth 轻客户端 Gitter](https://gitter.im/ethereum/light-client)

## 其他汇总列表 {#other-aggregated-lists}

- [Awesome Ethereum](https://github.com/btomashvili/awesome-ethereum)
- [ConsenSys：以太坊开发者工具权威列表](https://web.archive.org/web/2023/https://media.consensys.net/an-definitive-list-of-ethereum-developer-tools-2159ce865974) | [GitHub 源码](https://github.com/ConsenSys/ethereum-developer-tools-list)
