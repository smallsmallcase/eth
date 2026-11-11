---
title: "去中心化应用 (dapp) 技术简介"
description: "什么是去中心化应用（dapp）：智能合约加前端的组合、相对传统应用的优势与代价，以及常用开发工具。"
lang: zh
---

> **本文要点**
> - dapp = 部署在去中心化网络上的智能合约（后端）+ 用户界面（前端）
> - 优势：零停机、抗审查、数据不可篡改、无需信任中心化机构
> - 代价：难维护、性能开销大、网络拥堵、用户体验门槛高
> - 合约一旦部署无法修改，设计和测试必须格外仔细

去中心化应用（dapp）是构建在去中心化网络上的应用，由[智能合约](../以太坊技术栈/智能合约/智能合约.md)和前端用户界面组合而成。在[以太坊](https://ethereum.org/zh/)上，智能合约公开透明，就像开放的 API——你的 dapp 甚至可以直接调用别人写好的合约。

## 前提条件 {#prerequisites}

先了解[区块链基础知识](以太坊简介.md)，特别是以太坊网络及其去中心化特性。

## 去中心化应用 (dapp) 的定义 {#definition-of-a-dapp}

dapp 的后端代码运行在去中心化的点对点网络上；传统应用的后端则运行在中心化服务器上。

前端和传统应用一样，可以用任何语言编写，负责调用后端；前端页面还可以托管在 [IPFS](https://ipfs.io/) 这类去中心化存储上。

dapp 有四个关键特性：

- **去中心化**：运行在以太坊这个开放的公共去中心化平台上，任何个人或团体都无法控制它。
- **确定性**：无论在什么环境下执行，都完成相同的功能。
- **图灵完备**：只要资源足够，可以执行任何操作。
- **隔离性**：代码在以太坊虚拟机（EVM）这个虚拟环境中执行，合约有漏洞也不会妨碍区块链网络的正常运行。

### 关于智能合约 {#on-smart-contracts}

理解 dapp 先要理解它的后端——智能合约，详见[智能合约](../以太坊技术栈/智能合约/智能合约.md)章节。

智能合约是存在于以太坊区块链上、严格按代码逻辑运行的程序，一旦部署到网络就无法更改。dapp 之所以去中心化，正是因为它由写入合约的逻辑控制，而不是由某个人或公司控制。这也意味着你必须非常仔细地设计合约，并做彻底的测试。

## 去中心化应用 (dapp) 开发的优势 {#benefits-of-dapp-development}

- **零停机**：合约部署上链后，整个网络随时能为想交互的客户端提供服务，恶意者无法针对单个 dapp 发起拒绝服务攻击。
- **隐私**：部署或使用 dapp 都不需要提供真实世界的身份。
- **抗审查**：没有任何单一实体能阻止用户提交交易、部署 dapp 或从区块链读取数据。
- **完整的数据完整性**：借助密码学原语，链上数据不可篡改、无可争议，已公开的交易和其他数据无法伪造。
- **无需信任的计算/可验证的行为**：合约可以被分析，保证以可预测的方式执行，不需要信任中心化机构。传统模型做不到这一点——用网上银行时，你只能相信金融机构不滥用你的财务数据、不篡改记录、不被黑客攻破。

## 去中心化应用 (dapp) 开发的缺点 {#drawbacks-of-dapp-development}

- **维护难**：链上代码和数据难以修改。即使发现旧版本的 bug 或安全漏洞，开发者也很难更新 dapp 及其存储的底层数据。
- **性能开销大**：为了达到以太坊追求的安全、完整、透明和可靠，每个节点都要执行并存储每笔交易，权益证明（PoS）共识本身也需要时间，扩容非常困难。
- **网络拥堵**：一个 dapp 占用过多计算资源，整个网络都会堵。目前网络每秒只能处理约 10–15 笔交易，发送速度超过这个值，未确认交易池就会迅速膨胀。
- **用户体验门槛高**：普通用户要配齐一套能以真正安全的方式与区块链交互的工具，往往过于困难。
- **变相中心化**：为了对用户和开发者友好，建在以太坊基础层之上的方案可能看起来仍像中心化服务——在服务器端存储私钥或敏感信息、用中心化服务器托管前端、把关键业务逻辑放在中心化服务器上运行后再写入区块链。中心化会抵消区块链相对传统模型的许多乃至全部优势。

## 更喜欢通过视频学习？ {#visual-learner}

[▶ 视频：什么是 dapp？（district0x Network）](https://www.youtube.com/watch?v=F50OrwV6Uk8)

## 创建去中心化应用 (dapp) 的工具 {#dapp-tools}

**Scaffold-ETH 2** _– 自带可适配你智能合约的前端，快速试验 Solidity。_

- [GitHub](https://github.com/scaffold-eth/scaffold-eth-2)
- [示例 dapp](https://punkwallet.io/)

**Create Eth App** _– 一条命令创建以太坊驱动的应用。_

- [GitHub](https://github.com/paulrberg/create-eth-app)

**One Click Dapp** _– 从 [ABI](https://ethereum.org/zh/glossary/#abi) 自动生成 dapp 前端的自由开源软件（FOSS）。_

- [oneclickdapp.com](https://oneclickdapp.com)
- [GitHub](https://github.com/oneclickdapp/oneclickdapp-v1)

**Etherflow** _– 供开发者测试节点、在浏览器里编写和调试 RPC 调用的自由开源工具。_

- [etherflow.quiknode.io](https://etherflow.quiknode.io/)
- [GitHub](https://github.com/abunsen/etherflow)

**thirdweb** _– 覆盖多语言的 Web3 SDK、智能合约、工具和基础设施。_

- [主页](https://thirdweb.com/)
- [文档](https://portal.thirdweb.com/)
- [GitHub](https://github.com/thirdweb-dev/)

**Crossmint** _– 企业级 Web3 开发平台：部署智能合约、支持信用卡和跨链支付，用 API 创建、分发、出售、存储和编辑 NFT。_

- [crossmint.com](https://www.crossmint.com)
- [文档](https://docs.crossmint.com)
- [Discord](https://discord.com/invite/crossmint)

## 延伸阅读 {#further-reading}

- [探索去中心化应用 (dapp)](https://ethereum.org/zh/apps)
- [Web 3.0 应用程序的架构](https://www.preethikasireddy.com/post/the-architecture-of-a-web-3-0-application) – _Preethi Kasireddy_
- [2021 年去中心化应用指南](https://limechain.tech/blog/what-are-dapps-the-2021-guide/) – _LimeChain_
- [什么是去中心化应用？](https://www.gemini.com/cryptopedia/decentralized-applications-defi-dapps) – _Gemini_
- [热门 dapp](https://www.alchemy.com/dapps) – _Alchemy_

_知道对你有帮助的社区资源？欢迎编辑本页面补充！_

## 相关主题 {#related-topics}

- [以太坊技术栈简介](../以太坊技术栈/技术栈简介.md)
- [开发框架](../以太坊技术栈/开发框架.md)

## 教程：在以太坊上构建应用程序和前端 {#tutorials}

- [Uniswap v2 合约详解](https://ethereum.org/zh/developers/tutorials/uniswap-v2-annotated-code/) _– 逐行注解 Uniswap v2 核心合约，讲清自动做市商（AMM）的工作原理。_
- [为你的合约构建用户界面](https://ethereum.org/zh/developers/tutorials/creating-a-wagmi-ui-for-your-contract/) _– 用 React + Wagmi 构建连接智能合约的现代前端。_
- [面向初学者的 Hello World 智能合约 – 全栈](https://ethereum.org/zh/developers/tutorials/hello-world-smart-contract-fullstack/) _– 端到端教程：编写、部署一个简单合约，并为它构建前端。_
- [Web3 应用程序的服务器组件和代理](https://ethereum.org/zh/developers/tutorials/server-components/) _– 编写监听区块链事件并以交易响应的 TypeScript 服务器组件。_
- [用于去中心化用户界面的 IPFS](https://ethereum.org/zh/developers/tutorials/ipfs-decentralized-ui/) _– 把 dapp 前端托管到 IPFS，实现抗审查。_