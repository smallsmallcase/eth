---
title: "ERC-20 代币标准"
description: "了解 ERC-20：以太坊上的同质化代币标准。含 Transfer 事件的链上字节格式、Go/Web3.py 示例，以及 USDT 等非标准实现的实测坑。"
lang: zh
---

> **本文要点**
> - ERC-20 是同质化代币的标准接口：9 个方法 + 2 个事件，合约实现了它们就是 ERC-20 代币
> - **稳定币就是一个 ERC-20 合约**：USDC、USDT、DAI 都是，所以这篇是支付方向的核心
> - §4 讲 `Transfer` 事件在链上的**字节级格式**——`eth_getLogs` 返回的就是它，索引器要解码的就是它，upstream 原文完全没讲
> - 三个实测到的坑：**`decimals` 不一定是 18**（USDC/USDT 是 6，DAI 是 18）；**USDT 的 `transfer` 返回 0 字节**（非标准，严格 ABI 解码会失败）；**USDC 是可升级代理合约**，但用的是非 EIP-1967 槽位
> - 已知缺陷：向不支持代币的合约转账会导致代币永久丢失，截至 2024-06-20 至少 8,365 万美元因此丢失

**按你要做的事直接跳**

| 你要做的事 | 去 |
| --- | --- |
| 理解 ERC-20 是什么、为什么需要标准 | [§1](#introduction) |
| 查 9 个方法和 2 个事件的签名 | [§3](#body) |
| **解码 `eth_getLogs` 返回的 Transfer 日志** | [§4](<#Transfer 事件在链上长什么样>) |
| 区分铸造、燃烧、普通转账 | [§4.3](<#4.3 铸造和燃烧不是独立事件>) |
| 用代码读一个真实代币 | [§5](#web3py-example) |
| 避开非标准实现的坑 | [§6](<#非标准 ERC-20（实测）>) |
| 理解"代币转进合约就丢了"这个事故 | [§7](#erc20-issues) |

---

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

> [!IMPORTANT]
> **对你的目标岗位，这篇是必读而不是选读。** 稳定币就是 ERC-20：USDC、USDT、DAI、PYUSD 全都是。你要做的储备金对账、出入金流水对账，数据源全部是 ERC-20 的 `Transfer` 事件。理解了 §4 的字节格式，你就理解了[《Web3 职业规划》](<../../../Web3 职业规划.md>)里 S1–S5 那条索引器/对账主线的全部数据来源。

## 前提条件 {#prerequisites}

先了解[账户](../../../基础主题/账户.md)、[智能合约](../../../以太坊技术栈/智能合约/智能合约.md)和[代币标准](代币标准.md)。

要读懂 §4 的字节格式，还需要 [JSON-RPC](<../../../以太坊客户端 API/JSON-RPC.md>) 里 `eth_getLogs` 和日志（log）的基本概念——尤其是 `topics` 和 `data` 的区别。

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

按读/写分类，这 9 个方法的性质差别很大——**这决定了你的系统怎么调用它们**：

| 方法 | 类型 | 花 gas | 上链 | 用途 |
| --- | --- | --- | --- | --- |
| `name` / `symbol` / `decimals` / `totalSupply` | view | 否 | 否 | 元数据，可无限次调用 |
| `balanceOf` / `allowance` | view | 否 | 否 | 读状态，**对账的主力** |
| `transfer` | 写 | **是** | **是** | 转账 |
| `approve` | 写 | **是** | **是** | 授权第三方 |
| `transferFrom` | 写 | **是** | **是** | 第三方代转（需先 approve） |

view 方法走 `eth_call`，不发交易、不花钱、可以并发猛打；写方法走 `eth_sendRawTransaction`，要签名、要 gas、要等确认。**索引器和对账系统 99% 的调用都是 view 方法加 `eth_getLogs`**，几乎不发交易。

> [!NOTE]
> **`decimals` 是 view 方法但它的值决定一切金额计算。** 见 §4.4，这是稳定币对账最常见的差错来源。

### 事件 {#events}

```solidity
event Transfer(address indexed _from, address indexed _to, uint256 _value)
event Approval(address indexed _owner, address indexed _spender, uint256 _value)
```

注意 `indexed` 关键字——它决定了参数在链上日志里怎么存放，§4 会展开讲。**只有 2 个事件**，这意味着：所有代币流动（转账、铸造、燃烧）都挤在 `Transfer` 里，你必须靠 `from`/`to` 是否为零地址来区分它们。

## Transfer 事件在链上长什么样

这是本篇最实用的一节，也是 upstream 原文完全没有的内容。你在 [JSON-RPC](<../../../以太坊客户端 API/JSON-RPC.md>) 里调 `eth_getLogs`，返回的就是一堆这样的对象：

```json
{
  "address":          "0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48",
  "blockNumber":      "0x1967300",
  "blockHash":        "0xd7fd86b945e72ec4bde574ffa7f13b44a75683ae4d18e99d475b4a616a81359f",
  "transactionHash":  "0x5e9d8e9a1143521dbf7b9dabbd51bda617431090795ce8708367295e7cf9f5b5",
  "transactionIndex": "0x0",
  "logIndex":         "0x0",
  "removed":          false,
  "topics": [
    "0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef",
    "0x000000000000000000000000937f958f6b5d12ac71f8a1feee780b46da9b1e81",
    "0x00000000000000000000000055fe002aeff02f77364de339a1292923a15844b8"
  ],
  "data": "0x000000000000000000000000000000000000000000000000000000076c8a1600"
}
```

**这是一条真实的 USDC 转账日志**（2026-12-16 从 `https://ethereum-rpc.publicnode.com` 实测取得；`blockNumber` 字段 `0x1967300` = **区块 26,637,056**）。日志本体已用 `eth_getTransactionReceipt` 独立取回逐字节比对，`address`/`blockHash`/`transactionHash`/`topics`/`data`/`logIndex`/`transactionIndex`/`removed` 全部一致。逐字段解读：

| 字段 | 值 | 含义 |
| --- | --- | --- |
| `address` | `0xa0b8...eb48` | **发出日志的合约**，即 USDC 合约本身。注意是**全小写**——见下方警告 |
| `topics[0]` | `0xddf252ad...b3ef` | 事件签名哈希 = `keccak256("Transfer(address,address,uint256)")` |
| `topics[1]` | `0x000...937f958f...` | `from`（indexed），address 左填零到 32 字节 |
| `topics[2]` | `0x000...55fe002a...` | `to`（indexed），同上 |
| `data` | `0x000...076c8a1600` | 唯一非 indexed 参数 `value`，uint256 大端 = `31885760000` |
| `removed` | `false` | 该日志是否因 reorg 被撤销。**索引器必须处理 `true` 的情况** |
| `logIndex` | `0x0` | 该日志在区块内的序号，与 `transactionHash` 一起构成唯一键 |

金额换算：`31885760000 / 10^6 = 31,885.76 USDC`（`decimals = 6`，实测）。

### 4.1 topics 和 data 的分工

这是理解 EVM（以太坊虚拟机，执行合约字节码的运行时，见[以太坊虚拟机 (EVM)](<../../../基础主题/以太坊虚拟机 (EVM)/以太坊虚拟机 (EVM).md>)）日志的关键，也是新手最容易搞错的地方：

- **`indexed` 参数进 `topics`**，可以被 `eth_getLogs` 高效过滤（节点对 topics 建了索引）
- **非 `indexed` 参数进 `data`**，只能拉下来自己解，无法过滤
- `topics` 最多 4 个：`topics[0]` 留给事件签名，所以最多 3 个 indexed 参数
- 事件签名最多 3 个 indexed 参数意味着：**`Transfer(from, to, value)` 里 `value` 没有 indexed**，所以你**无法按金额过滤日志**，只能按 from/to 过滤

这直接决定了你的查询怎么写：

```json
{"method": "eth_getLogs", "params": [{
  "fromBlock": "0x1967000",
  "toBlock":   "0x1967300",
  "address":   "0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48",
  "topics": [
    "0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef",
    null,
    "0x00000000000000000000000055fe002aeff02f77364de339a1292923a15844b8"
  ]
}]}
```

`topics[1] = null` 是通配符，意思是"from 任意、to 必须是这个地址"——即**查某个地址收到的全部 USDC**。这正是对账系统最常用的查询形态。

### 4.2 topic0 要自己算，不要抄表

`topics[0]` 是事件签名的 keccak256。签名格式必须严格：`事件名(类型1,类型2,...)`，**逗号后不能有空格**，类型用规范名（`uint256` 不能写成 `uint`）。

Go 里直接算（实测输出与上面日志一致）：

```go
import "github.com/ethereum/go-ethereum/crypto"

topic0 := crypto.Keccak256Hash([]byte("Transfer(address,address,uint256)"))
// -> 0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef
```

函数选择器（调 view 方法时 `data` 的前 4 字节）同理，取前 4 字节：

```go
sel := crypto.Keccak256([]byte("balanceOf(address)"))[:4]
// -> 0x70a08231
```

本机没有 keccak 库时，可以直接用节点的 `web3_sha3` 方法算：

```bash
curl -s https://ethereum-rpc.publicnode.com -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"web3_sha3","params":["0x5472616e7366657228616464726573732c616464726573732c75696e7432353629"]}'
```

（`params` 里那串是 `"Transfer(address,address,uint256)"` 的十六进制编码。）

### 4.3 铸造和燃烧不是独立事件

ERC-20 只有 `Transfer` 和 `Approval` 两个事件，**没有 `Mint` 或 `Burn`**。约定是：

| 链上形态 | 语义 |
| --- | --- |
| `Transfer(from = 0x000...000, to = X)` | **铸造**（mint）——代币从无到有 |
| `Transfer(from = X, to = 0x000...000)` | **燃烧**（burn）——代币被销毁 |
| 其他 | 普通转账 |

实测数据（2026-12-16，扫描 1,000 个区块约 3.3 小时的 USDC 活动）：

| 指标 | 实测值 |
| --- | --- |
| `Transfer` 总数 | 91,293 条 |
| 其中铸造（from 为零地址） | **971 条** |
| 其中燃烧（to 为零地址） | **436 条** |
| 转账总额 | 6,030,544,091.33 USDC |

**做储备金对账时，必须把铸造/燃烧和普通转账分开统计**：铸造和燃烧改变 `totalSupply`（对应发行方的储备金变动），普通转账不改变（只是用户之间转移）。混在一起算，对账必然对不上。

> [!NOTE]
> **零地址的判断要精确到全 32 字节。** `topics[1]` 是 `0x` 加 64 个 `0`，不是 `0x0000000000000000000000000000000000000000`（那是 20 字节）。有些代币还会用 `0x...dead` 之类的"黑洞地址"表示燃烧，那不是标准行为，遇到要单独处理。

### 4.4 decimals 不是 18

链上没有"USDC"这个单位，只有整数。换算靠合约的 `decimals()`：

| 代币 | 合约地址 | `decimals`（实测） | `totalSupply`（实测，快照区块见下） |
| --- | --- | --- | --- |
| **USDC** | `0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48` | **6** | 46,527,961,308.63 @ ≈26,637,174 |
| **USDT** | `0xdAC17F958D2ee523a2206206994597C13D831ec7` | **6** | 80,281,603,379.93 |
| **DAI** | `0x6B175474E89094C44Da98b954EedeAC495271d0F` | **18** | 4,204,532,411.17 |

> [!IMPORTANT]
> **`totalSupply` 是瞬时值，引用它必须带区块号。** 本文 §5 的示例输出里 USDC 是 46,538,089,721.86（@ 区块 26,637,023），上表是 46,527,961,308.63（@ ≈26,637,174）——**两个都是真实测值，相差约 151 个区块（半小时），差 1,013 万 USDC**。用归档端点取这条曲线可以看到它并不单调：26,637,120 → 46,531,071,510、26,637,130 → 46,533,387,297（涨）、26,637,160 → 46,528,005,063（跌）、26,637,200 → 46,518,406,547。**铸造和燃烧同时在发生**，所以任何"USDC 总量是 X"的说法不带区块号就是错的，对账系统里更是要按区块存快照而不是存一个当前值。

ETH 和大多数 DeFi 代币是 18 位，**但两个最大的美元稳定币都是 6 位**。把 `decimals` 写死成 18 会让你的金额算错 10¹² 倍——这是稳定币对账系统最典型、也最致命的差错来源。

正确做法：**永远从合约读 `decimals()`，缓存在本地，绝不硬编码**。同一笔对账里如果混了 USDC（6 位）和 DAI（18 位），必须先统一到最小单位再比较。

> [!WARNING]
> **RPC 返回的 `address` 字段是全小写**，EIP-55 校验和的大小写信息丢失了：
>
> ```
> 0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48   <- eth_getLogs 返回
> 0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48   <- 同一地址的校验和写法
> ```
>
> 如果你在 Go 里用 `map[string]`、在 SQL 里用 `JOIN`、或在配置文件里比对地址，大小写不一致会**静默漏配**——不报错，只是数据少了。对策：进内存立刻转成规范化类型（Go 的 `common.Address`），或统一 `LOWER()`。

## 示例 {#web3py-example}

统一接口的价值在于：检查以太坊上任何 ERC-20 代币合约都非常简单。只需要合约的应用二进制接口（ABI），就能与任意 ERC-20 代币交互。下面的示例使用一份简化 ABI，把门槛降到最低。

> [!WARNING]
> **upstream 原文的示例用 `https://cloudflare-eth.com` 作为 RPC 端点，该端点已失效。** 2026-12-16 实测它 301 跳转到 `https://www.cloudflare.com/products/web3/`（一个产品介绍页），不再是 JSON-RPC 端点，照抄会直接连接失败。下面已换成实测可用的 `https://ethereum-rpc.publicnode.com`。其他可用端点及其能力差异见[后端 API 篇 §3](<../../../以太坊客户端 API/后端 API.md#免费公共端点实测对比>)。

### Web3.py 示例 {#web3py-example-2}

先安装 [Web3.py](https://web3py.readthedocs.io/en/stable/quickstart.html#installation) Python 库：

```
pip install web3
```

```python
from web3 import Web3

# 原 upstream 示例用的 cloudflare-eth.com 已失效，改为实测可用的公共端点
w3 = Web3(Web3.HTTPProvider("https://ethereum-rpc.publicnode.com"))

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

注意这段代码里 `decimals` 是**从合约读的**（`dai_contract.functions.decimals().call()`），所以它对 DAI（18 位）和 WETH（18 位）都成立。把它换成 USDC 也能跑对——这就是不硬编码 `decimals` 的价值。

### Go 示例

[《Web3 职业规划》](<../../../Web3 职业规划.md>)的 S1 要求用 Go 写 demo。Go 侧的等价代码，以及**完整可跑的分页拉取 Transfer 事件演练**，见 [Golang 篇 §3–§4](<../../../以太坊客户端 API/编程语言/Golang.md>)。这里只给最短的读元数据版本：

```go
package main

import (
	"context"
	"fmt"
	"math/big"
	"strings"
	"time"

	"github.com/ethereum/go-ethereum"
	"github.com/ethereum/go-ethereum/accounts/abi"
	"github.com/ethereum/go-ethereum/common"
	"github.com/ethereum/go-ethereum/ethclient"
)

const erc20ABI = `[
 {"inputs":[],"name":"decimals","outputs":[{"type":"uint8"}],"stateMutability":"view","type":"function"},
 {"inputs":[],"name":"totalSupply","outputs":[{"type":"uint256"}],"stateMutability":"view","type":"function"}
]`

func main() {
	ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
	defer cancel()

	client, _ := ethclient.Dial("https://ethereum-rpc.publicnode.com")
	defer client.Close()

	usdc := common.HexToAddress("0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48")
	parsed, _ := abi.JSON(strings.NewReader(erc20ABI))

	read := func(fn string) []interface{} {
		data, _ := parsed.Pack(fn)
		out, err := client.CallContract(ctx, ethereum.CallMsg{To: &usdc, Data: data}, nil)
		if err != nil {
			panic(err)
		}
		res, _ := parsed.Unpack(fn, out)
		return res
	}

	dec := read("decimals")[0].(uint8)
	supply := read("totalSupply")[0].(*big.Int)
	scale := new(big.Float).SetInt(new(big.Int).Exp(big.NewInt(10), big.NewInt(int64(dec)), nil))

	fmt.Printf("decimals=%d totalSupply=%s USDC\n", dec,
		new(big.Float).Quo(new(big.Float).SetInt(supply), scale).Text('f', 2))
}
```

**实测输出**（2026-12-16，区块 26,637,023）：`decimals=6 totalSupply=46538089721.86 USDC`

`totalSupply` 是瞬时值，这个数半小时后就不一样了——为什么必须带区块号见 §4.4。

和 Web3.py 版的两处关键差别：

- **`big.Int` 不能直接除**。必须先转 `big.Float` 再 `Quo`，或者自己做整数除法保留精度。用 float64 直接转会丢精度——金额计算里这是不可接受的。
- **`Pack` / `Unpack` 是显式的**。Web3.py 帮你隐式做了 ABI 编解码，Go 侧你能看到每一步，出问题时更容易定位。

## 非标准 ERC-20（实测）

"实现了这 9 个方法就是 ERC-20"是个理想说法。现实中最大的两个稳定币都不完全标准。

### USDT：`transfer` 不返回 bool

标准规定 `transfer` 返回 `bool`，即 32 字节的返回数据。**USDT 返回 0 字节。**

实测方法：用一个真实持币地址（从最近的 USDT `Transfer` 日志里取收款方）作为 `from`，对 USDT 合约 `eth_call` 一笔 `transfer(自己, 1)`：

```
USDT transfer(to=自己, value=1) from=0xe3478b0bb1a5084567c319096437924948be1964
  返回数据 = 0x
  返回长度 = 0 字节     <- 标准 ERC-20 应为 32 字节 bool
```

同一时刻对 USDC 做同样的调用，返回的是 `0x0000...0001`（32 字节，`true`）。

**为什么会崩**：严格 ABI 解码器期望 32 字节，拿到 0 字节会报错。go-ethereum v1.17.11 上的真实报错文本（在 `abi.ABI.UnpackIntoInterface(&b, "transfer", []byte{})` 上实测）：

```
abi: attempting to unmarshal an empty string while arguments are expected
```

> [!WARNING]
> **别把这条和 `abi: cannot unmarshal X in to Y` 搞混**——那是**类型不匹配**的另一条错误（`accounts/abi/argument.go`）。本文第一版写的就是后者，拿它去 grep 日志会什么都搜不到。空返回和错类型是两种失败，报错文本不同，兜底策略也不同：空返回要特殊处理 USDT 这类合约，类型不匹配说明你的 ABI 和合约对不上。

历史上大量合约因为直接 `require(token.transfer(...))` 而在 USDT 上失败。

**怎么处理**：

- 用支持"宽松返回"的库，或手动判断返回数据长度（0 字节视为成功，32 字节按 bool 解）
- Go 侧不要依赖 `abi.Unpack` 解 USDT 的 `transfer` 返回值；发交易后**用 `TransactionReceipt` 的 `Status` 字段判断成功失败**，这才是可靠信号
- 读操作（`balanceOf`、`Transfer` 事件）不受影响——USDT 的事件签名是标准的，§4 的解码方式完全适用

### USDC：可升级代理，但用非标准槽位

实测 USDC 合约本体只有 **2,186 字节**——这么小是因为它是个代理，真正的逻辑在实现合约里。但**它不用 EIP-1967 标准槽位**：

| 存储槽 | 用途 | USDC 实测值 |
| --- | --- | --- |
| `0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc` | EIP-1967 标准实现槽 | **全零**（查不到） |
| `0x7050c9e0f4ca769c69bd3a8ef740bc37934f8e2c036e5a723fd8ee048ed3f8c3` | ZeppelinOS 老槽位（`keccak256("org.zeppelinos.proxy.implementation")`） | `0x43506849d7c04f9138d1a2050bbf3a0c054402dd` |

实现合约 `0x43506849d7c04f9138d1a2050bbf3a0c054402dd` 的字节码是 **23,464 字节**——是代理本体的 10 倍多。

对照：**USDT 两个槽都是全零，即 USDT 不可升级。**

两个含义：

1. **依赖 EIP-1967 的工具会误判 USDC 不是代理合约**，包括一些升级检测脚本和 OpenZeppelin Upgrades 插件。
2. **USDC 可升级、USDT 不可升级**，这是两个最大稳定币在治理上的实质差异。做储备金对账和发行方风险评估时，"发行方能不能单方面改合约规则"是个真问题——USDC 的答案是能（通过升级实现合约），USDT 的答案是不能（但可以黑名单冻结地址，那是另一套机制）。

写自己的可升级合约时用 EIP-1967（现代标准，见[升级智能合约](<../../../以太坊技术栈/智能合约/升级智能合约.md>)）；读 USDC 时记住它是历史遗留的非标准槽位。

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

> [!IMPORTANT]
> **这一节对你的对账 demo 有直接意义。** "代币卡在合约地址里取不出来"在账务上表现为一笔**无法解释的余额差异**——储备金对账时它会以差错的形式出现。你的差错处理逻辑需要能识别这种形态：链上 `Transfer` 成功、`to` 是个合约地址、之后再无转出。这正是[《Web3 职业规划》](<../../../Web3 职业规划.md>)S4 里"差错处理与幂等"要解决的具体问题之一。

## 延伸阅读 {#further-reading}

- [EIP-20：ERC-20 代币标准](https://eips.ethereum.org/EIPS/eip-20) —— 标准原文，§3 的签名摘自这里
- [OpenZeppelin - 代币（5.x）](https://docs.openzeppelin.com/contracts/5.x/tokens#ERC20) —— **原 upstream 链接指向 3.x，已升级到 5.x**；3.x 文档仍在线但内容陈旧，生产项目应使用 5.x
- [OpenZeppelin - ERC-20 实现](https://github.com/OpenZeppelin/openzeppelin-contracts/blob/master/contracts/token/ERC20/ERC20.sol) —— 参考实现，S3 写自己的 ERC-20 时应该基于它而不是从零写
- [Alchemy - Solidity ERC-20 代币指南](https://www.alchemy.com/overviews/erc20-solidity)
- [JSON-RPC](<../../../以太坊客户端 API/JSON-RPC.md>) —— `eth_getLogs` 与日志的完整说明，§4 的协议基础
- [Golang：面向 Go 开发者的以太坊](<../../../以太坊客户端 API/编程语言/Golang.md>) —— 用 Go 分页拉取真实 USDC Transfer 事件的完整可跑演练

## 其他同质化代币标准 {#fungible-token-standards}

- [ERC-223](https://ethereum.org/zh/developers/docs/standards/tokens/erc-223)
- [ERC-1363](https://ethereum.org/zh/developers/docs/standards/tokens/erc-1363)
- [ERC-777](https://ethereum.org/zh/developers/docs/standards/tokens/erc-777)
- [ERC-4626 - 代币化金库](https://ethereum.org/zh/developers/docs/standards/tokens/erc-4626)
- [ERC-7540 - 异步代币化金库](https://ethereum.org/zh/developers/docs/standards/tokens/erc-7540)

这些标准都是为了解决 §7 那个"转进合约就丢了"的问题（ERC-223/1363/777 加了接收回调），或为了把收益型资产标准化（ERC-4626/7540）。**但它们都没能取代 ERC-20**：网络效应决定了 USDC/USDT 这类主流资产仍是纯 ERC-20，所以 §7 的问题至今存在。做支付方向，把 ERC-20 读透比了解这五个标准的价值高得多；ERC-4626 值得额外看一眼，因为它是 DeFi 收益产品的通用接口。

## 教程：在以太坊上使用 ERC-20 进行构建 {#tutorials}

- [ERC-20 合约演练](https://ethereum.org/zh/developers/tutorials/erc20-annotated-code/) _– OpenZeppelin ERC-20 合约实现的逐行注释演练。_
- [带有安全护栏的 ERC-20](https://ethereum.org/zh/developers/tutorials/erc20-with-safety-rails/) _– 如何为 ERC-20 代币添加安全防护，帮助用户避免常见错误。_
- [诈骗代币使用的一些伎俩以及如何检测它们](https://ethereum.org/zh/developers/tutorials/scam-token-tricks/) _– 深入剖析诈骗 ERC-20 代币的套路及识别方法。_
- ~~[使用 Ethers.js 发送代币](https://ethereum.org/zh/developers/tutorials/send-token-ethersjs/)~~ _– **该教程已被 ethereum.org 移除**（2026-12-16 实测链接跳转到 `?removed`）。JS 侧的替代方案见 [viem 文档](https://viem.sh)。_
