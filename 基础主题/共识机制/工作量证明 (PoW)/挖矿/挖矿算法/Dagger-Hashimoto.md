---
title: Dagger-Hashimoto
description: "深入了解 Dagger-Hashimoto 算法。"
lang: zh
---

> **本文要点**
> - Dagger-Hashimoto 是以太坊挖矿算法的最初研究实现与规范，主网上线前已被 Ethash 取代
> - 设计目标：抗 ASIC、轻客户端可高效验证；额外修改后还可要求全链存储
> - 用 Dagger 算法生成大型 DAG 数据集：挖矿必须存下它，验证只需重算一棵小子树
> - 双缓冲让数据集平滑换代，避免全网突然重算带来的 51% 攻击窗口
> - 附录给出数论证明：Lehmer RNG 周期足够长，模幂哈希的碰撞率足够低

Dagger-Hashimoto 是以太坊挖矿算法的最初研究实现与规范，后来被 [Ethash](挖矿算法.md#ethash) 取代。2022 年 9 月 15 日[合并](https://ethereum.org/zh/roadmap/merge/)完成后，挖矿彻底关闭，以太坊改用[权益证明（PoS）](../../../权益证明%20(PoS)/权益证明%20(PoS).md)机制保障安全。本页面仅供历史参考——此处的信息不再适用于合并后的以太坊。

## 前提条件 {#prerequisites}

建议先阅读[工作量证明（PoW）共识](../../工作量证明%20(PoW).md)、[挖矿](../挖矿.md)和[挖矿算法](挖矿算法.md)。

## Dagger-Hashimoto {#dagger-hashimoto}

Dagger-Hashimoto 有两个设计目标：

1.  **抗 ASIC**：为这个算法制造专用硬件，收益应尽可能小。
2.  **轻客户端可验证性**：轻客户端应能高效地验证区块。

再加一些修改，还能实现第三个目标，代价是更高的复杂度：

**全链存储**：挖矿应要求存储完整的区块链状态。由于以太坊状态树结构不规则，预计可以做一些修剪（尤其针对一些常用合约），但我们希望尽量减少这种情况。

## DAG 生成 {#dag-generation}

下面用 Python 定义算法代码。首先是 `encode_int`，把指定精度的无符号整数编码为字符串，以及它的逆运算：

```python
NUM_BITS = 512

def encode_int(x):
    "Encode an integer x as a string of 64 characters using a big-endian scheme"
    o = ''
    for _ in range(NUM_BITS / 8):
        o = chr(x % 256) + o
        x //= 256
    return o

def decode_int(s):
    "Unencode an integer x from a string using a big-endian scheme"
    x = 0
    for c in s:
        x *= 256
        x += ord(c)
    return x
```

接着假设 `sha3` 是一个接受整数、输出整数的函数，`dbl_sha3` 是双重 SHA-3 函数。如果要把这份参考代码落地为实现，请使用：

```python
from pyethereum import utils
def sha3(x):
    if isinstance(x, (int, long)):
        x = encode_int(x)
    return decode_int(utils.sha3(x))

def dbl_sha3(x):
    if isinstance(x, (int, long)):
        x = encode_int(x)
    return decode_int(utils.sha3(utils.sha3(x)))
```

### 参数 {#parameters}

算法使用的参数如下：

```python
SAFE_PRIME_512 = 2**512 - 38117     # 小于 2**512 的最大安全素数

params = {
      "n": 4000055296 * 8 // NUM_BITS,  # 数据集的大小（4 GB）；必须是 65536 的倍数
      "n_inc": 65536,                   # 每个周期 n 值的增量；必须是 65536 的倍数
                                        # 当 epochtime=20000 时，每年增长 882 MB
      "cache_size": 2500,               # 轻客户端缓存的大小（可由轻
                                        # 客户端选择；不属于算法规范的一部分）
      "diff": 2**14,                    # 难度（在区块评估期间调整）
      "epochtime": 100000,              # 以区块为单位的 epoch 长度（数据集更新的频率）
      "k": 1,                           # 一个节点的父节点数量
      "w": w,                          # 用于模幂哈希处理
      "accesses": 200,                  # hashimoto 期间的数据集访问次数
      "P": SAFE_PRIME_512               # 用于哈希处理和随机数生成的安全素数
}
```

这里 `P` 是精心挑选的素数，`log₂(P)` 略小于 512，对应我们一直用来表示数字的 512 位。注意：实际上只需存储 DAG 的后半部分，所以真实的 RAM 需求从 1 GB 起步，并以每年 441 MB 的速度增长。

### Dagger 图构建 {#dagger-graph-building}

Dagger 图构建原语定义如下：

```python
def produce_dag(params, seed, length):
    P = params["P"]
    picker = init = pow(sha3(seed), params["w"], P)
    o = [init]
    for i in range(1, length):
        x = picker = (picker * init) % P
        for _ in range(params["k"]):
            x ^= o[x % i]
        o.append(pow(x, params["w"], P))
    return o
```

它从单个节点 `sha3(seed)` 开始建图，再基于随机选取的先前节点逐个添加新节点。创建新节点时，先对种子做模幂运算，随机选出一些小于 `i` 的索引（即上面的 `x % i`），取这些索引处的节点值参与计算，为 `x` 得到一个新值；再把它送入一个基于 XOR 的小型工作量证明函数，最终生成图在索引 `i` 处的值。这样设计是为了强制对 DAG 的顺序访问：不知道当前值，就无法确定下一个要访问的 DAG 值。最后，模幂运算对结果再做一次哈希。

该算法依赖数论中的几个结论，讨论见文末附录。

## 轻客户端评估 {#light-client-evaluation}

上面的图构建方式，让每个节点都可以只计算一小棵子树、只用少量辅助内存就重建出来。注意当 k=1 时，子树就是一条向上延伸到 DAG 首个元素的值链。

DAG 的轻客户端计算函数如下：

```python
def quick_calc(params, seed, p):
    w, P = params["w"], params["P"]
    cache = {}

    def quick_calc_cached(p):
        if p in cache:
            pass
        elif p == 0:
            cache[p] = pow(sha3(seed), w, P)
        else:
            x = pow(sha3(seed), (p + 1) * w, P)
            for _ in range(params["k"]):
                x ^= quick_calc_cached(x % p)
            cache[p] = pow(x, w, P)
        return cache[p]

    return quick_calc_cached(p)
```

本质上，它就是上述算法的改写：去掉遍历整个 DAG 的循环，把对早期节点的查找换成递归调用或缓存查找。注意 k=1 时缓存并非必需；不过进一步的优化会预先算出 DAG 的前几千个值，作为静态缓存保留。这部分实现见附录。

## DAG 的双缓冲 {#double-buffer}

全节点客户端使用[双缓冲（double buffer）](https://wikipedia.org/wiki/Multiple_buffering)，同时维护按上述公式生成的两个 DAG。思路是：每隔 `epochtime` 个区块生成一个新 DAG，但客户端不用最新生成的，而用前一个。好处是 DAG 可以随时间平滑换代，不必让矿工在某个时刻突然重算全部数据。否则，每隔固定时间链的处理就会骤然变慢，中心化程度急剧上升——在重算完成前的几分钟里，甚至存在 51% 攻击的风险。

生成「计算区块工作量所需 DAG 集合」的算法如下：

```python
def get_prevhash(n):
    from pyethereum.blocks import GENESIS_PREVHASH
    from pyethereum import chain_manager
    if n <= 0:
        return hash_to_int(GENESIS_PREVHASH)
    else:
        prevhash = chain_manager.index.get_block_by_number(n - 1)
        return decode_int(prevhash)

def get_seedset(params, block):
    seedset = {}
    seedset["back_number"] = block.number - (block.number % params["epochtime"])
    seedset["back_hash"] = get_prevhash(seedset["back_number"])
    seedset["front_number"] = max(seedset["back_number"] - params["epochtime"], 0)
    seedset["front_hash"] = get_prevhash(seedset["front_number"])
    return seedset

def get_dagsize(params, block):
    return params["n"] + (block.number // params["epochtime"]) * params["n_inc"]

def get_daggerset(params, block):
    dagsz = get_dagsize(params, block)
    seedset = get_seedset(params, block)
    if seedset["front_hash"] <= 0:
        # 不可能有后备缓冲区，只需创建前置缓冲区
        return {"front": {"dag": produce_dag(params, seedset["front_hash"], dagsz),
                          "block_number": 0}}
    else:
        return {"front": {"dag": produce_dag(params, seedset["front_hash"], dagsz),
                          "block_number": seedset["front_number"]},
                "back": {"dag": produce_dag(params, seedset["back_hash"], dagsz),
                         "block_number": seedset["back_number"]}}
```

## Hashimoto {#hashimoto}

Hashimoto 最初的思路是把区块链本身当数据集：从链上选出 N 个索引，收集这些索引处的交易，对数据做 XOR，再返回结果的哈希。Thaddeus Dryja 的原始算法（为保持一致已转成 Python）如下：

```python
def orig_hashimoto(prev_hash, merkle_root, list_of_transactions, nonce):
    hash_output_A = sha256(prev_hash + merkle_root + nonce)
    txid_mix = 0
    for i in range(64):
        shifted_A = hash_output_A >> i
        transaction = shifted_A % len(list_of_transactions)
        txid_mix ^= list_of_transactions[transaction] << i
    return txid_mix ^ (nonce << 192)
```

遗憾的是，Hashimoto 虽然算得上内存困难（RAM hard），却依赖 256 位算术，计算开销相当大。Dagger-Hashimoto 的解决办法是：索引数据集时只取最低的 64 位。

```python
def hashimoto(dag, dagsize, params, header, nonce):
    m = dagsize / 2
    mix = sha3(encode_int(nonce) + header)
    for _ in range(params["accesses"]):
        mix ^= dag[m + (mix % 2**64) % m]
    return dbl_sha3(mix)
```

外层使用双重 SHA-3，带来一种「零数据、近乎即时」的预验证：只需检查是否提供了正确的中间值。这层外部工作量证明对 ASIC 很友好、强度也不高，它的存在是为了抬高 DDoS 攻击的门槛——想造出一个不会被立即拒绝的区块，至少得先完成这点工作。轻客户端版本如下：

```python
def quick_hashimoto(seed, dagsize, params, header, nonce):
    m = dagsize // 2
    mix = sha3(nonce + header)
    for _ in range(params["accesses"]):
        mix ^= quick_calc(params, seed, m + (mix % 2**64) % m)
    return dbl_sha3(mix)
```

## 挖矿与验证 {#mining-and-verifying}

现在把各部分整合成完整的挖矿算法：

```python
def mine(daggerset, params, block):
    from random import randint
    nonce = randint(0, 2**64)
    while 1:
        result = hashimoto(daggerset, get_dagsize(params, block),
                           params, decode_int(block.prevhash), nonce)
        if result * params["diff"] < 2**256:
            break
        nonce += 1
        if nonce >= 2**64:
            nonce = 0
    return nonce
```

验证算法：

```python
def verify(daggerset, params, block, nonce):
    result = hashimoto(daggerset, get_dagsize(params, block),
                       params, decode_int(block.prevhash), nonce)
    return result * params["diff"] < 2**256
```

对轻客户端友好的验证：

```python
def light_verify(params, header, nonce):
    seedset = get_seedset(params, block)
    result = quick_hashimoto(seedset["front_hash"], get_dagsize(params, block),
                             params, decode_int(block.prevhash), nonce)
    return result * params["diff"] < 2**256
```

另外注意，Dagger-Hashimoto 对区块头有两条额外要求：

- 区块头必须同时包含 nonce 和 SHA-3 之前的中间值，双层验证才能起作用
- 区块头必须在某处存储当前种子集的 SHA-3 哈希

## 延伸阅读 {#further-reading}

_知道对你有帮助的社区资源吗？编辑本页面并添加它！_

## 附录 {#appendix}

如前所述，DAG 生成所用的随机数生成器（RNG）依赖数论中的一些结论。第一，保证 `picker` 变量背后的 Lehmer RNG 周期足够长；第二，证明从 `x ∈ [2,P-2]` 出发时，`pow(x,3,P)` 不会把 `x` 映射到 `1` 或 `P-1`；第三，证明把 `pow(x,3,P)` 当作哈希函数时，碰撞率很低。

### Lehmer 随机数生成器 {#lehmer-random-number}

`produce_dag` 并不要求生成无偏的随机数，但有一个潜在威胁：`seed**i % P` 可能只取少数几个值。看出这一规律的矿工会占便宜，没看出来的则吃亏。

为避免这种情况，我们借用数论中的一个结论。[安全素数（safe prime）](https://en.wikipedia.org/wiki/Safe_prime)指满足「`(P-1)/2` 也是素数」的素数 `P`。[乘法群](https://en.wikipedia.org/wiki/Multiplicative_group_of_integers_modulo_n) `ℤ/nℤ` 中成员 `x` 的_阶（order）_，是满足下式的最小 `m`：`xᵐ mod P ≡ 1`。

基于这些定义，可以得出：

> 观察 1：设 `x` 是安全素数 `P` 的乘法群 `ℤ/Pℤ` 的成员。若 `x mod P ≠ 1 mod P` 且 `x mod P ≠ P-1 mod P`，则 `x` 的阶要么是 `P-1`，要么是 `(P-1)/2`。

_证明_：因为 `P` 是安全素数，由[拉格朗日定理](https://en.wikipedia.org/wiki/Lagrange%27s_theorem_%28group_theory%29)，`x` 的阶只能是 `1`、`2`、`(P-1)/2` 或 `P-1`。

阶不能是 `1`：根据费马小定理，`x^(P-1) mod P ≡ 1`，因此 `x` 必须是 `ℤ/nℤ` 中唯一的乘法单位元，而我们假设了 `x ≠ 1`，矛盾。

阶也不能是 `2`，除非 `x = P-1`，否则会与 `P` 是素数的前提矛盾。

由上述命题可知，迭代 `(picker * init) % P` 的循环长度至少为 `(P-1)/2`：我们选的 `P` 是接近 2 的高次幂的安全素数，而 `init` 落在区间 `[2,2**256+1]` 内。以 `P` 的量级，完全不必担心模幂运算出现循环。

给 DAG 第一个单元格（变量 `init`）赋值时，我们计算 `pow(sha3(seed) + 2, 3, P)`。乍看之下，这并不能保证结果既不是 `1` 也不是 `P-1`。但由于 `P` 是安全素数，观察 1 还有一个推论，提供了额外保证：

> 观察 2：设 `x` 是安全素数 `P` 的乘法群 `ℤ/Pℤ` 的成员，`w` 为自然数。若 `x mod P ≠ 1 mod P` 且 `x mod P ≠ P-1 mod P`，以及 `w mod P ≠ P-1 mod P` 且 `w mod P ≠ 0 mod P`，则 `xʷ mod P ≠ 1 mod P` 且 `xʷ mod P ≠ P-1 mod P`。

### 模幂运算作为哈希函数 {#modular-exponentiation}

对某些 `P` 和 `w` 的取值，`pow(x, w, P)` 可能碰撞严重。例如 `pow(x,9,19)` 只能取 `{1,18}` 两个值。

既然 `P` 是素数，就可以用下面的结论为模幂哈希挑选合适的 `w`：

> 观察 3：设 `P` 为素数。`w` 与 `P-1` 互素，当且仅当对 `ℤ/Pℤ` 中所有 `a`、`b`：`aʷ mod P ≡ bʷ mod P` 当且仅当 `a mod P ≡ b mod P`。

因此，只要 `P` 是素数且 `w` 与 `P-1` 互素，就有 `|{pow(x, w, P) : x ∈ ℤ}| = P`——这个哈希函数的碰撞率低到了极限。

在我们选定 `P` 为安全素数的特殊情况下，`P-1` 的因子只有 1、2、`(P-1)/2` 和 `P-1`。由于 `P` > 7，3 与 `P-1` 互素，所以 `w=3` 满足上述命题。

## 更高效的基于缓存的评估算法 {#cache-based-evaluation}

```python
def quick_calc(params, seed, p):
    cache = produce_dag(params, seed, params["cache_size"])
    return quick_calc_cached(cache, params, p)

def quick_calc_cached(cache, params, p):
    P = params["P"]
    if p < len(cache):
        return cache[p]
    else:
        x = pow(cache[0], p + 1, P)
        for _ in range(params["k"]):
            x ^= quick_calc_cached(cache, params, x % p)
        return pow(x, params["w"], P)

def quick_hashimoto(seed, dagsize, params, header, nonce):
    cache = produce_dag(params, seed, params["cache_size"])
    return quick_hashimoto_cached(cache, dagsize, params, header, nonce)

def quick_hashimoto_cached(cache, dagsize, params, header, nonce):
    m = dagsize // 2
    mask = 2**64 - 1
    mix = sha3(encode_int(nonce) + header)
    for _ in range(params["accesses"]):
        mix ^= quick_calc_cached(cache, params, m + (mix & mask) % m)
    return dbl_sha3(mix)
```
