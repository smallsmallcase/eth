---
title: "适合 Python 开发者的以太坊"
description: "学习如何使用基于 Python 的项目和工具在以太坊上进行开发"
lang: zh
incomplete: true
---

> **本文要点**
> - Python 生态以 Web3.py 为核心；Vyper 让你用 Python 风格的语言写智能合约
> - 活跃框架有 Ape、Moccasin、Titanoboa；Brownie、Trinity 等已归档，选型时注意
> - 高级主题覆盖实时事件订阅、WebSocket、Slither 静态分析和 DeFi 实战教程
> - Yearn、Curve、Sushi 等项目的开源合约代码库是很好的实战参考

你可以用以太坊构建去中心化应用（dapp），发挥加密货币和区块链技术的优势。这类应用无须信任（trustless）：一旦部署到以太坊上，就会始终按代码运行。它们能直接控制数字资产，催生新型金融应用；它们也是去中心化的，没有单一实体或个人能控制它们，几乎无法被审查。

## 智能合约和 Solidity 语言入门 {#getting-started-with-smart-contracts-and-solidity}

**迈出将 Python 与以太坊集成的第一步。**

还需要补基础？先看 [ethereum.org/learn](https://ethereum.org/zh/learn/) 或 [ethereum.org/developers](https://ethereum.org/zh/developers/)。

- [区块链解释](https://kauri.io/article/d55684513211466da7f8cc03987607d5/blockchain-explained)
- [了解智能合约](https://kauri.io/article/e4f66c6079e74a4a9b532148d3158188/ethereum-101-part-5-the-smart-contract)
- [编写你的第一个智能合约](https://kauri.io/article/124b7db1d0cf4f47b414f8b13c9d66e2/remix-ide-your-first-smart-contract)
- [学习如何编译和部署 Solidity](https://kauri.io/article/973c5f54c4434bb1b0160cff8c695369/understanding-smart-contract-compilation-and-deployment)
- [2023 年区块链中的 Python 现状报告](https://tradingstrategy.ai/blog/the-state-of-python-in-blockchain-in-2023)

## 初学者文章 {#beginner-articles}

- [Web3.py 概述](https://web3py.readthedocs.io/en/latest/overview.html)
- [以太坊 Python 生态系统之旅](https://snakecharmers.ethereum.org/python-ecosystem/)
- [（Python）开发者的以太坊指南](https://snakecharmers.ethereum.org/a-developers-guide-to-ethereum-pt-1/)
- [以太坊 Python 黑客松获奖指南](https://snakecharmers.ethereum.org/prize-worthy/)
- [用 Vyper 写智能合约入门](https://kauri.io/#collections/Getting%20Started/an-introduction-to-smart-contracts-with-vyper/)
- [如何用 Python Flask 开发以太坊合约？](https://medium.com/coinmonks/how-to-develop-ethereum-contract-using-python-flask-9758fe65976e)
- [Web3.py 简介 · 适合 Python 开发者的以太坊](https://www.dappuniversity.com/articles/web3-py-intro)
- [如何用 Python 和 Web3.py 调用智能合约函数](https://stackoverflow.com/questions/57580702/how-to-call-a-smart-contract-function-using-python-and-web3-py)

## 进阶文章 {#intermediate-articles}

- [Web3.py 的好搭档：Ape 简介](https://snakecharmers.ethereum.org/intro-to-ape/)
- [面向 Python 程序员的 dapp 开发](https://www.youtube.com/watch?v=tE-8bG35VNw)
- [创建 Python 以太坊接口：第 1 部分](https://hackernoon.com/creating-a-python-ethereum-interface-part-1-4d2e47ea0f4d)
- [Python 中的以太坊智能合约：一份（相对）全面的指南](https://hackernoon.com/ethereum-smart-contracts-in-python-a-comprehensive-ish-guide-771b03990988)

## 高级使用模式 {#advanced-use-patterns}

- [Web3.py 模式：实时事件订阅](https://snakecharmers.ethereum.org/subscriptions/)
- [Web3.py 模式：WebSocketProvider](https://snakecharmers.ethereum.org/websocketprovider/)
- [用 Python 编译、部署和调用以太坊智能合约](https://yohanes.gultom.id/2018/11/28/compiling-deploying-and-calling-ethereum-smartcontract-using-python/)
- [用 Slither 分析 Solidity 智能合约](https://kauri.io/#collections/DevOps/analyze-solidity-smart-contracts-with-slither/#analyze-solidity-smart-contracts-with-slither)
- [区块链金融科技教程：用 Python 实现借贷](https://blog.chain.link/blockchain-fintech-defi-tutorial-lending-borrowing-python/)

## 存档文章 {#archived-articles}

- [用 Python 和 Brownie 部署你自己的 ERC-20 代币](https://betterprogramming.pub/python-blockchain-token-deployment-tutorial-create-an-erc20-77a5fd2e1a58)
- [用 Brownie 和 Python 部署智能合约](https://dev.to/patrickalphac/using-brownie-for-to-deploy-smart-contracts-1kkp)
- [用 Brownie 创建 NFT 并在 OpenSea 上展示](https://www.freecodecamp.org/news/how-to-make-an-nft-and-render-on-opensea-marketplace/)

## Python 项目和工具 {#python-projects-and-tools}

- [Web3.py](https://github.com/ethereum/web3.py) - _与以太坊交互的 Python 库_
- [Vyper](https://github.com/ethereum/vyper/) - _面向 EVM 的 Python 风格智能合约语言_
- [Titanoboa](https://github.com/vyperlang/titanoboa/) - _Vyper 的解释器与原生测试工具，支持主网分叉、调试和清晰的错误回溯_
- [Moccasin](https://github.com/Cyfrin/moccasin) - _基于 Titanoboa 的 Vyper/Python 智能合约开发与测试框架_
- [Ape](https://github.com/ApeWorX/ape) - _面向 Python 开发者、数据科学家和安全研究人员的智能合约开发工具_
- [py-evm](https://github.com/ethereum/py-evm) - _以太坊虚拟机（EVM）的 Python 实现_
- [eth-tester](https://github.com/ethereum/eth-tester) - _测试以太坊应用的工具_
- [eth-utils](https://github.com/ethereum/eth-utils/) - _以太坊相关代码库的通用实用函数_
- [py-solc-x](https://pypi.org/project/py-solc-x/) - _solc（Solidity 编译器）的 Python 封装，支持 0.5.x 版本_
- [pymaker](https://github.com/makerdao/pymaker) - _Maker 合约的 Python API_
- [siwe](https://github.com/signinwithethereum/siwe-py) - _以太坊登录（Sign-In with Ethereum, SIWE）的 Python 实现_
- [web3-ethereum-defi](https://github.com/tradingstrategy-ai/web3-ethereum-defi) - _封装 ERC-20、Uniswap 等热门协议现成集成的 Python 包，用于 DeFi 开发_
- [Wake](https://getwake.io) - _一体化 Python 框架：合约测试、模糊测试、部署、漏洞扫描和代码导航（配套语言服务器 [Tools for Solidity](https://marketplace.visualstudio.com/items?itemName=AckeeBlockchain.tools-for-solidity)）_
- [DeFiPy](https://github.com/defipy-devs/defipy) - _DeFi 分析与自动做市商（AMM）模拟的 Python SDK，覆盖 Uniswap V2/V3、Balancer 和 Curve_

### 已存档 / 不再维护 {#archived--no-longer-maintained}

- [Trinity](https://github.com/ethereum/trinity) - _以太坊 Python 客户端_
- [Mamba](https://github.com/arjunaskykok/mamba) - _编写、编译和部署 Vyper 智能合约的框架_
- [Brownie](https://github.com/eth-brownie/brownie) - _部署、测试以太坊智能合约并与之交互的 Python 框架_
- [pydevp2p](https://github.com/ethereum/pydevp2p) - _以太坊 P2P 协议栈的实现_
- [py-wasm](https://github.com/ethereum/py-wasm) - _WebAssembly 解释器的 Python 实现_

寻找更多资源？请查看 [ethereum.org/developers](https://ethereum.org/zh/developers/)。

## 使用 Python 工具的项目 {#projects-using-python-tooling}

以下以太坊项目使用了本页提到的工具。它们的开源代码库是学习示例代码和最佳实践的好材料。

- [Yearn Finance](https://yearn.finance/) 和 [Yearn 金库合约代码库](https://github.com/yearn/yearn-vaults)
- [Curve](https://www.curve.finance/) 和 [Curve 智能合约代码库](https://github.com/curvefi/curve-contract)
- [BadgerDAO](https://badger.com/) 和 [使用 Brownie 工具链的智能合约](https://github.com/Badger-Finance/badger-system)
- [Sushi](https://sushi.com/) 使用 [Python 管理和部署其归属合约](https://github.com/sushiswap/sushi-vesting-protocols)
- [Alpha Finance](https://alphaventuredao.io/)（以 Alpha Homora 闻名）使用 [Brownie 测试和部署智能合约](https://github.com/AlphaFinanceLab/alpha-staking-contract)

## Python 社区讨论 {#python-community-contributors}

- [以太坊 Python 社区 Discord](https://discord.gg/9zk7snTfWe)：讨论 Web3.py 和其他 Python 框架
- [Vyper Discord](https://discord.gg/SdvKC79cJk)：讨论 Vyper 智能合约编程

## 其他汇总列表 {#other-aggregated-lists}

Vyper wiki 维护了一份[极好的 Vyper 资源列表](https://github.com/vyperlang/vyper/wiki/Vyper-tools-and-resources)。
