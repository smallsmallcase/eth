---
title: "后端 API 库"
description: "介绍以太坊客户端 API 库，让你能从后端应用程序与区块链交互。"
lang: zh
---

> **本文要点**
> - 应用要读写以太坊，必须连接节点；所有客户端都实现了统一的 JSON-RPC 接口
> - 各编程语言都有封装好的库，把 JSON-RPC 请求变成直观的单行调用
> - 不想自己跑节点，可以用节点服务商（Alchemy、Infura、QuickNode 等）提供的 API
> - 本文按「基础设施和节点服务 / 开发工具 / 区块链服务」三类列出可用库

软件应用要与[以太坊](https://ethereum.org/zh/)区块链交互——读取链上数据、向网络发送交易——就必须连接一个以太坊节点。

每个以太坊客户端都实现了 [JSON-RPC](JSON-RPC.md) 规范，因此应用可以依赖一组统一的[方法](JSON-RPC.md#json-rpc-methods)，不必关心背后是哪种客户端实现。

无论你用哪种编程语言，生态中都有便利的库可用。它们把底层的 JSON-RPC 请求封装成直观的单行调用，让与以太坊的交互轻松得多。

## 前提条件 {#prerequisites}

了解[以太坊技术栈](../以太坊技术栈/技术栈简介.md)和[以太坊客户端](../基础主题/节点和客户端/节点和客户端.md)的基本概念会有帮助。

## 为什么要使用库？ {#why-use-a-library}

这些库封装了与节点直接交互的复杂细节，还提供各种实用函数（比如 ETH 与 gwei 之间的换算）。你不必在客户端的细节上花时间，可以专注应用本身的功能。

## 可用的库 {#available-libraries}

### 基础设施和节点服务 {#infrastructure-and-node-services}

**Alchemy** — _以太坊开发平台。_

- [alchemy.com](https://www.alchemy.com/)
- [文档](https://www.alchemy.com/docs/)
- [GitHub](https://github.com/alchemyplatform)
- [Discord](https://discord.com/invite/alchemyplatform)

**All That Node** — _节点即服务。_

- [All That Node.com](https://www.allthatnode.com/)
- [文档](https://docs.allthatnode.com)
- [Discord](https://discord.gg/GmcdVEUbJM)

**Blast（Bware Labs 出品）** — _面向以太坊主网和测试网的去中心化 API。_

- [blastapi.io](https://blastapi.io/)
- [文档](https://docs.blastapi.io)
- [Discord](https://discord.gg/SaRqmRUjjQ)

**BlockPi** — _更高效、更快速的 RPC 服务。_

- [blockpi.io](https://blockpi.io/)
- [文档](https://docs.blockpi.io/)
- [GitHub](https://github.com/BlockPILabs)
- [Discord](https://discord.com/invite/xTvGVrGVZv)

**Cloudflare 以太坊网关**

- [cloudflare-eth.com](https://www.cloudflare.com/application-services/products/web3/)

**Etherscan** — _区块浏览器和交易 API。_

- [文档](https://docs.etherscan.io/)

**Blockscout** — _开源区块浏览器。_

- [文档](https://docs.blockscout.com/)

**GetBlock** — _面向 Web3 开发的区块链即服务。_

- [GetBlock.io](https://getblock.io/)
- [文档](https://docs.getblock.io/)

**Infura** — _以太坊 API 即服务。_

- [infura.io](https://infura.io)
- [文档](https://docs.infura.io/api)
- [GitHub](https://github.com/INFURA)

**Node RPC** — _高性价比的以太坊虚拟机（EVM）JSON-RPC 提供商。_

- [noderpc.xyz](https://www.noderpc.xyz/)
- [文档](https://docs.noderpc.xyz/node-rpc)

**NOWNodes** — _全节点和区块浏览器。_

- [NOWNodes.io](https://nownodes.io/)
- [文档](https://nownodes.gitbook.io/documentation)

**QuickNode** — _区块链基础设施即服务。_

- [quicknode.com](https://quicknode.com)
- [文档](https://www.quicknode.com/docs/welcome)
- [Discord](https://discord.gg/quicknode)

**Rivet** — _基于开源软件的以太坊和以太坊经典 API 即服务。_

- [rivet.cloud](https://rivet.cloud)
- [文档](https://rivet.cloud/docs/)
- [GitHub](https://github.com/openrelayxyz/ethercattle-deployment)

**SolidRPC** — _EVM JSON-RPC 基础设施，提供全节点、归档节点和无需密钥的公共访问。_

- [solidrpc.io](https://solidrpc.io/)
- [文档](https://solidrpc.io/docs)
- [GitHub](https://github.com/SolidRPC)

**Zmok** — _以速度见长的以太坊节点，提供 JSON-RPC/WebSockets API。_

- [zmok.io](https://zmok.io/)
- [GitHub](https://github.com/zmok-io)
- [文档](https://docs.zmok.io/)
- [Discord](https://discord.gg/fAHeh3ka6s)

### 开发工具 {#development-tools}

**eth.zig** — _以太坊的 Zig 库，支持编译时 ABI（应用二进制接口）编码和合约绑定。_

- [GitHub](https://github.com/StrobeLabs/eth.zig)
- [文档](https://ethzig.org)
- [示例](https://github.com/StrobeLabs/eth.zig/tree/main/examples)

**ethers-kt** — _面向 EVM 区块链的异步、高性能 Kotlin/Java/Android 库。_

- [GitHub](https://github.com/Kr1ptal/ethers-kt)
- [示例](https://github.com/Kr1ptal/ethers-kt/tree/master/examples)
- [Discord](https://discord.gg/rx35NzQGSb)

**Nethereum** — _区块链的开源 .NET 集成库。_

- [GitHub](https://github.com/Nethereum/Nethereum)
- [文档](https://docs.nethereum.com/docs/getting-started/welcome/)
- [Discord](https://discord.com/invite/jQPrR58FxX)

**Python 工具** — _用 Python 与以太坊交互的各种库。_

- [py.ethereum.org](https://snakecharmers.ethereum.org/)
- [web3.py GitHub](https://github.com/ethereum/web3.py)
- [web3.py 聊天](https://gitter.im/ethereum/web3.py)

**Tatum** — _一站式区块链开发平台。_

- [Tatum](https://tatum.io/)
- [GitHub](https://github.com/tatumio/)
- [文档](https://docs.tatum.io/)
- [Discord](https://discord.gg/EDmW3kjTC9)

**web3j** — _以太坊的 Java/Android/Kotlin/Scala 集成库。_

- [GitHub](https://github.com/web3j/web3j)
- [文档](https://docs.web3j.io/)
- [Gitter](https://gitter.im/web3j/web3j)

### 区块链服务 {#blockchain-services}

**BlockCypher** — _以太坊 Web API。_

- [blockcypher.com](https://www.blockcypher.com/)
- [文档](https://www.blockcypher.com/dev/ethereum/)

**Chainbase** — _以太坊的一站式 Web3 数据基础设施。_

- [chainbase.com](https://chainbase.com/)
- [文档](https://docs.chainbase.com/)
- [Discord](https://discord.gg/Wx6qpqz4AF)

**Chainstack** — _弹性、专用的以太坊节点即服务。_

- [chainstack.com](https://chainstack.com)
- [文档](https://docs.chainstack.com/)
- [以太坊 API 参考](https://docs.chainstack.com/reference/ethereum-getting-started)

**Coinbase Cloud Node** — _区块链基础设施 API。_

- [Coinbase Cloud Node](https://www.coinbase.com/developer-platform)
- [文档](https://docs.cdp.coinbase.com/)

**DataHub（Figment 出品）** — _支持以太坊主网和测试网的 Web3 API 服务。_

- [DataHub](https://www.figment.io/)
- [文档](https://docs.figment.io/)

**Moralis** — _企业级 EVM API 提供商。_

- [moralis.io](https://moralis.io)
- [文档](https://docs.moralis.io/)
- [GitHub](https://github.com/MoralisWeb3)
- [Discord](https://moralis.io/joindiscord/)
- [论坛](https://forum.moralis.io/)

**NFTPort** — _以太坊数据和 NFT 铸造 API。_

- [nftport.xyz](https://www.nftport.xyz/)
- [文档](https://docs.nftport.xyz/)
- [GitHub](https://github.com/nftport/)
- [Discord](https://discord.com/invite/K8nNrEgqhE)

**Tokenview** — _通用的多链区块链 API 平台。_

- [services.tokenview.io](https://services.tokenview.io/)
- [文档](https://services.tokenview.io/docs?type=api)
- [GitHub](https://github.com/Tokenview)

**Watchdata** — _简单可靠的以太坊区块链 API 访问。_

- [Watchdata](https://watchdata.io/)
- [文档](https://docs.watchdata.io/)
- [Discord](https://discord.com/invite/TZRJbZ6bdn)

**Codex** — _覆盖数十条链的实时区块链数据 API。_

- [codex.io](https://www.codex.io/)
- [文档](https://docs.codex.io)
- [浏览器](https://docs.codex.io/explore)
- [GitHub](https://github.com/Codex-Data)
- [Discord](https://discord.com/invite/mFpUhT3vAq)

**Covalent** — _支持 200 多条链的区块链数据 API。_

- [covalenthq.com](https://www.covalenthq.com/)
- [文档](https://www.covalenthq.com/docs/api/)
- [GitHub](https://github.com/covalenthq)
- [Discord](https://www.covalenthq.com/discord/)

## 延伸阅读 {#further-reading}

_知道对你有帮助的社区资源？欢迎编辑本页补充！_

## 相关主题 {#related-topics}

- [节点和客户端](../基础主题/节点和客户端/节点和客户端.md)
- [开发框架](../以太坊技术栈/开发框架.md)

## 相关教程 {#related-tutorials}

- [设置 Web3.js 以在 JavaScript 中使用以太坊区块链](https://ethereum.org/zh/developers/tutorials/set-up-web3js-to-use-ethereum-in-javascript/) _——在项目中设置 Web3.js 的步骤。_
- [从 JavaScript 调用智能合约](https://ethereum.org/zh/developers/tutorials/calling-a-smart-contract-from-javascript/) _——以 DAI 代币为例，学习用 JavaScript 调用合约函数。_
