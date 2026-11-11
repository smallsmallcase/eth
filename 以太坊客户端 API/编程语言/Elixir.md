---
title: "面向 Elixir 开发者的以太坊"
description: "了解如何使用基于 Elixir 的项目和工具在以太坊上进行开发。"
lang: zh
incomplete: false
---

> **本文要点**
> - Elixir 通过 ethereumex（JSON-RPC 客户端）和 ethers（Web3 库）与以太坊交互
> - 配套库覆盖 ABI 编解码、RLP 编码、Keccak 哈希和 BIP32/44 密钥派生
> - 项目清单区分活跃维护与已归档，选型时注意区分
> - 社区讨论集中在 Elixir Slack 的 #ethereum 频道

你可以用以太坊构建去中心化应用（dapp），发挥加密货币和区块链技术的优势。这类应用无须信任（trustless）：一旦部署到以太坊上，就会始终按代码运行。它们能直接控制数字资产，催生新型金融应用；它们也是去中心化的，没有单一实体或个人能控制它们，几乎无法被审查。

## 智能合约与 Solidity 语言入门 {#getting-started-with-smart-contracts-and-solidity}

**迈出将 Elixir 与以太坊集成的第一步。**

还需要补基础？先看 [ethereum.org/learn](https://ethereum.org/zh/learn/) 或 [ethereum.org/developers](https://ethereum.org/zh/developers/)。

- [区块链解释](https://kauri.io/article/d55684513211466da7f8cc03987607d5/blockchain-explained)
- [理解智能合约](https://kauri.io/article/e4f66c6079e74a4a9b532148d3158188/ethereum-101-part-5-the-smart-contract)
- [编写你的第一个智能合约](https://kauri.io/article/124b7db1d0cf4f47b414f8b13c9d66e2/remix-ide-your-first-smart-contract)
- [学习如何编译和部署 Solidity](https://kauri.io/article/973c5f54c4434bb1b0160cff8c695369/understanding-smart-contract-compilation-and-deployment)

## 初学者文章 {#beginner-articles}

- [终于弄懂以太坊账户了](https://dev.to/q9/finally-understanding-ethereum-accounts-1kpe)
- [Ethers——面向 Elixir 的一流以太坊 Web3 库](https://medium.com/@alisinabh/announcing-ethers-a-first-class-ethereum-web3-library-for-elixir-1d64e9409122)

## 进阶文章 {#intermediate-articles}

- [如何用 Elixir 签署原始以太坊合约交易](https://kohlerjp.medium.com/how-to-sign-raw-ethereum-contract-transactions-with-elixir-f8822bcc813b)
- [以太坊智能合约与 Elixir](https://medium.com/agile-alpha/ethereum-smart-contracts-and-elixir-c7c4b239ddb4)

## Elixir 项目与工具 {#elixir-projects-and-tools}

### 活跃项目 {#active}

- [block_keys](https://github.com/ExWeb3/block_keys) - _BIP32 和 BIP44 的 Elixir 实现（确定性钱包的多账户层级结构）_
- [ethereumex](https://github.com/mana-ethereum/ethereumex) - _以太坊区块链的 Elixir JSON-RPC 客户端_
- [ethers](https://github.com/ExWeb3/elixir_ethers) - _全面的 Web3 库，用 Elixir 与以太坊智能合约交互_
- [ethers_kms](https://github.com/ExWeb3/elixir_ethers_kms) - _Ethers 的 KMS 签名器库，用 AWS KMS 签署交易_
- [ex_abi](https://github.com/poanetwork/ex_abi) - _以太坊 ABI（应用二进制接口）的 Elixir 解析/解码/编码实现_
- [ex_keccak](https://github.com/ExWeb3/ex_keccak) - _基于 NIF 封装 tiny-keccak Rust crate，计算 Keccak SHA3-256 哈希_
- [ex_rlp](https://github.com/mana-ethereum/ex_rlp) - _以太坊 RLP（递归长度前缀）编码的 Elixir 实现_

### 已归档 / 不再维护 {#archived--no-longer-maintained}

- [eth](https://hex.pm/packages/eth) - _Elixir 的以太坊实用工具_
- [exw3](https://github.com/hswick/exw3) - _Elixir 的高级以太坊 RPC 客户端_
- [mana](https://github.com/mana-ethereum/mana) - _用 Elixir 编写的以太坊全节点实现_

寻找更多资源？请查看[开发者主页](https://ethereum.org/zh/developers/)。

## Elixir 社区贡献者 {#elixir-community-contributors}

[Elixir Slack 的 #ethereum 频道](https://elixir-lang.slack.com/archives/C5RPZ3RJL)社区增长迅速，是讨论上述项目和相关话题的专门去处。
