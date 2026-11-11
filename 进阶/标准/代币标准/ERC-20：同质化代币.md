---
title: "ERC-20 代币标准"
description: "了解 ERC-20：以太坊上的同质化代币标准，让代币应用之间可以互操作。"
lang: zh
---

> **本文要点**
> - ERC-20 是同质化代币的标准接口：每个代币在类型和价值上完全相同、可以互换
> - 标准规定了 9 个方法和 2 个事件，合约实现了它们就是 ERC-20 代币合约
> - 统一接口让任何工具都能轻松查询和交互任意 ERC-20 代币，文中附 Web3.py 示例
> - 已知缺陷：向不支持代币的合约转账会导致代币永久丢失，文中给出缓解方案

## 简介 {#introduction}

**什么是代币？**

代币几乎可以代表[以太坊](https://ethereum.org/zh/)上的任何东西：

- 在线平台中的信誉积分
- 游戏中角色的技能
- 金融资产，如公司股份
- 法定货币，如美元
- 一盎司黄金
- 等等

要让如此多样的资产在生态中顺畅流通，需要一套统一的标准，这就是 ERC-20。它让开发者构建的代币应用能与其他产品和服务互操作，也用于为[以太币](https://ethereum.org/zh/glossary/#ether)提供附加功能。

**什么是 ERC-20？**

ERC-20 定义了同质化代币（fungible token）的标准。同质化意味着每个代币在类型和价值上完全相同：1 个代币现在和将来都等于任何其他 1 个代币，就像 ETH 一样。

## 前提条件 {#prerequisites}

先了解[账户](../../../基础主题/账户.md)、[智能合约](../../../以太坊技术栈/智能合约/智能合约.md)和[代币标准](代币标准.md)。

## 正文 {#body}

ERC-20（Ethereum Request for Comments 20，以太坊征求意见稿 20）由 Fabian Vogelsteller 于 2015 年 11 月提出，规定了如何在智能合约中实现代币的 API。

ERC-20 提供的功能包括：

- 把代币从一个账户转到另一个账户
- 查询某个账户的代币余额
- 查询代币的总供应量
- 授权第三方账户动用某账户中一定数量的代币

智能合约只要实现了下面的方法和事件，就是 ERC-20 代币合约；部署之后，它负责记录和管理这种代币在以太坊上的流通。

以下摘自 [EIP-20](https://eips.ethereum.org/EIPS/eip-20)：

### 方法 {#methods}

```solidity
function name() public view returns (string)
function symbol() public view returns (string)
function decimals() public view returns (uint8)
function totalSupply() public view returns (uint256)
function balanceOf(address _owner) public view returns (uint256 balance)
function transfer(address _to, uint256 _value) public returns (bool success)
function transferFrom(address _from, address _to, uint256 _value) public returns (bool success)
function approve(address _spender, uint256 _value) public returns (bool success)
function allowance(address _owner, address _spender) public view returns (uint256 remaining)
```

### 事件 {#events}

```solidity
event Transfer(address indexed _from, address indexed _to, uint256 _value)
event Approval(address indexed _owner, address indexed _spender, uint256 _value)
```

### 示例 {#web3py-example}

统一接口的价值在于：检查以太坊上任何 ERC-20 代币合约都非常简单。只需要合约的应用二进制接口（ABI），就能与任意 ERC-20 代币交互。下面的示例使用一份简化 ABI，把门槛降到最低。

#### Web3.py 示例 {#web3py-example-2}

先安装 [Web3.py](https://web3py.readthedocs.io/en/stable/quickstart.html#installation) Python 库：

```
pip install web3
```

```python
from web3 import Web3


w3 = Web3(Web3.HTTPProvider("https://cloudflare-eth.com"))

dai_token_addr = "0x6B175474E89094C44Da98b954EedeAC495271d0F"     # DAI
weth_token_addr = "0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2"    # 包装以太币 (WETH)

acc_address = "0xA478c2975Ab1Ea89e8196811F51A7B7Ade33eB11"        # Uniswap V2: DAI 2

# 这是一个 ERC-20 代币合约的简化 ABI（应用二进制接口）。
# 它只暴露以下方法：balanceOf(address)、decimals()、symbol() 和 totalSupply()
simplified_abi = [
    {
        'inputs': [{'internalType': 'address', 'name': 'account', 'type': 'address'}],
        'name': 'balanceOf',
        'outputs': [{'internalType': 'uint256', 'name': '', 'type': 'uint256'}],
        'stateMutability': 'view', 'type': 'function', 'constant': True
    },
    {
        'inputs': [],
        'name': 'decimals',
        'outputs': [{'internalType': 'uint8', 'name': '', 'type': 'uint8'}],
        'stateMutability': 'view', 'type': 'function', 'constant': True
    },
    {
        'inputs': [],
        'name': 'symbol',
        'outputs': [{'internalType': 'string', 'name': '', 'type': 'string'}],
        'stateMutability': 'view', 'type': 'function', 'constant': True
    },
    {
        'inputs': [],
        'name': 'totalSupply',
        'outputs': [{'internalType': 'uint256', 'name': '', 'type': 'uint256'}],
        'stateMutability': 'view', 'type': 'function', 'constant': True
    }
]

dai_contract = w3.eth.contract(address=w3.to_checksum_address(dai_token_addr), abi=simplified_abi)
symbol = dai_contract.functions.symbol().call()
decimals = dai_contract.functions.decimals().call()
totalSupply = dai_contract.functions.totalSupply().call() / 10**decimals
addr_balance = dai_contract.functions.balanceOf(acc_address).call() / 10**decimals

#  DAI
print("===== %s =====" % symbol)
print("Total Supply:", totalSupply)
print("Addr Balance:", addr_balance)

weth_contract = w3.eth.contract(address=w3.to_checksum_address(weth_token_addr), abi=simplified_abi)
symbol = weth_contract.functions.symbol().call()
decimals = weth_contract.functions.decimals().call()
totalSupply = weth_contract.functions.totalSupply().call() / 10**decimals
addr_balance = weth_contract.functions.balanceOf(acc_address).call() / 10**decimals

#  WETH
print("===== %s =====" % symbol)
print("Total Supply:", totalSupply)
print("Addr Balance:", addr_balance)
```

## 已知问题 {#erc20-issues}

### ERC-20 代币接收问题 {#reception-issue}

**截至 2024 年 6 月 20 日，至少有 83,656,418 美元的 ERC-20 代币因这个问题丢失。纯 ERC-20 实现很容易踩坑，除非在标准之上增加下面列出的额外限制。**

把 ERC-20 代币转给一个没有设计代币处理逻辑的智能合约，代币可能永久丢失。原因是接收合约无法识别或响应转入的代币，而 ERC-20 标准也没有任何机制通知接收合约「有代币进来了」。具体表现为三点：

1. **转账机制**：ERC-20 用 `transfer` 或 `transferFrom` 转账。用户把代币转到合约地址时，无论接收合约是否准备处理代币，转账都会执行。
2. **缺乏通知**：接收合约不会收到任何通知或回调。如果它没有处理代币的机制（如回退函数或专门的接收函数），代币就卡死在合约地址里。
3. **没有内置处理机制**：ERC-20 标准不强制接收合约实现任何函数，许多合约因此无法管理转入的代币。

**可能的解决方案**

这个问题无法在 ERC-20 框架内彻底杜绝，但可以显著降低用户丢币的概率：

- 最常见的事故是用户把代币转到代币合约自身的地址（例如把 USDT 存进 USDT 合约地址）。建议在 `transfer(..)` 实现中加入 `require(_to != address(this));` 检查，让这类转账直接回退。
- `transfer(..)` 本来就不是为「把代币存入合约」设计的，存币应该走 `approve(..) & transferFrom(..)` 模式。可以限制 `transfer(..)` 禁止向任何合约存币，但这会破坏一些假设可以用 `transfer(..)` 存币的合约（例如 Uniswap 流动性池）的兼容性。
- 永远假设 ERC-20 代币可能进入你的合约，哪怕它本不该接收代币——接收方无法阻止或拒绝意外存入。建议实现一个提取意外存入代币的函数。
- 考虑使用替代代币标准。

针对这个问题已经出现了一些替代标准，例如 [ERC-223](https://ethereum.org/zh/developers/docs/standards/tokens/erc-223) 和 [ERC-1363](https://ethereum.org/zh/developers/docs/standards/tokens/erc-1363)。

## 延伸阅读 {#further-reading}

- [EIP-20：ERC-20 代币标准](https://eips.ethereum.org/EIPS/eip-20)
- [OpenZeppelin - 代币](https://docs.openzeppelin.com/contracts/3.x/tokens#ERC20)
- [OpenZeppelin - ERC-20 实现](https://github.com/OpenZeppelin/openzeppelin-contracts/blob/master/contracts/token/ERC20/ERC20.sol)
- [Alchemy - Solidity ERC-20 代币指南](https://www.alchemy.com/overviews/erc20-solidity)

## 其他同质化代币标准 {#fungible-token-standards}

- [ERC-223](https://ethereum.org/zh/developers/docs/standards/tokens/erc-223)
- [ERC-1363](https://ethereum.org/zh/developers/docs/standards/tokens/erc-1363)
- [ERC-777](https://ethereum.org/zh/developers/docs/standards/tokens/erc-777)
- [ERC-4626 - 代币化金库](https://ethereum.org/zh/developers/docs/standards/tokens/erc-4626)
- [ERC-7540 - 异步代币化金库](https://ethereum.org/zh/developers/docs/standards/tokens/erc-7540)

## 教程：在以太坊上使用 ERC-20 进行构建 {#tutorials}

- [ERC-20 合约演练](https://ethereum.org/zh/developers/tutorials/erc20-annotated-code/) _– OpenZeppelin ERC-20 合约实现的逐行注释演练。_
- [带有安全护栏的 ERC-20](https://ethereum.org/zh/developers/tutorials/erc20-with-safety-rails/) _– 如何为 ERC-20 代币添加安全防护，帮助用户避免常见错误。_
- [使用 Ethers.js 发送代币](https://ethereum.org/zh/developers/tutorials/send-token-ethersjs/) _– 使用 Ethers.js 转账 ERC-20 代币的入门指南。_
- [诈骗代币使用的一些伎俩以及如何检测它们](https://ethereum.org/zh/developers/tutorials/scam-token-tricks/) _– 深入剖析诈骗 ERC-20 代币的套路及识别方法。_
