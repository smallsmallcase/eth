---
title: "面向 Rust 开发者的以太坊"
description: "了解如何使用基于 Rust 的项目和工具在以太坊上进行开发"
lang: zh
incomplete: true
---

> **本文要点**
> - Rust 是以太坊基础设施的重要语言：Lighthouse（共识客户端）、Reth（节点实现）、Foundry（开发工具包）
> - Alloy 和 ethers-rs 提供与以太坊及其他 EVM 链交互的库
> - OpenEthereum 已弃用，相关旧教程仅作历史参考，请改用其他客户端
> - 还有 ewasm、SputnikVM 等 EVM 实现，以及 Arbitrum 的 Rust SDK Stylus

你可以用以太坊构建去中心化应用（dapp），发挥加密货币和区块链技术的优势。这类应用无须信任（trustless）：一旦部署到以太坊上，就会始终按代码运行。它们能直接控制数字资产，催生新型金融应用；它们也是去中心化的，没有单一实体或个人能控制它们，几乎无法被审查。

## 智能合约与 Solidity 语言入门 {#getting-started-with-smart-contracts-and-solidity}

**迈出将 Rust 与以太坊集成的第一步。**

还需要补基础？先看 [ethereum.org/learn](https://ethereum.org/zh/learn/) 或 [ethereum.org/developers](https://ethereum.org/zh/developers/)。

- [区块链解释](https://kauri.io/article/d55684513211466da7f8cc03987607d5/blockchain-explained)
- [理解智能合约](https://kauri.io/article/e4f66c6079e74a4a9b532148d3158188/ethereum-101-part-5-the-smart-contract)
- [编写你的第一个智能合约](https://kauri.io/article/124b7db1d0cf4f47b414f8b13c9d66e2/remix-ide-your-first-smart-contract)
- [学习如何编译和部署 Solidity](https://kauri.io/article/973c5f54c4434bb1b0160cff8c695369/understanding-smart-contract-compilation-and-deployment)

## 初学者文章 {#beginner-articles}

- [Rust 以太坊客户端（OpenEthereum）](https://openethereum.github.io/) - **注意：OpenEthereum [已弃用](https://medium.com/openethereum/gnosis-joins-erigon-formerly-turbo-geth-to-release-next-gen-ethereum-client-c6708dd06dd)，不再维护。**请谨慎使用，最好切换到其他客户端实现。
- [用 Rust 向以太坊发送交易](https://kauri.io/#collections/A%20Hackathon%20Survival%20Guide/sending-ethereum-transactions-with-rust/)
- [用 Rust Wasm 为 Kovan 测试网编写合约的分步教程](https://github.com/paritytech/pwasm-tutorial)

## 进阶文章 {#intermediate-articles}

## 高级使用模式 {#advanced-use-patterns}

- [pwasm_ethereum：与类以太坊网络交互的外部库](https://github.com/openethereum/pwasm-ethereum)
- [用 JavaScript 和 Rust 构建去中心化聊天应用](https://medium.com/perlin-network/build-a-decentralized-chat-using-javascript-rust-webassembly-c775f8484b52)
- [用 Vue.js 和 Rust 构建去中心化待办事项应用](https://medium.com/@jjmace01/build-a-decentralized-todo-app-using-vue-js-rust-webassembly-5381a1895beb)
- [用 Rust 构建区块链](https://blog.logrocket.com/how-to-build-a-blockchain-in-rust/)

## Rust 项目和工具 {#rust-projects-and-tools}

- [pwasm-ethereum](https://github.com/paritytech/pwasm-ethereum) - _与类以太坊网络交互的外部函数集合_
- [Lighthouse](https://github.com/sigp/lighthouse) - _快速的以太坊共识层客户端_
- [Ethereum WebAssembly（ewasm）](https://ewasm.readthedocs.io/en/mkdocs/) - _提议用 WebAssembly 的确定性子集重新设计以太坊智能合约执行层_
- [oasis_std](https://docs.rs/oasis-std/latest/oasis_std/index.html) - _OASIS API 参考_
- [Solaris](https://github.com/paritytech/sol-rs) - _Solidity 智能合约单元测试工具，使用 Parity 客户端的原生 EVM_
- [SputnikVM](https://github.com/rust-blockchain/evm) - _Rust 实现的以太坊虚拟机_
- [Wavelet](https://github.com/perlin-network/smart-contract-rs) - _用 Rust 编写 Wavelet 智能合约_
- [Foundry](https://github.com/foundry-rs/foundry) - _以太坊应用开发工具包_
- [Alloy](https://alloy.rs) - _高性能、测试充分、文档齐全的库，用于与以太坊和其他基于 EVM 的链交互_
- [Ethers_rs](https://github.com/gakonst/ethers-rs) - _以太坊库与钱包实现_
- [SewUp](https://github.com/second-state/SewUp) - _用 Rust 构建以太坊 WebAssembly 合约的库，体验类似普通后端开发_
- [Substreams](https://github.com/streamingfast/substreams) - _并行化的区块链数据索引技术_
- [Reth](https://github.com/paradigmxyz/reth) - _Rust Ethereum 的缩写，新一代以太坊全节点实现_
- [Awesome Ethereum Rust](https://github.com/Vid201/awesome-ethereum-rust) - _以太坊生态中 Rust 项目的精选集合_
- [Stylus](https://github.com/OffchainLabs/stylus) - _在 Arbitrum 上构建智能合约的 Rust SDK_

寻找更多资源？请查看 [ethereum.org/developers](https://ethereum.org/zh/developers/)。

## Rust 社区贡献者 {#rust-community-contributors}

- [Ethereum WebAssembly Gitter](https://gitter.im/ewasm/Lobby)
- [Oasis Gitter](https://gitter.im/Oasis-official/Lobby)
- [Parity Gitter](https://gitter.im/paritytech/parity)
- [Enigma Discord](https://discord.gg/SJK32GY)
