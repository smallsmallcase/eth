---
title: "面向 Go 开发者的以太坊"
description: "用 Go 读写以太坊：从环境准备到跑通真实 USDC 转账事件索引，附 ethclient 方法对照与实测踩坑。"
lang: zh
---

> **本文要点**
> - Go 侧只有一个官方库：`go-ethereum` 的 `ethclient`，它就是 JSON-RPC 的 Go 封装，没有第二个选择需要纠结
> - 本文 §2–§4 是**跑通过的**演练：连主网读 USDC 元数据、分页拉真实 Transfer 事件并解码，输出为实测原样
> - 免费公共 RPC 有三条互不相同的历史边界（日志 1 万块 / 区块体早到 1550 万 / 历史状态仅最近约 100 块），**而且日志那条边界跟着 head 移动**：两分钟前查得到的区块之后可能永久查不到——贴边的失败重试无效，得换归档端点。窗口内的偶发 archive 报错才该重试（不重试的索引器会在第 2 页死掉）
> - 全链回填是可行的，但选哪个免费归档端点由**跨度和结果条数两个上限共同决定**，不是只看跨度：tenderly（1,500 块 + 2 万条）约 14 小时，drpc（100 块）约 73 小时——分段算术见[后端 API 篇 §3](<../后端 API.md>)
> - 后端资源清单在 §8 起（原 upstream 链接，已修重定向、剔除 Merge 前遗产）

本篇是[《Web3 职业规划》](<../../Web3 职业规划.md>)里 S1 阶段的指定读物，目标是让你**当天就能用 Go 从以太坊主网拉到真实的 USDC 转账事件**。上游 ethereum.org 这一页原本只是一份外链清单，不含一行 Go 代码；下面 §1–§7 是为「有后端经验、Web3 零基础、要写索引器和对账 demo」的读者补的教学主线，§8 之后保留原清单并做了时效修订。

**按你要做的事直接跳**

| 你要做的事 | 去 |
| --- | --- |
| 搞清楚为什么用 Go、用哪个库 | [§1](<#为什么是 Go，以及唯一要学的库>) |
| 装环境（含三个实测到的坑） | [§2](#环境准备：三个实测到的坑) |
| 跑通第一个程序：读 USDC 元数据 | [§3](<#演练一：连上主网，读 USDC 元数据>) |
| 分页拉真实 Transfer 事件并解码 | [§4](<#演练二：分页拉取真实 USDC Transfer 事件>) |
| 查某个 `ethclient` 方法对应哪个 JSON-RPC | [§5](<#ethclient 与 JSON-RPC 的对应关系>) |
| 决定 import 哪个包 | [§6](<#go-ethereum 包地图>) |
| 避开免费 RPC 的坑（全部实测） | [§7](#工程坑（全部带实测数据）) |
| 找更多学习资源与社区 | [§8](#getting-started-with-smart-contracts-and-solidity) 起 |

**本篇实测口径**：所有数字、输出、报错消息均来自 2026-12-16 对 `https://ethereum-rpc.publicnode.com` 的真实调用，环境为 macOS + `go-ethereum v1.17.11`。链上数据随时间变化，区块号与金额只需看量级；边界与报错形态是稳定的。

---

## 为什么是 Go，以及唯一要学的库

如果你从 Java 过来，Go 是迁移成本最低的选择，也是以太坊基础设施的主力语言：官方客户端 Geth 和高性能客户端 Erigon 都用 Go 写。更重要的是**你不需要在库之间做选择**——Go 侧读写以太坊事实标准只有一个：

```go
import "github.com/ethereum/go-ethereum/ethclient"
```

`ethclient` 就是 [JSON-RPC](<../JSON-RPC.md>) 的 Go 封装。你在 JSON-RPC 篇学到的每个方法，在这里都有一个对应的 Go 函数；反过来，`ethclient` 没有暴露的能力（例如 `debug_*`、`trace_*`），你也可以用 `client.Client().Call()` 直接发原始 JSON-RPC。

这个对应关系是学习的关键：**不要把 `ethclient` 当成一个新 API 去背**，而是当成你已经理解的 JSON-RPC 的一层类型安全包装。§5 给出完整对照表。

> [!NOTE]
> Rust 侧的情况不一样：`ethers-rs` 已进入维护模式，新项目应该用 `alloy`。Go 侧没有这种迁移负担，`go-ethereum` 一直是唯一答案。

## 环境准备：三个实测到的坑

**坑 1：`go-ethereum` 最新版会静默把你的 Go 工具链换掉。**

本机装的是 `go1.22.10`，但执行 `go get github.com/ethereum/go-ethereum@latest` 后：

```
go: upgraded go 1.22.10 => 1.25.0
go: added github.com/ethereum/go-ethereum v1.17.11
```

`go.mod` 里的 `go` 指令被改成 `1.25.0`，而 `GOTOOLCHAIN=auto`（默认值）会让 Go **自动下载并切换到 go1.25.0**。验证：

```console
$ go version          # 在模块目录外
go version go1.22.10 darwin/amd64
$ go version          # 在模块目录内
go version go1.25.0 darwin/amd64
```

这意味着第一次构建会额外下载一整个工具链。在网络受限的环境下这一步可能很慢或直接失败，两种应对：

- 想固定版本：`go mod edit -go=1.22` 并改用兼容的 `go-ethereum` 旧版本；
- 想禁用自动切换：`go env -w GOTOOLCHAIN=local`，然后自己保证本地 Go 版本够新。

**坑 2：模块缓存目录可能不可写。**

沙箱或受限环境下 `go get` 会报：

```
go: github.com/ethereum/go-ethereum@latest: mkdir /Users/<you>/go/pkg/mod/cache/download/github.com/ethereum: permission denied
```

把缓存指到可写位置即可：

```bash
export GOMODCACHE=/tmp/gomodcache GOCACHE=/tmp/gocache GOPATH=/tmp/gopath
```

**坑 3：大陆网络下 `go get` 十分钟零字节，先查模块代理。**

上一步的 `GOTOOLCHAIN=auto` 会去下载整个 go1.25 工具链，加上 `go-ethereum` 自己那一串依赖，走默认的 `proxy.golang.org` 在大陆经常直接挂住。先看你现在的配置：

```bash
go env GOPROXY
```

笔者这台机器返回的是 `https://goproxy.cn,direct`——**已经配过国内镜像了**，所以下面的演练才能顺利跑通。如果你看到的是 `https://proxy.golang.org,direct`，先换掉：

```bash
export GOPROXY=https://goproxy.cn,direct
```

`goproxy.cn` 是七牛云维护的第三方镜像，**不是 Go 官方服务**：它缓存模块副本，所以你拉到的是镜像的内容。结尾的 `,direct` 是回退规则——镜像上没有的（比如公司私有仓库）直连源站。

校验和不受影响：`go env GOSUMDB` 仍是 `sum.golang.org`，Go 会**通过代理**去取校验和数据库，所以即便 `sum.golang.org` 本身在大陆不可达，`go get` 依然会核对哈希并写出 `go.sum`（本次演练的 `go.sum` 就是这么生成的）。想跳过校验只对私有仓库做，用 `GOPRIVATE`，别全局关。

**最小可运行工程**

```bash
mkdir usdc-indexer && cd usdc-indexer
go mod init usdc-indexer
go get github.com/ethereum/go-ethereum@latest
```

`go-ethereum v1.17.11` 会带进这些间接依赖（实测）：`holiman/uint256`、`decred/dcrd/dcrec/secp256k1/v4`、`consensys/gnark-crypto`、`supranational/blst`、`crate-crypto/go-eth-kzg`、`ethereum/c-kzg-4844/v2`、`golang.org/x/{sync,sys}`，以及两个 zkVM 运行时（`0xPolygonHermez/zisk`、`ProjectZKM/Ziren`）。后两个是 Geth 为验证 zk 证明带进来的，你写索引器用不到，但会占下载体积。

## 演练一：连上主网，读 USDC 元数据

这一步不写任何业务逻辑，只验证「Go 能连上链、能读懂一个真实合约」。USDC 就是一个标准的 [ERC-20](<../../进阶/标准/代币标准/ERC-20：同质化代币.md>) 合约，所以读它等于读所有稳定币。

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

const rpcURL = "https://ethereum-rpc.publicnode.com"

var usdc = common.HexToAddress("0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48")

// 只需要这三个函数就够读元数据，不必引入整个 ERC-20 ABI。
// 这串 JSON 从哪来：Etherscan 合约页 → Contract → ABI 复制，
// 或用 abigen 从 Solidity 源码生成（见 §11 高级使用模式）。
// 这里手写只是为了少复制，换成 USDT 就去 Etherscan 拿它的 ABI。
const erc20ABI = `[
 {"inputs":[],"name":"decimals","outputs":[{"type":"uint8"}],"stateMutability":"view","type":"function"},
 {"inputs":[],"name":"totalSupply","outputs":[{"type":"uint256"}],"stateMutability":"view","type":"function"},
 {"inputs":[{"name":"account","type":"address"}],"name":"balanceOf","outputs":[{"type":"uint256"}],"stateMutability":"view","type":"function"}
]`

func main() {
	// 每个 RPC 调用都必须带超时：不设超时的 context 会在节点无响应时永久挂住
	ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
	defer cancel()

	client, err := ethclient.Dial(rpcURL)
	if err != nil {
		panic(err)
	}
	defer client.Close()

	chainID, _ := client.ChainID(ctx)
	head, _ := client.BlockNumber(ctx)
	fmt.Printf("链 ID = %s，最新区块 = %d\n", chainID, head)

	parsed, err := abi.JSON(strings.NewReader(erc20ABI))
	if err != nil {
		panic(err)
	}

	// 通用调用函数：Pack 编码入参 -> CallContract 发 eth_call -> Unpack 解返回值
	call := func(name string, args ...interface{}) []interface{} {
		data, err := parsed.Pack(name, args...)
		if err != nil {
			panic(err)
		}
		out, err := client.CallContract(ctx, ethereum.CallMsg{To: &usdc, Data: data}, nil)
		if err != nil {
			panic(err)
		}
		res, err := parsed.Unpack(name, out)
		if err != nil {
			panic(err)
		}
		return res
	}

	dec := call("decimals")[0].(uint8)
	supply := call("totalSupply")[0].(*big.Int)

	// big.Int 不能直接除：先转 big.Float，再按 decimals 缩放
	scale := new(big.Float).SetInt(new(big.Int).Exp(big.NewInt(10), big.NewInt(int64(dec)), nil))
	fmt.Printf("decimals    = %d\n", dec)
	fmt.Printf("totalSupply = %s USDC（原始 %s）\n",
		new(big.Float).Quo(new(big.Float).SetInt(supply), scale).Text('f', 2), supply)

	// 合约字节码长度：判断一个地址是不是合约、以及它有多大
	code, err := client.CodeAt(ctx, usdc, nil)
	if err != nil {
		panic(err)
	}
	fmt.Printf("字节码长度  = %d 字节\n", len(code))
}
```

**实测输出**（2026-12-16，区块 26,637,023 附近）：

```console
链 ID = 1，最新区块 = 26637023
decimals    = 6
totalSupply = 46538089721.86 USDC（原始 46538089721855180）
字节码长度  = 2186 字节
```

三个值得停下来看的点：

1. **`decimals = 6` 不是 18。** 链上没有"USDC"这个单位，只有整数 `46538089721855180`。ETH 和 DAI 是 18 位，USDC/USDT 是 6 位。把 `decimals` 写死成 18 是稳定币对账最常见的差错来源——对账 demo 里必须按合约实际返回值缩放。
2. **字节码只有 2,186 字节，因为 USDC 是代理合约。** 真正的逻辑在别处，见 [§7](#工程坑（全部带实测数据）) 的「代理合约」一节。
3. **`totalSupply` 是瞬时的。** 它随每笔 mint/burn 变化，做储备金对账时不能拿两个不同区块的快照直接比。

## 演练二：分页拉取真实 USDC Transfer 事件

这是 [S1 的验收项](<../../Web3 职业规划.md>)：手写 `eth_getLogs` 拉到真实 Transfer 事件。下面这段代码**完整可跑**，覆盖三件在生产里必须做对的事：分页、确认缓冲、重试。

> [!IMPORTANT]
> **但它是"跑通用的最小版"，不是可以直接上线的索引器。** 结果全部攒在内存的 `all []Transfer` 里，跑完打印汇总就退出——不落库、不续传，进程一挂这一千块就白拉了。把游标 `(blockNumber, logIndex)` 存到本地、下次能从断点接着跑，是 S1 第 3 步留给你自己的活；worker pool 并发和 reorg 回滚属于 S2。**别把这段当成终点**，它的作用是让你第一次就看到真实的 Transfer 事件流出来。

```go
package main

import (
	"context"
	"fmt"
	"math/big"
	"os"
	"strings"
	"time"

	"github.com/ethereum/go-ethereum"
	"github.com/ethereum/go-ethereum/accounts/abi"
	"github.com/ethereum/go-ethereum/common"
	"github.com/ethereum/go-ethereum/core/types"
	"github.com/ethereum/go-ethereum/crypto"
	"github.com/ethereum/go-ethereum/ethclient"
)

const (
	rpcURL = "https://ethereum-rpc.publicnode.com"
	chunk  = 200 // 每页块数；200 块实测 11–17 MB / 1.7 万–2.7 万条，密度随窗口变化，见 §7 体积表
)

var (
	usdc = common.HexToAddress("0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48")
	// topic0 由事件签名 keccak256 得来，本地算，不用查表
	transferTopic = crypto.Keccak256Hash([]byte("Transfer(address,address,uint256)"))
	// 为了聚焦分页这里写死 6；生产代码必须按 §3 从 decimals() 读并缓存，绝不硬编码
	decimals = big.NewInt(6)
)

const transferABIJSON = `[{
  "anonymous": false,
  "inputs": [
    {"indexed": true,  "name": "from",  "type": "address"},
    {"indexed": true,  "name": "to",    "type": "address"},
    {"indexed": false, "name": "value", "type": "uint256"}
  ],
  "name": "Transfer",
  "type": "event"
}]`

type Transfer struct {
	Block uint64
	Tx    common.Hash
	From  common.Address
	To    common.Address
	Value *big.Int
}

func main() {
	ctx, cancel := context.WithTimeout(context.Background(), 3*time.Minute)
	defer cancel()

	client, err := ethclient.Dial(rpcURL)
	if err != nil {
		fmt.Fprintln(os.Stderr, "连接失败:", err)
		os.Exit(1)
	}
	defer client.Close()

	head, err := client.BlockNumber(ctx)
	if err != nil {
		panic(err)
	}
	// 留 12 个区块的确认缓冲：刚出的块可能被 reorg 改写
	confirmed := head - 12
	start := confirmed - 1000 // 回看 1000 块，约 3.3 小时
	fmt.Printf("head=%d  已确认到=%d  扫描区间=[%d, %d]\n", head, confirmed, start, confirmed)
	fmt.Printf("topic0=%s\n\n", transferTopic.Hex())

	evABI, err := abi.JSON(strings.NewReader(transferABIJSON))
	if err != nil {
		panic(err)
	}

	var (
		all     []Transfer
		t0      = time.Now()
		pages   int
		retries int
	)

	for from := start; from <= confirmed; from += chunk {
		to := min(from+chunk-1, confirmed)
		q := ethereum.FilterQuery{
			FromBlock: new(big.Int).SetUint64(from),
			ToBlock:   new(big.Int).SetUint64(to),
			Addresses: []common.Address{usdc},
			Topics:    [][]common.Hash{{transferTopic}},
		}

		// 必须重试：实测该端点对近期区块也有 5%~10% 概率返回
		// HTTP 403 "Archive requests require a personal token"，
		// 而真正超出 10000 块保留窗口时是 100% 稳定报错。
		// 把错误当终态的索引器会在第 2 页就死掉。
		var logs []types.Log
		for attempt := 1; ; attempt++ {
			logs, err = client.FilterLogs(ctx, q)
			if err == nil {
				break
			}
			if attempt >= 5 {
				fmt.Fprintf(os.Stderr, "页 [%d,%d] 重试 5 次仍失败: %v\n", from, to, err)
				os.Exit(1)
			}
			retries++
			time.Sleep(time.Duration(attempt) * 400 * time.Millisecond) // 线性退避
		}
		pages++

		for _, lg := range logs {
			var ev struct{ Value *big.Int }
			// indexed 参数不在 Data 里，Unpack 只填非 indexed 的 value
			if err := evABI.UnpackIntoInterface(&ev, "Transfer", lg.Data); err != nil {
				continue
			}
			all = append(all, Transfer{
				Block: lg.BlockNumber,
				Tx:    lg.TxHash,
				From:  common.BytesToAddress(lg.Topics[1].Bytes()), // indexed from
				To:    common.BytesToAddress(lg.Topics[2].Bytes()), // indexed to
				Value: ev.Value,
			})
		}
		fmt.Printf("  页 %2d  [%d, %d]  累计 %d 条\n", pages, from, to, len(all))
	}

	scale := new(big.Float).SetInt(new(big.Int).Exp(big.NewInt(10), decimals, nil))
	total, zeroAddr, mints, burns := new(big.Int), common.Address{}, 0, 0
	for _, t := range all {
		total.Add(total, t.Value)
		if t.From == zeroAddr {
			mints++ // from 为零地址 = 铸造
		}
		if t.To == zeroAddr {
			burns++ // to 为零地址 = 燃烧
		}
	}

	fmt.Printf("\n=== 汇总 ===\n页数=%d  重试=%d  Transfer=%d 条  耗时=%s\n",
		pages, retries, len(all), time.Since(t0).Round(time.Millisecond))
	fmt.Printf("转账总额 = %s USDC\n", new(big.Float).Quo(new(big.Float).SetInt(total), scale).Text('f', 2))
	fmt.Printf("铸造 %d 条 / 燃烧 %d 条\n", mints, burns)
}
```

**实测输出**（2026-12-16）：

```console
head=26637117  已确认到=26637105  扫描区间=[26636105, 26637105]
topic0=0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef

  页  1  [26636105, 26636304]  累计 14819 条
  页  2  [26636305, 26636504]  累计 33360 条
  页  3  [26636505, 26636704]  累计 52486 条
  页  4  [26636705, 26636904]  累计 68827 条
  页  5  [26636905, 26637104]  累计 91199 条
  页  6  [26637105, 26637105]  累计 91293 条

=== 汇总 ===
页数=6  重试=1  Transfer=91293 条  耗时=7.473s
转账总额 = 6030544091.33 USDC
铸造 971 条 / 燃烧 436 条
```

`重试=1` 不是摆设——这一次运行里真的撞上了一发窗口内的偶发 403（扫的是最近 1000 块，远在保留窗口内，属真偶发而非越界，见 §7）。**没有重试的版本会在第 2 页退出**，这是笔者第一版代码的实际死法。

> [!WARNING]
> **上面这个 `耗时=7.473s` 别拿来估吞吐。** 同样的代码事后重跑一次，6 页耗时 **14.063s**（≈2.34s/页），与 §7 体积表里 200 块中位 2.53s 一致；第一次那 7.473s（≈1.1s/页）是偏快的一次，大概是落在缓存较热的后端节点上。两次都是实测原样，差别近一倍。**单次运行的耗时不能外推**——估回填/追块的时间要按多批次的上界算。那次重跑同时也说明数据本身在变：同样 1000 块，前一次 91,293 条、后一次 113,598 条（每块 91 → 113 笔），所以本文所有条数都只当量级用。

从这段输出能读出三个结论，都是面试会问的：

- **1000 个区块（约 3.3 小时）里有 91,293 笔 USDC 转账、60.3 亿美元流水。** 每块平均约 91 笔。这就是为什么索引器必须是流式的、必须能断点续传：任何"跑一遍就完事"的脚本都追不上。
- **分页大小是吞吐量的决定性参数。** 实测 span=1（逐块）中位延迟 0.68s，扫 200 块需要 200 次请求 ≈ 136s；span=200 单次 2.53s 就扫完，**快约 54 倍**。但 span 越大响应越大（见 §7 体积表），要在延迟、内存和被节点拒绝之间取平衡。
- **铸造和燃烧是 `from`/`to` 为零地址的 Transfer**，不是独立事件。971 条铸造、436 条燃烧，都混在同一个 `Transfer` topic 下——做储备金对账时必须把它们和普通转账分开统计。

## ethclient 与 JSON-RPC 的对应关系

`ethclient` 不是新 API，是 [JSON-RPC](<../JSON-RPC.md>) 的类型安全包装。记住这张表就不用背文档：

| `ethclient` 方法 | 底层 JSON-RPC | 返回类型 | 典型用途 |
| --- | --- | --- | --- |
| `Dial(url)` / `DialContext` | —（建立连接） | `*Client` | 连节点 |
| `ChainID(ctx)` | `eth_chainId` | `*big.Int` | 校验连的是哪条链，防重放 |
| `BlockNumber(ctx)` | `eth_blockNumber` | `uint64` | 取 head |
| `BlockByNumber(ctx, n)` | `eth_getBlockByNumber` | `*types.Block` | 取整块（含交易列表） |
| `BlockByHash(ctx, h)` | `eth_getBlockByHash` | `*types.Block` | 按哈希取块 |
| `HeaderByNumber(ctx, n)` | `eth_getBlockByNumber` | `*types.Header` | 只要区块头，比整块轻得多 |
| `TransactionByHash(ctx, h)` | `eth_getTransactionByHash` | `*types.Transaction` | 查单笔交易 |
| `TransactionReceipt(ctx, h)` | `eth_getTransactionReceipt` | `*types.Receipt` | 查执行结果与日志，**判断成功失败只能靠它** |
| `FilterLogs(ctx, q)` | `eth_getLogs` | `[]types.Log` | 拉历史事件（索引器主力） |
| `SubscribeFilterLogs(ctx, q, ch)` | `eth_subscribe` | `Subscription` | 订阅新事件，**需要 WebSocket** |
| `CallContract(ctx, msg, n)` | `eth_call` | `[]byte` | 只读调用，不上链、不花 gas |
| `CodeAt(ctx, addr, n)` | `eth_getCode` | `[]byte` | 判断是否合约、读字节码 |
| `StorageAt(ctx, addr, slot, n)` | `eth_getStorageAt` | `[]byte` | 读单个存储槽（查代理实现等） |
| `BalanceAt(ctx, addr, n)` | `eth_getBalance` | `*big.Int` | 查 ETH 余额 |
| `NonceAt(ctx, addr, n)` | `eth_getTransactionCount` | `uint64` | 查 nonce |
| `SuggestGasPrice(ctx)` | `eth_gasPrice` | `*big.Int` | 建议 gas 价 |
| `SuggestGasTipCap(ctx)` | `eth_maxPriorityFeePerGas` | `*big.Int` | EIP-1559 小费 |
| `EstimateGas(ctx, msg)` | `eth_estimateGas` | `uint64` | 预估 gas |
| `SendTransaction(ctx, tx)` | `eth_sendRawTransaction` | `error` | **只接受已签名的原始交易** |
| `PendingNonceAt(ctx, addr)` | `eth_getTransactionCount(pending)` | `uint64` | 发交易前取 nonce |
| `Client().Call(&res, method, args...)` | 任意方法 | 自定义 | 逃逸舱：`debug_*`、`trace_*` 等未封装方法 |

三个容易踩的语义差异：

- **`SendTransaction` 不发未签名交易。** 它对应的是 `eth_sendRawTransaction`，你得自己用 `types.SignTx` 签名。这和某些语言库里"传私钥进去它帮你签"的行为不同——Go 侧签名永远是显式的，这是好事。
- **`CallContract` 的最后一个参数是区块号。** 传 `nil` 表示 `latest`；传具体区块号就是查历史状态，而免费端点通常不支持（见 §7）。
- **`FilterLogs` 是一次性的，`SubscribeFilterLogs` 才是流式的。** 后者要求 WebSocket 端点（`wss://`），用 HTTP 端点会直接报错。索引器的常见架构是：`Subscribe` 追新块 + `FilterLogs` 补历史。

## go-ethereum 包地图

刚上手最容易迷路的是"这个类型在哪个包"。实测这套演练只用到 6 个：

| 包 | 装什么 | 你会频繁用到的类型 |
| --- | --- | --- |
| `ethclient` | RPC 客户端 | `Client`（所有链上读写入口） |
| `common` | 基础类型与转换 | `Address`、`Hash`、`HexToAddress`、`BytesToAddress` |
| `core/types` | 链上数据结构 | `Block`、`Header`、`Transaction`、`Receipt`、`Log` |
| `accounts/abi` | ABI 编解码 | `abi.JSON`、`Pack`、`Unpack`、`UnpackIntoInterface` |
| `crypto` | 密码学 | `Keccak256Hash`（算 topic0 和函数选择器）、`GenerateKey`、`Sign` |
| `ethereum` | 查询参数结构体 | `FilterQuery`、`CallMsg` |

`ethereum` 这个包名很容易和仓库名混淆——它其实是 go-ethereum 的"接口定义"包，`FilterQuery` 和 `CallMsg` 都在里面，不在 `ethclient` 里。

两个高频转换必须形成肌肉记忆：

```go
// 地址：RPC 返回的是全小写，比较前统一走 common.Address，别比字符串
addr := common.HexToAddress("0xA0b8...eB48")
addr.Hex()                        // -> 带 EIP-55 校验和的大小写形式
common.BytesToAddress(topic.Bytes())  // 从 32 字节 topic 里取低 20 字节

// 金额：链上永远是 *big.Int，展示时才转 big.Float
new(big.Float).Quo(new(big.Float).SetInt(raw), scale)
```

## 工程坑（全部带实测数据）

以下每条都在 2026-12-16 对 `https://ethereum-rpc.publicnode.com`（实测 `web3_clientVersion` = `reth/v2.12.1-749867f/x86_64-unknown-linux-gnu`）验证过。

### 免费端点的三条历史边界互不相同

同一个端点，三种查询能回溯的深度完全不同：

| 查询 | 可回溯边界 | 越界时的真实报错 |
| --- | --- | --- |
| `eth_getLogs` | **最近 10,000 个区块**（约 33.3 小时，按 12s/块） | HTTP **403** + `Archive requests require a personal token. Get one at: https://www.allnodes.com/publicnode` |
| 区块体 `eth_getBlockByNumber` | 早到 **15,500,000** 块 | `pruned history unavailable: requested 15499999, earliest available 15500000`（`code: 4444`，HTTP **200**） |
| 历史状态 `eth_call` / `eth_getStorageAt` @ 旧区块 | 仅最近约 **100 块**（`@head-1`…`@head-100` 通，`@head-200` 起拒） | HTTP **403** + 同上 archive 消息 |

边界是**精确**的：二分实测 `head-10000` 通、`head-10001` 拒，且对深层块（`head-20000`）6/6 次稳定拒绝。

> [!IMPORTANT]
> **而且这个边界是移动的。** 对**绝对区块号**做两次二分（间隔 120 秒）：
>
> ```
> 第一轮：最早可查 = 26,633,779   head = 26,643,779   深度 = 10,000
>         邻界校验：26,633,778 拒 / 26,633,779 通 / 26,633,780 通
> 第二轮：最早可查 = 26,633,790   head = 26,643,790   深度 = 10,000
> ```
>
> head 前进 11 块，绝对边界同步前进 11 块，深度恒定 10,000。**而第一轮里查得到的 26,633,779，两分钟后已经查不到了。** 按 12s/块算，边界每分钟移动约 5 块。这有三个直接后果：贴边查询会在**一次运行的过程中**从"能查"变成"不能查"；滑出窗口的块**永久查不到，重试无效**；断点续传不能假设"上次读过所以还能再读"。

第三行最反直觉：**区块 15,500,000 的区块体取得到（285 笔交易），但在该区块上执行 `eth_call` 会被拒。** 有区块数据 ≠ 有历史状态，后者需要归档节点。

第三行最反直觉：**区块 15,500,000 的区块体取得到（285 笔交易），但在该区块上执行 `eth_call` 会被拒。** 有区块数据 ≠ 有历史状态，后者需要归档节点。

> [!WARNING]
> **这条边界直接决定了 S5 那个"全链 USDC 数据集"怎么做。** USDC 2018 年上线，至今约 2,056 万个区块；**publicnode 这类免费全节点只给最近 1 万个，用它回填历史不成立**。但"免费就不能回填"也不对——免费的**归档**端点可以，实测 tenderly 按密度自适应分页约 **24,536 次请求 / 单线程 13.8 小时**，drpc 因 100 块硬上限要 205,613 次 / 73 小时（分段算术与密度剖面见[后端 API 篇 §3](<../后端 API.md>)）。真正的约束是**存储**：全链约 3.38 亿条 Transfer、原始 JSON 约 215 GB。三条路：① 索引器从第一天就持续跑，自己攒数据；② 用免费归档端点按天回填（可行，但要断点续传）；③ 用现成的数据集（Dune/The Graph）或只存聚合值。

### 403 有两种，只有一种该重试

本节第一版写的结论是「近期区块有 **5%–10% 概率**收到假的 archive 报错」，依据是这批采样（每档 20 次相同请求）：

| 请求跨度 | 成功 | 403 | 延迟中位 | 延迟 p95 |
| --- | --- | --- | --- | --- |
| 1 块 | 19/20 | 1/20 | 0.68s | 1.01s |
| 50 块 | 18/20 | **2/20** | 1.10s | 2.48s |
| 200 块 | 19/20 | 1/20 | 2.53s | 3.29s |

**那个比例后来没能复现，现予撤回。** 之后三批独立采样：

| 批次 | 深度 | 请求数 | archive 报错 |
| --- | --- | --- | --- |
| 复核批 A | `head-30` … `head-100` | 76 | **0** |
| 复核批 B | `head-30` / `head-5000` / `head-9900` 各 20 | 60 | **0** |
| 复核批 C | `head-9990` / `head-10001` / `head-20000` | 48 | **48（100%）** |

窗口内累计 186 次采样零误报；若真实误报率是 5%，76 次全过的概率约 2%，10% 则约 0.03%。所以「窗口内高频误报」不成立。而批 C 里 `head-9990` 的 100% 失败**根本不是误报**——它是真越界，原因就是上一节那条[「三条历史边界」里的移动边界](<#免费端点的三条历史边界互不相同>)：查询区间的 `fromBlock` 落在 `head-10000` 附近，探针跑几分钟 head 前进十几块，区间就整体滑出窗口了。

**判据不是"看是否稳定失败"（第一版这么写，也撤回），而是拿新鲜的 head 算深度：**

```go
// 收到 archive 类 403 时，先问当前 head，再决定重试还是放弃
head, herr := client.BlockNumber(ctx) // eth_blockNumber
if herr == nil && head > target+10000 {
    // 真越界，而且是永久的：这个块已经滑出保留窗口。
    // 重试一万次也不会成功——要换归档端点，或者认了这段数据拿不到。
} else {
    // 窗口内却报 archive，才是值得重试的偶发错误
}
```

无差别重试加退避仍然是**默认正确**的做法（§4 代码里就是这么做的，那次运行 `重试=1` 确实靠它活了下来，而且那次扫的是最近 1000 块、远在窗口内，属真偶发）。但要清楚它救不了贴边越界——那种情况需要的是换端点，不是再试一次。**别把重试当成对"数据永久不可得"的解药**，那会让你的索引器在边界上无限空转。

### 分页块大小：体积与延迟的实测权衡

单条日志的 JSON 体积恒定 **636 字节**，所以响应大小基本由日志条数决定：

| 跨度 | 响应体积 | 日志条数 | 每块均 | 延迟中位 |
| --- | --- | --- | --- | --- |
| 50 块 | 4.2 MB | 6,990 | 139.8 | ~1.1s |
| 200 块 | 12.6 MB | 20,713 | 103.6 | 2.53s |
| 500 块 | 28.7 MB | 47,270 | 94.5 | — |
| 1,000 块 | 53.9 MB | 88,916 | 88.9 | — |
| 2,000 块 | **109.8 MB** | 181,061 | 90.5 | — |
| 5,000 块 | **251.1 MB** | 414,074 | 82.8 | — |

一次拉 5,000 块会得到 **251 MB** 的单个 HTTP 响应。默认 HTTP 客户端、`json.Unmarshal` 到内存、或者任何中间代理都可能在这一步崩掉。**`chunk = 200` 是实测下来比较舒服的值**：单页 11–17 MB、2.5s 左右返回（上表 200 块那行是 12.6 MB / 20,713 条，另一批实测 11.2 MB / 17,082 条，§4 那次运行的各页则在 14,819–26,726 条之间——**同一跨度不同窗口能差 50%**，别把任一次当定值）。

这个 2.5s 是**那一批**的中位数。同一端点、同一 200 块跨度、同一天，另外两批实测到 3.13s 和 3.55s——公共端点是负载均衡的节点池，延迟本身有 ±40% 的波动。**估吞吐量请按上界算**，别拿跑得最快的那次做计划（对比见[后端 API 篇 §3](<../后端 API.md>)）。

注意"每块均"从 139.8 降到 82.8——不是数据变少了，而是短区间更容易撞上密集区块。别用小区间的采样去估总量。

### 地址大小写会静默吃掉数据

RPC 返回的 `address` 字段是**全小写**：

```
0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48     <- eth_getLogs 返回值
0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48     <- 同一个地址的 EIP-55 校验和写法
```

如果你在 Go 里用 `map[string]`、在 SQL 里用 `JOIN`、或者在配置文件里比对地址，大小写不一致会**静默漏配**——不报错，只是数据少了。对策：进内存就转 `common.Address`（Go）或统一 `LOWER()`（SQL），永远不要拿十六进制字符串直接比。

### 代理合约：USDC 的实现藏在非标准槽位

§3 里 USDC 字节码只有 2,186 字节，因为它是代理合约。但**它不用 EIP-1967 标准槽位**：

```go
// EIP-1967 标准实现槽：全零，查不到
client.StorageAt(ctx, usdc, common.HexToHash(
  "0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc"), nil)
// -> 0x0000...0000

// USDC 实际用的是 ZeppelinOS 老槽位 keccak256("org.zeppelinos.proxy.implementation")
client.StorageAt(ctx, usdc, common.HexToHash(
  "0x7050c9e0f4ca769c69bd3a8ef740bc37934f8e2c036e5a723fd8ee048ed3f8c3"), nil)
// -> 0x00000000000000000000000043506849d7c04f9138d1a2050bbf3a0c054402dd
```

实测结果：

| 合约 | EIP-1967 槽 | ZeppelinOS 槽 | 代理本体字节码 | 实现字节码 |
| --- | --- | --- | --- | --- |
| USDC | 全零 | `0x43506849d7c04f9138d1a2050bbf3a0c054402dd` | **2,186 B** | **23,464 B** |
| USDT | 全零 | 全零（不可升级） | — | — |

含义有两层：

1. **依赖 EIP-1967 的工具会认为 USDC 不是代理合约**，包括一些升级检测脚本和 OpenZeppelin Upgrades 插件。判断一个合约是否可升级，不能只查标准槽位。
2. **USDC 可升级、USDT 不可升级**，这是两个最大稳定币在工程上的实质差异，直接关系到你在对账 demo 里怎么评估"发行方能不能单方面改规则"。

写 S3 那个"可升级版本"的 ERC-20 时，用 EIP-1967（现代标准）；读 USDC 时，记住它是历史遗留的非标准槽位。

### 其他

- **`context` 必须带超时。** `context.Background()` 直传给 RPC 调用，节点无响应时程序永久挂住。演练里所有调用都包在 `WithTimeout` 内。
- **`big.Int` 会就地修改。** `total.Add(total, t.Value)` 改的是 `total` 自己。别把 `*big.Int` 当值类型传递，需要不可变时先 `new(big.Int).Set(x)`。
- **判断交易成功只能看 receipt。** `SendTransaction` 返回 `nil` 只代表广播成功。必须 `TransactionReceipt` 拿 `receipt.Status`（1=成功，0=回退），回退的交易照样上链、照样收 gas。
- **`SuggestGasTipCap` 的返回值不可直接信。** 实测 `eth_maxPriorityFeePerGas` 返回 49 wei，而同一时刻 `eth_feeHistory` 的 p50 是 50,000,000 wei，差 102 万倍。要发交易请用 `eth_feeHistory` 自己算，细节见 [JSON-RPC](<../JSON-RPC.md>)。
- **确认数不是固定值。** 演练里用 12 块缓冲。以太坊 PoS 下更严谨的做法是等 epoch 边界上的 finality，而不是数固定块数——见[节点架构](<../../基础主题/节点和客户端/节点架构.md>)。

---

以下 §8 起为 upstream ethereum.org 原页面的资源清单，已做时效修订：**修正了失效重定向**（`godoc.org`→`pkg.go.dev`、`ledgerwatch/erigon`→`erigontech/erigon`、`prysmaticlabs/prysm`→`OffchainLabs/prysm`、`discordapp.com`→`discord.com`），**标注了已归档仓库**，并**剔除了 Merge 之后已无意义或技术已废弃的条目**（Golem 算力市场、Plasma、以太坊矿池、Eth Tweet、Multi Geth）。剔除项在 §15 留有说明，需要考古时再去。

## 智能合约与 Solidity 语言入门 {#getting-started-with-smart-contracts-and-solidity}

**迈出将 Go 与以太坊集成的第一步。**

Go 通常是"读链"的语言；写合约仍用 Solidity，然后用 `abigen` 生成 Go 绑定（**记得加 `--v2`**，v1 的 runtime 包已弃用，详见[高级使用模式](#advanced-use-patterns)）。所以这一节的资料分两类：Solidity 基础，和 Go 侧的合约交互。

还需要补基础？先看本仓库的[智能合约](<../../以太坊技术栈/智能合约/智能合约.md>)和[与智能合约交互](<../../以太坊技术栈/智能合约/与智能合约交互.md>)。

- [区块链解释](https://kauri.io/article/d55684513211466da7f8cc03987607d5/blockchain-explained) — _kauri.io 已转为静态归档站，靠 JS 跳转到旧路径，内容陈旧但可读_
- [了解智能合约](https://kauri.io/article/e4f66c6079e74a4a9b532148d3158188/ethereum-101-part-5-the-smart-contract)
- [编写你的第一个智能合约](https://kauri.io/article/124b7db1d0cf4f47b414f8b13c9d66e2/remix-ide-your-first-smart-contract)
- [学习如何编译和部署 Solidity](https://kauri.io/article/973c5f54c4434bb1b0160cff8c695369/understanding-smart-contract-compilation-and-deployment)
- [Geth 合约教程（官方 wiki）](https://github.com/ethereum/go-ethereum/wiki/Contract-Tutorial) — _讲 `abigen` 生成 Go 绑定，是 Go 侧交互合约的正路_

## 初学者文章和书籍 {#beginner-articles-and-books}

- [电子书：使用 Go 进行以太坊开发](https://goethereumbook.org/) — _系统讲解如何用 Go 开发以太坊应用，这一节里最值得读的一份_
- [Geth 入门](https://medium.com/@tzhenghao/getting-started-with-geth-c1a30b8d6458) — _Medium 有人机校验，命令行抓取会 403，浏览器可正常打开_
- [用 Go 连接以太坊](https://www.youtube.com/watch?v=-7uChuO_VzM)
- [用 Go 部署以太坊智能合约](https://www.youtube.com/watch?v=pytGqQmDslE)
- [在 Go 中测试和部署以太坊智能合约的分步指南](https://hackernoon.com/a-step-by-step-guide-to-testing-and-deploying-ethereum-smart-contracts-in-go-9fc34b178d78)

## 进阶文章和文档 {#intermediate-articles-and-docs}

- [Geth 文档](https://geth.ethereum.org/docs) — _官方 Go 客户端 Geth 的文档_
- [pkg.go.dev：go-ethereum](https://pkg.go.dev/github.com/ethereum/go-ethereum) — _Go 包文档。原页面写的 `godoc.org` 已弃用并 301 跳转到这里，直接用新地址_
- [Erigon 程序员指南](https://github.com/erigontech/erigon/blob/devel/docs/programmers_guide/guide.md) — _图解状态树、多重证明和交易处理。**原链接的 `ledgerwatch/erigon` 已迁移到 `erigontech/erigon`**_
- [Erigon 与无状态以太坊](https://www.youtube.com/watch?t=394&v=3-Mn7OckSus) — _2020 年 EthCC 3 演讲_
- [Erigon：优化以太坊客户端](https://www.youtube.com/watch?v=CSpc1vZQW2Q) — _2018 年 Devcon 4 演讲，早于 Merge，架构部分仍有参考价值_
- [用 Go 对以太坊上的 Solidity 合约做单元测试](https://medium.com/coinmonks/unit-testing-solidity-contracts-on-ethereum-with-go-3cc924091281)
- [把 Geth 当作库使用的快速参考](https://medium.com/coinmonks/web3-go-part-1-31c68c68e20e)
- [用 Go 和 Geth 在以太坊私有网络上工作](https://myhsts.org/tutorial-learn-how-to-work-with-ethereum-private-network-with-golang-with-geth.php) — _私有网络现在更推荐用 [anvil](<../../以太坊技术栈/开发网络.md>)，这篇当作 Geth 原生方式的参考_
- [用多客户端本地测试网开发和测试 dapp](https://ethereum.org/zh/developers/tutorials/develop-and-test-dapps-with-a-multi-client-local-eth-testnet/) — _Kurtosis 方式，见[开发网络](<../../以太坊技术栈/开发网络.md>)_

## 高级使用模式 {#advanced-use-patterns}

- [Geth 模拟后端（simulated backend）](https://kauri.io/#collections/An%20ethereum%20test%20toolkit%20in%20Go/the-geth-simulated-backend/#_top) — _在进程内跑一条链做测试。**该链接讲的是旧包**：`accounts/abi/bind/backends.SimulatedBackend` 在 v1.17.11 源码里明确标了 `Deprecated: use package github.com/ethereum/go-ethereum/ethclient/simulated instead`，新代码用 `ethclient/simulated.Backend`；也可以直接起 [anvil](<../../以太坊技术栈/开发网络.md>)_
- [原生 dapp：以太坊合约的 Go 绑定](https://github.com/ethereum/go-ethereum/wiki/Native-DApps:-Go-bindings-to-Ethereum-contracts) — _`abigen` 的官方说明。**生成时请加 `--v2`**，理由见下方注记_

> [!WARNING]
> **`abigen` 默认生成的 v1 绑定，其 runtime 包已整体弃用。** v1.17.11 源码 `accounts/abi/bind/old.go` 的包注释原文：
>
> ```go
> // Package bind is the runtime for abigen v1 generated contract bindings.
> // Deprecated: please use github.com/ethereum/go-ethereum/bind/v2
> package bind
> ```
>
> CLI 侧有一个布尔 flag（`cmd/abigen/main.go`）：`--v2` "Generates v2 bindings"，加上它才会走 `abigen.BindV2`，生成的代码依赖 `accounts/abi/bind/v2`。**网上多数 Go + 以太坊教程写的是 v1 用法，照抄会引入一个已弃用的依赖。** 同一次改动里，绑定生成逻辑也从 `bind` 包搬到了 `accounts/abi/abigen`。
- [移动客户端：库与进程内以太坊节点](https://github.com/ethereum/go-ethereum/wiki/Mobile-Clients:-Libraries-and-Inproc-Ethereum-Nodes) — _`geth` 的 mobile 包，如今维护度低_
- [在以太坊应用中使用分布式存储：IPFS 与 Swarm](https://blockchain.dcwebmakers.com/2023-12-22/work-with-distributed-storage-ipfs-and-swarm-in-ethereum.html) — _原链接已重定向到带日期的新路径_
- [基于以太坊和 Quorum 的区块链即服务应用](https://blockchain.dcwebmakers.com/2023-12-22/blockchain-as-a-service-apps-using-ethereum-and-quorum.html) — _同上；Quorum 本身已归档，见 §15_

## Go 项目和工具 {#go-projects-and-tools}

**执行客户端（值得读源码）**

- [Geth（go-ethereum）](https://github.com/ethereum/go-ethereum) — _以太坊官方 Go 实现，也是 `ethclient` 的来源。生态基石，多数 Go 工具的底层_
- [Erigon](https://github.com/erigontech/erigon) — _高性能客户端，专注归档节点；staged-sync 架构对后端工程师最易读，**仓库已从 `ledgerwatch` 迁到 `erigontech`**_
- [go-ethereum 代码分析](https://github.com/ZtesoftCS/go-ethereum-code-analysis) — _Geth 源码的中文审查与分析，读源码时的地图_

**共识客户端**

- [Prysm](https://github.com/OffchainLabs/prysm) — _Go 写的共识客户端。**原链接 `prysmaticlabs/prysm` 已重定向到 `OffchainLabs/prysm`**（Prysmatic Labs 被 Offchain Labs 收购）；文档见 [prysm.offchainlabs.com/docs](https://prysm.offchainlabs.com/docs/)_

**库与工具**

- [go-ethereum-hdwallet](https://github.com/miguelmota/go-ethereum-hdwallet) — _Go 实现的 HD（分层确定性）钱包派生。**注意：任何涉及私钥的代码都要自己审计，别把生产资金交给不熟悉的库**_
- [goether](https://github.com/everFinance/goether) — _轻量以太坊钱包与实用工具_
- [Covalent Go SDK](https://github.com/covalenthq/covalent-api-sdk-go) — _通过 Covalent 访问 200+ 条链的数据；属于第三方数据服务而非节点库，选型见[后端 API](<../后端 API.md>)_
- [Geth 轻客户端](https://github.com/zsfelfoldi/go-ethereum/wiki/Geth-Light-Client) — _轻量级以太坊子协议的 Geth 实现，与[轻客户端](<../../基础主题/节点和客户端/轻客户端.md>)概念对应_

寻找更多资源？请查看 [ethereum.org/developers](https://ethereum.org/zh/developers/)。

## Go 社区贡献者 {#go-community-contributors}

给 Go 客户端提 PR 是[《Web3 职业规划》第二节](<../../Web3 职业规划.md>)说的"唯一不需要雇主批准你国籍的身份积累路径"。入口按活跃度排序：

- [Geth Discord](https://discord.com/invite/nthXNEv) — _原链接 `discordapp.com` 已重定向到 `discord.com`。Geth 的主要讨论与派活场所_
- [以太坊 StackExchange](https://ethereum.stackexchange.com/) — _有人机校验，浏览器可访问_
- [Gophers Slack](https://gophers.slack.com/) — _`#ethereum` 频道。原邀请链接 `invite.slack.golangbridge.org` 返回 403，需从 [invite.slack.golangbridge.org](https://invite.slack.golangbridge.org/) 用浏览器申请_
- Gitter 频道（**Gitter 已进入维护模式**，多数讨论迁往 Discord，下列链接仍可打开但活跃度低）：[ethereum/go-ethereum](https://app.gitter.im/#/room/#ethereum_go-ethereum:gitter.im) · [ethereum/home](https://app.gitter.im/#/room/#ethereum_home:gitter.im) · [ethereum/light-client](https://app.gitter.im/#/room/#ethereum_light-client:gitter.im)

## 其他汇总列表 {#other-aggregated-lists}

- [Awesome Ethereum](https://github.com/btomashvili/awesome-ethereum)
- [ConsenSys：以太坊开发者工具权威列表](https://github.com/ConsenSys/ethereum-developer-tools-list) — _**该仓库已归档**（GitHub 实测标记 archived），内容停留在归档时点，当作历史快照用；Web 版已迁至 [web.archive.org 快照](https://web.archive.org/web/2023/https://media.consensys.net/an-definitive-list-of-ethereum-developer-tools-2159ce865974)_

## 附：从原清单剔除的条目及原因 {#removed-items}

以下条目在 upstream 页面里存在，但 2026 年已无学习价值，从正文剔除。**没有删除信息，只是搬到这里并说明原因**，需要考古时可查：

| 原条目 | 剔除原因 |
| --- | --- |
| [Quorum](https://github.com/Consensys-inc-archive/quorum) | **GitHub 实测已归档**，仓库名直接带 `inc-archive`。许可链实现，与公共以太坊学习路径无关 |
| [open-ethereum-pool](https://github.com/sammy007/open-ethereum-pool) | **GitHub 实测已归档**，且以太坊 2022 年 Merge 后已无 PoW 挖矿，矿池代码是纯历史 |
| [Plasma MVP（Go）](https://github.com/kyokan/plasma) | Plasma 扩容路线已被 rollup（乐观/零知识汇总）取代，仓库虽未归档但技术已废弃。要学扩容请读[扩容](<../../进阶/扩容/扩容.md>) |
| [Golem](https://github.com/golemfactory/golem) | 去中心化算力市场，与以太坊客户端开发无关；项目自身早已转向 GLM 代币，原 Go 代码库不再维护 |
| [Eth Tweet](https://github.com/yep/eth-tweet) | 2017 年前后的教学玩具（"链上微博"），无当前参考价值 |
| [Multi Geth](https://github.com/multi-geth/multi-geth) | 多网络 Geth 分支，其功能已并入 go-ethereum 主线；仓库虽未归档但已停止独立演进 |

判据说明：**"已归档"是 GitHub API/页面的客观标记**（本文标注的三处均实测确认）；**"技术已废弃"是基于协议演进的判断**（Plasma→rollup、PoW 矿池→Merge），这类仓库可能仍显示"活跃"，因为归档需要维护者主动操作。两者在表里分开写了，没有混为一谈。

## 相关主题 {#related-topics}

- [JSON-RPC](<../JSON-RPC.md>) — `ethclient` 的每个方法对应的底层协议，本篇 §5 是它的 Go 视图
- [后端 API](<../后端 API.md>) — 节点服务商怎么选、各语言库现状
- [开发网络](<../../以太坊技术栈/开发网络.md>) — 本地起 anvil，不花真 gas 调试
- [ERC-20：同质化代币](<../../进阶/标准/代币标准/ERC-20：同质化代币.md>) — USDC 就是 ERC-20，本篇演练的合约标准
- [Rust](<Rust.md>) · [Java](<Java.md>) · [JavaScript](<JavaScript.md>) — 其他语言的对应篇目
