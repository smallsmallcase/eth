---
title: "JavaScript API 库"
description: "介绍能让你从应用程序与以太坊区块链交互的 JavaScript 客户端库。"
lang: zh
---

> **本文要点**
> - 应用要读写以太坊，必须连接一个以太坊节点；所有客户端都实现了统一的 JSON-RPC 接口
> - JavaScript 库把底层 JSON-RPC 请求封装成直观的单行调用，大幅降低开发成本
> - 库的核心能力：连接节点读数据、钱包与签名、调用智能合约、单位换算等实用函数
> - Web3.js 已于 2025 年 3 月归档，新项目建议选 Ethers.js 或 Viem

Web 应用要与以太坊区块链交互——读取链上数据、向网络发送交易——就必须连接一个以太坊节点。

每个以太坊客户端都实现了 [JSON-RPC](JSON-RPC.md) 规范，因此应用可以依赖一组统一的[方法](JSON-RPC.md#json-rpc-methods)，不必关心背后是哪种客户端实现。

用原生 JavaScript 也能直接发 JSON-RPC 请求，但生态中有不少便利的库，把底层请求封装成直观的单行调用，让这件事轻松得多。

注意：自[合并](https://ethereum.org/zh/roadmap/merge/)之后，运行一个节点需要两款相互配合的软件——执行客户端和共识客户端，请确保两者都在运行。如果节点不在本机（例如跑在 AWS 实例上），记得把教程中的 IP 地址换成实际地址。详见[运行节点](../基础主题/节点和客户端/运行节点.md)页面。

## 前提条件 {#prerequisites}

熟悉 JavaScript，并了解[以太坊技术栈](../以太坊技术栈/技术栈简介.md)和[以太坊客户端](../基础主题/节点和客户端/节点和客户端.md)的基本概念。

## 为什么要使用库？ {#why-use-a-library}

这些库封装了与节点直接交互的复杂细节，还提供各种实用函数（比如 ETH 与 gwei 之间的换算）。你不必在客户端的细节上花时间，可以专注应用本身的功能。

## 库的功能 {#library-features}

### 连接到以太坊节点 {#connect-to-ethereum-nodes}

通过提供者（provider），这些库让你连接以太坊并读取链上数据。provider 的后端可以是 JSON-RPC 节点，也可以是 Infura、Etherscan、Alchemy 或 MetaMask 等服务。

> **警告**：Web3.js 已于 2025 年 3 月 4 日归档，[阅读公告](https://blog.chainsafe.io/web3-js-sunset/)。新项目请考虑 [Ethers.js](https://ethers.org) 或 [Viem](https://viem.sh) 等替代库。

**Ethers 示例**

```js
// BrowserProvider 包装了一个标准的 Web3 提供者，也就是
// MetaMask 作为 window.ethereum 注入到每个页面的对象
const provider = new ethers.BrowserProvider(window.ethereum)

// MetaMask 插件还允许对交易签名，
// 用于发送 ETH、支付费用、改变链上状态。
// 为此需要一个账户签名者（signer）...
const signer = provider.getSigner()
```

**Web3.js 示例**

```js
var web3 = new Web3("http://localhost:8545")
// 或者
var web3 = new Web3(new Web3.providers.HttpProvider("http://localhost:8545"))

// 更改提供者
web3.setProvider("ws://localhost:8546")
// 或者
web3.setProvider(new Web3.providers.WebsocketProvider("ws://localhost:8546"))

// 在 node.js 中使用 IPC 提供者
var net = require("net")
var web3 = new Web3("/Users/myuser/Library/Ethereum/geth.ipc", net) // mac os 路径
// or
var web3 = new Web3(
  new Web3.providers.IpcProvider("/Users/myuser/Library/Ethereum/geth.ipc", net)
) // mac os 路径
// 在 windows 上路径是："\\\\.\\pipe\\geth.ipc"
// 在 linux 上路径是："/users/myuser/.ethereum/geth.ipc"
```

连接建立后，你就可以查询：

- 区块号
- Gas 估算
- 智能合约事件
- 网络 ID
- 等等

### 钱包功能 {#wallet-functionality}

这些库提供创建钱包、管理密钥和签署交易的功能。下面是 Ethers 的示例：

```js
// 从助记词创建一个钱包实例...
mnemonic =
  "announce room limb pattern dry unit scale effort smooth jazz weasel alcohol"
walletMnemonic = Wallet.fromPhrase(mnemonic)

// ...或者从私钥创建
walletPrivateKey = new Wallet(walletMnemonic.privateKey)

walletMnemonic.address === walletPrivateKey.address
// true

// 根据 Signer API，地址作为一个 Promise 返回
walletMnemonic.getAddress()
// { Promise: '0x71CB05EE1b1F506fF321Da3dac38f25c0c9ce6E1' }

// 钱包地址也可以同步获取
walletMnemonic.address
// '0x71CB05EE1b1F506fF321Da3dac38f25c0c9ce6E1'

// 内部密码学组件
walletMnemonic.privateKey
// '0x1da6847600b0ee25e9ad9a52abbd786dd2502fa4005dd5af9310b7cc7a3b25db'
walletMnemonic.publicKey
// '0x04b9e72dfd423bcf95b3801ac93f4392be5ff22143f9980eb78b3a860c4843bfd04829ae61cdba4b3b1978ac5fc64f5cc2f4350e35a108a9c9a92a81200a60cd64'

// 钱包助记词
walletMnemonic.mnemonic
// {
//   locale: 'en',
//   path: 'm/44\'/60\'/0\'/0/0',
//   phrase: 'announce room limb pattern dry unit scale effort smooth jazz weasel alcohol'
// }

// 注意：使用私钥创建的钱包没有
//       助记词（派生过程阻止了这一点）
walletPrivateKey.mnemonic
// null

// 签名消息
walletMnemonic.signMessage("Hello World")
// { Promise: '0x14280e5885a19f60e536de50097e96e3738c7acae4e9e62d67272d794b8127d31c03d9cd59781d4ee31fb4e1b893bd9b020ec67dfa65cfb51e2bdadbb1de26d91c' }

tx = {
  to: "0x8ba1f109551bD432803012645Ac136ddd64DBA72",
  value: utils.parseEther("1.0"),
}

// 签名交易
walletMnemonic.signTransaction(tx)
// { Promise: '0xf865808080948ba1f109551bd432803012645ac136ddd64dba72880de0b6b3a7640000801ca0918e294306d177ab7bd664f5e141436563854ebe0a3e523b9690b4922bbb52b8a01181612cec9c431c4257a79b8c9f0c980a2c49bb5a0e6ac52949163eeb565dfc' }

// connect 方法返回一个新的
// 连接到提供者的钱包实例
wallet = walletMnemonic.connect(provider)

// 查询网络
wallet.getBalance()
// { Promise: { BigNumber: "42" } }
wallet.getTransactionCount()
// { Promise: 0 }

// 发送以太币
wallet.sendTransaction(tx)
```

[阅读完整文档](https://docs.ethers.io/v5/api/signer/#Wallet)

设置完成后，你就可以：

- 创建账户
- 发送交易
- 签署交易
- 等等

### 与智能合约函数交互 {#interact-with-smart-contract-functions}

JavaScript 客户端库通过读取合约编译产物中的应用二进制接口（ABI），让应用能够调用智能合约的函数。

ABI 本质上是一份 JSON 格式的「合约说明书」，描述了合约有哪些函数、参数和事件。有了它，你就能像操作普通 JavaScript 对象一样操作合约。

例如下面这个 Solidity 合约：

```solidity
contract Test {
    uint a;
    address d = 0x12345678901234567890123456789012;

    constructor(uint testInt)  { a = testInt;}

    event Event(uint indexed b, bytes32 c);

    event Event2(uint indexed b, bytes32 c);

    function foo(uint b, bytes32 c) returns(address) {
        Event(b, c);
        return d;
    }
}
```

会生成这样的 ABI JSON：

```json
[{
    "type":"constructor",
    "payable":false,
    "stateMutability":"nonpayable"
    "inputs":[{"name":"testInt","type":"uint256"}],
  },{
    "type":"function",
    "name":"foo",
    "constant":false,
    "payable":false,
    "stateMutability":"nonpayable",
    "inputs":[{"name":"b","type":"uint256"}, {"name":"c","type":"bytes32"}],
    "outputs":[{"name":"","type":"address"}]
  },{
    "type":"event",
    "name":"Event",
    "inputs":[{"indexed":true,"name":"b","type":"uint256"}, {"indexed":false,"name":"c","type":"bytes32"}],
    "anonymous":false
  },{
    "type":"event",
    "name":"Event2",
    "inputs":[{"indexed":true,"name":"b","type":"uint256"},{"indexed":false,"name":"c","type":"bytes32"}],
    "anonymous":false
}]
```

这意味着你可以：

- 向智能合约发送交易、执行它的方法
- 估算方法在以太坊虚拟机（EVM）中执行所需的 Gas（执行操作所需的燃料费）
- 部署合约
- 等等

### 实用函数 {#utility-functions}

实用函数提供各种便捷操作，让以太坊开发更顺手。

最典型的是单位换算：链上金额默认以 wei 为单位，1 ETH = 10^18 wei，直接处理这么大的数字很痛苦。`web3.utils.toWei` 可以帮你把 ETH 换算成 wei，反向换算也有对应函数。

在 Ethers 中是这样用的：

```js
// 获取账户余额（通过地址或 ENS 名称）
balance = await provider.getBalance("ethers.eth")
// { BigNumber: "2337132817842795605" }

// 通常你需要为用户格式化输出
// 他们更喜欢看到以 ETH 计价的值（而不是 wei）
ethers.utils.formatEther(balance)
// '2.337132817842795605'
```

- [Web3.js 实用函数](https://docs.web3js.org/api/web3-utils)
- [Ethers 实用函数](https://docs.ethers.org/v6/api/utils/)

## 可用库 {#available-libraries}

**Web3.js** — _以太坊 JavaScript API。_（已归档，见上方警告）

- [文档](https://docs.web3js.org)
- [GitHub](https://github.com/ethereum/web3.js)

**Ethers.js** — _用 JavaScript 和 TypeScript 编写的完整以太坊钱包实现和实用工具。_

- [Ethers.js 首页](https://ethers.org/)
- [文档](https://docs.ethers.io)
- [GitHub](https://github.com/ethers-io/ethers.js)

**The Graph** — _索引以太坊和 IPFS 数据、并支持用 GraphQL 查询的协议。_

- [The Graph](https://thegraph.com)
- [Graph 浏览器](https://thegraph.com/explorer)
- [文档](https://thegraph.com/docs)
- [GitHub](https://github.com/graphprotocol)
- [Discord](https://thegraph.com/discord)

**Alchemy SDK** — _Ethers.js 的封装，附带增强 API。_

- [文档](https://www.alchemy.com/docs)
- [GitHub](https://github.com/alchemyplatform/alchemy-sdk-js)

**Viem** — _以太坊的 TypeScript 接口。_

- [文档](https://viem.sh)
- [GitHub](https://github.com/wagmi-dev/viem)

**Wagmi** — _基于 Viem 构建的以太坊 React Hooks 库。_

- [文档](https://wagmi.sh)
- [GitHub](https://github.com/wevm/wagmi)

**RainbowKit** — _基于 Wagmi 和 Viem 构建的 React 库，为去中心化应用（dapp）提供钱包连接功能。_

- [文档](https://www.rainbowkit.com)
- [GitHub](https://github.com/rainbow-me/rainbowkit)

**Codex** — _覆盖数十条链的实时区块链数据 API。_

- [文档](https://docs.codex.io)
- [浏览器](https://docs.codex.io/explore)
- [GitHub](https://github.com/Codex-Data)
- [Discord](https://discord.com/invite/mFpUhT3vAq)

**Drift** — _内置缓存、Hooks 和测试模拟的 TypeScript 元库。_

- [文档](https://ryangoree.github.io/drift/)
- [GitHub](https://github.com/ryangoree/drift/)

## 延伸阅读 {#further-reading}

_知道对你有帮助的社区资源？欢迎编辑本页补充！_

## 相关主题 {#related-topics}

- [节点和客户端](../基础主题/节点和客户端/节点和客户端.md)
- [开发框架](../以太坊技术栈/开发框架.md)

## 相关教程 {#related-tutorials}

- [设置 Web3.js 以在 JavaScript 中使用以太坊区块链](https://ethereum.org/zh/developers/tutorials/set-up-web3js-to-use-ethereum-in-javascript/) _——在项目中设置 Web3.js 的步骤。_
- [从 JavaScript 调用智能合约](https://ethereum.org/zh/developers/tutorials/calling-a-smart-contract-from-javascript/) _——以 DAI 代币为例，学习用 JavaScript 调用合约函数。_
- [使用 Web3 和 Alchemy 发送交易](https://ethereum.org/zh/developers/tutorials/sending-transactions-using-web3-and-alchemy/) _——从后端发送交易的分步演练。_

## 教程：以太坊上的 JavaScript API 和 WebSocket {#tutorials}

- [使用 WebSocket](https://ethereum.org/zh/developers/tutorials/using-websockets/) _——如何将 WebSocket 与 Alchemy 结合使用，订阅以太坊事件并发起实时 JSON-RPC 请求。_
