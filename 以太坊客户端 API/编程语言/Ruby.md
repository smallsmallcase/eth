---
title: "适合 Ruby 开发者的以太坊"
description: "了解如何使用基于 Ruby 的项目和工具进行以太坊开发。"
lang: zh
incomplete: false
---

> **本文要点**
> - eth.rb 是 Ruby 的主力以太坊库：处理账户、消息签名、交易和 JSON-RPC 调用
> - SIWE（以太坊登录）生态齐全：Rails gem、OmniAuth 策略、示例项目一应俱全
> - 教程覆盖连接节点、生成地址、用 MetaMask 给 Rails 用户做身份验证
> - 社区讨论集中在 Telegram 的 ruby_eth 群

你可以用以太坊构建去中心化应用（dapp），发挥加密货币和区块链技术的优势。这类应用无须信任（trustless）：一旦部署到以太坊上，就会始终按代码运行。它们能直接控制数字资产，催生新型金融应用；它们也是去中心化的，没有单一实体或个人能控制它们，几乎无法被审查。

## 开始使用智能合约和 Solidity 语言 {#getting-started-with-smart-contracts-and-solidity}

**迈出将 Ruby 与以太坊集成的第一步。**

还需要补基础？先看 [ethereum.org/learn](https://ethereum.org/zh/learn/) 或 [ethereum.org/developers](https://ethereum.org/zh/developers/)。

- [区块链解释](https://kauri.io/article/d55684513211466da7f8cc03987607d5/blockchain-explained)
- [理解智能合约](https://kauri.io/article/e4f66c6079e74a4a9b532148d3158188/ethereum-101-part-5-the-smart-contract)
- [编写你的第一个智能合约](https://kauri.io/article/124b7db1d0cf4f47b414f8b13c9d66e2/remix-ide-your-first-smart-contract)
- [学习如何编译和部署 Solidity](https://kauri.io/article/973c5f54c4434bb1b0160cff8c695369/understanding-smart-contract-compilation-and-deployment)

## 初学者文章 {#beginner-articles}

- [终于弄懂了以太坊账户](https://dev.to/q9/finally-understanding-ethereum-accounts-1kpe)
- [用 MetaMask 给 Rails 用户做身份验证](https://dev.to/q9/finally-authenticating-rails-users-with-metamask-3fj)
- [如何用 Ruby 连接以太坊网络](https://www.quicknode.com/guides/web3-sdks/how-to-connect-to-the-ethereum-network-using-ruby)
- [如何在 Ruby 中生成新的以太坊地址](https://www.quicknode.com/guides/web3-sdks/how-to-generate-a-new-ethereum-address-in-ruby)

## 进阶文章 {#intermediate-articles}

- [用 Ruby 开发区块链应用](https://www.nopio.com/blog/blockchain-app-ruby/)
- [用连接以太坊的 Ruby 执行智能合约](https://titanwolf.org/Network/Articles/Article?AID=87285822-9b25-49d5-ba2a-7ad95fff7ef9)

## Ruby 项目和工具 {#ruby-projects-and-tools}

### 活跃项目 {#active}

- [eth.rb](https://github.com/q9f/eth.rb) - _处理以太坊账户、消息和交易的 Ruby 库与 RPC 客户端_
- [keccak.rb](https://github.com/q9f/keccak.rb) - _以太坊使用的 Keccak（SHA3）哈希_
- [siwe-ruby](https://github.com/signinwithethereum/siwe-ruby) - _以太坊登录（Sign-In with Ethereum, SIWE）的 Ruby 实现_
- [siwe-rails](https://github.com/signinwithethereum/siwe-rails) - _为 Rails 添加 SIWE 本地登录路由的 gem_
- [siwe-rails-examples](https://github.com/signinwithethereum/siwe-rails-examples) - _Ruby on Rails 中使用自定义控制器的 SIWE 示例_
- [omniauth-siwe](https://github.com/signinwithethereum/omniauth-siwe) - _SIWE 的 OmniAuth 策略_
- [omniauth-nft](https://github.com/valthon/omniauth-nft) - _基于 NFT 所有权做身份验证的 OmniAuth 策略_
- [ethereum-on-rails](https://github.com/q9f/ethereum-on-rails) - _把 MetaMask 接入 Ruby on Rails 的项目模板_

### 已归档 / 不再维护 {#archived--no-longer-maintained}

- [web3-eth](https://github.com/spikewilliams/vtada-ethereum) - _用 Ruby 调用以太坊节点的 RPC 方法_
- [ethereum_tree](https://github.com/longhoangwkm/ethereum_tree) - _按 BIP32 标准从分层确定性钱包生成 ETH 地址的 Ruby 库_
- [etherlite](https://github.com/budacom/etherlite) - _Ruby on Rails 的以太坊集成_
- [ethereum.rb](https://github.com/EthWorks/ethereum.rb) - _Ruby 以太坊客户端：通过 JSON-RPC 发送交易、创建合约并与之交互，附带节点交互工具包_
- [omniauth-ethereum.rb](https://github.com/q9f/omniauth-ethereum.rb) - _以太坊提供商的 OmniAuth 策略_

寻找更多资源？请查看[开发者主页](https://ethereum.org/zh/developers/)。

## Ruby 社区贡献者 {#ruby-community-contributors}

[以太坊 Ruby Telegram 群](https://t.me/ruby_eth)社区活跃且增长迅速，是讨论上述项目和相关话题的专门去处。
