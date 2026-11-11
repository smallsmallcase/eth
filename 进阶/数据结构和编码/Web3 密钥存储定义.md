---
title: "Web3 秘密存储定义"
description: "Web3 秘密存储（keystore）第 3 版格式的正式定义：密钥派生、MAC 校验、加密参数与测试向量。"
lang: zh
sidebarDepth: 2
---

> **本文要点**
> - 秘密存储（keystore）文件把账户私钥用密码加密后存成 JSON，本文是第 3 版格式的定义
> - 密码经 KDF（最低要求支持 PBKDF2）派生出密钥，再用 MAC 校验密码是否正确
> - 密文用对称算法解密，最低要求 AES-128-CTR，算法密钥取派生密钥最左 16 字节
> - 文件按 UUID 命名存放在 keystore 目录，不直接暴露账户地址
> - 附 PBKDF2-SHA-256 和 Scrypt 两组完整测试向量

要让应用在以太坊上运行，可以使用 web3.js 库提供的 web3 对象。它在底层通过 RPC 调用与本地节点通信；[web3](https://github.com/ethereum/web3.js/) 可以配合任何暴露了 RPC 层的以太坊节点使用。

`web3` 包含 `eth` 对象，即 web3.eth。

```js
var fs = require("fs")
var recognizer = require("ethereum-keyfile-recognizer")

fs.readFile("keyfile.json", (err, data) => {
  var json = JSON.parse(data)
  var result = recognizer(json)
})

/** 结果
 *               [ 'web3', 3 ]   Web3 (v3) 密钥文件
 *  [ 'ethersale', undefined ]   Ethersale 密钥文件
 *                        null     无效的密钥文件
 */
```

本文档介绍 Web3 秘密存储定义的**第 3 版**。

## 定义 {#definition}

文件的实际编解码与第 1 版基本一致，只是加密算法不再固定为 AES-128-CBC（现在最低要求是 AES-128-CTR）。大多数含义和算法与第 1 版相似，除了 `mac`：它是派生密钥左起第二组 16 字节与完整 `ciphertext` 拼接后的 SHA3（Keccak-256）哈希值。

密钥文件直接存放在 `~/.web3/keystore`（类 Unix 系统）或 `~/AppData/Web3/keystore`（Windows）。文件名可以随意取，但好的约定是 `<uuid>.json`：`<uuid>` 是分配给该密钥的 128 位 UUID，作为密钥地址的隐私保护替身。

每个文件都关联一个密码。要派生某个 `.json` 文件的密钥，先把文件密码交给 `kdf` 键描述的密钥派生函数（KDF）；KDF 所需的静态和动态参数写在 `kdfparams` 键里。

所有满足最低合规要求的实现都必须支持 PBKDF2，表示为：

- `kdf`: `pbkdf2`

PBKDF2 的 kdfparams 包括：

- `prf`：必须是 `hmac-sha256`（未来可能扩展）
- `c`：迭代次数
- `salt`：传给 PBKDF 的盐值
- `dklen`：派生密钥长度，必须 >= 32

派生出文件密钥后，应先通过 MAC 验证它：把派生密钥左起第二组 16 字节与 `ciphertext` 键的内容拼接成字节数组，计算该数组的 SHA3（Keccak-256）哈希，即：

```js
KECCAK(DK[16..31] ++ <ciphertext>)
```

（其中 `++` 是拼接运算符）

把结果与 `mac` 键的内容比较；如果不同，应要求提供其他密码（或取消操作）。

验证通过后，用 `cipher` 键指定、`cipherparams` 键参数化的对称加密算法解密密文（文件中的 `ciphertext` 键）。如果派生密钥的大小与算法要求的密钥大小不匹配，应把派生密钥补零后取最右侧的字节作为算法密钥。

所有满足最低合规要求的实现都必须支持 AES-128-CTR 算法，表示为：

- `cipher: aes-128-ctr`

该算法接受以下参数，作为 cipherparams 键的子键提供：

- `iv`：128 位初始化向量

算法密钥取派生密钥最左侧的 16 字节，即 `DK[0..15]`。

创建/加密密钥基本就是上述过程的逆操作。务必确保 `uuid`、`salt` 和 `iv` 是真正的随机数。

除了作为版本「硬」标识的 `version` 字段，实现还可以用 `minorversion` 跟踪对格式的微小、非破坏性变更。

## 测试向量 {#test-vectors}

详情：

- `Address`: `008aeeda4d805471df9b2a5b0f38a0c3bcba786b`
- `ICAP`: `XE542A5PZHH8PYIZUBEJEO0MFWRAPPIL67`
- `UUID`: `3198bc9c-6672-5ab3-d9954942343ae5b6`
- `Password`: `testpassword`
- `Secret`: `7a28b5ba57c53603b0b07b56bba752f7784bf506fa95edc395f5cf6c7514fe9d`

### PBKDF2-SHA-256 {#pbkdf2-sha-256}

使用 `AES-128-CTR` 和 `PBKDF2-SHA-256` 的测试向量。

`~/.web3/keystore/3198bc9c-6672-5ab3-d9954942343ae5b6.json` 的文件内容：

```json
{
  "crypto": {
    "cipher": "aes-128-ctr",
    "cipherparams": {
      "iv": "6087dab2f9fdbbfaddc31a909735c1e6"
    },
    "ciphertext": "5318b4d5bcd28de64ee5559e671353e16f075ecae9f99c7a79a38af5f869aa46",
    "kdf": "pbkdf2",
    "kdfparams": {
      "c": 262144,
      "dklen": 32,
      "prf": "hmac-sha256",
      "salt": "ae3cd4e7013836a3df6bd7241b12db061dbe2c6785853cce422d148a624ce0bd"
    },
    "mac": "517ead924a9d0dc3124507e3393d175ce3ff7c1e96529c6c555ce9e51205e9b2"
  },
  "id": "3198bc9c-6672-5ab3-d995-4942343ae5b6",
  "version": 3
}
```

**中间值**：

`Derived key`: `f06d69cdc7da0faffb1008270bca38f5e31891a3a773950e6d0fea48a7188551`
`MAC Body`: `e31891a3a773950e6d0fea48a71885515318b4d5bcd28de64ee5559e671353e16f075ecae9f99c7a79a38af5f869aa46`
`MAC`: `517ead924a9d0dc3124507e3393d175ce3ff7c1e96529c6c555ce9e51205e9b2`
`Cipher key`: `f06d69cdc7da0faffb1008270bca38f5`

### Scrypt {#scrypt}

使用 AES-128-CTR 和 Scrypt 的测试向量：

```json
{
  "crypto": {
    "cipher": "aes-128-ctr",
    "cipherparams": {
      "iv": "740770fce12ce862af21264dab25f1da"
    },
    "ciphertext": "dd8a1132cf57db67c038c6763afe2cbe6ea1949a86abc5843f8ca656ebbb1ea2",
    "kdf": "scrypt",
    "kdfparams": {
      "dklen": 32,
      "n": 262144,
      "p": 1,
      "r": 8,
      "salt": "25710c2ccd7c610b24d068af83b959b7a0e5f40641f0c82daeb1345766191034"
    },
    "mac": "337aeb86505d2d0bb620effe57f18381377d67d76dac1090626aa5cd20886a7c"
  },
  "id": "3198bc9c-6672-5ab3-d995-4942343ae5b6",
  "version": 3
}
```

**中间值**：

`Derived key`: `7446f59ecc301d2d79bc3302650d8a5cedc185ccbb4bf3ca1ebd2c163eaa6c2d`
`MAC Body`: `edc185ccbb4bf3ca1ebd2c163eaa6c2ddd8a1132cf57db67c038c6763afe2cbe6ea1949a86abc5843f8ca656ebbb1ea2`
`MAC`: `337aeb86505d2d0bb620effe57f18381377d67d76dac1090626aa5cd20886a7c`
`Cipher key`: `7446f59ecc301d2d79bc3302650d8a5c`

## 与第 1 版的变更 {#alterations-from-v2}

此版本修复了[这里](https://github.com/ethereum/homestead-guide/blob/master/old-docs-for-reference/go-ethereum-wiki.rst/Passphrase-protected-key-store-spec.rst)发布的第 1 版规范中的几处不一致：

- 大小写混乱且不统一（scrypt 小写、Kdf 混合大小写、MAC 大写）
- 地址字段没有必要，还损害隐私
- `Salt` 本质上是密钥派生函数的参数，应跟 KDF 关联，而不是跟加密算法整体关联
- _SaltLen_ 多余（从 Salt 本身就能得到长度）
- 密钥派生函数可配置，加密算法却被硬性指定
- `Version` 本质是数字却写成字符串（字符串能做结构化版本控制，但对极少变更的配置文件格式来说超出了需要）
- `KDF` 和 `cipher` 概念上是同级，组织方式却不同
- `MAC` 的计算对象是一段与空白无关的数据（！）

格式修改后，下面这个文件与前述链接页面中的示例功能等价：

```json
{
  "crypto": {
    "cipher": "aes-128-cbc",
    "ciphertext": "07533e172414bfa50e99dba4a0ce603f654ebfa1ff46277c3e0c577fdc87f6bb4e4fe16c5a94ce6ce14cfa069821ef9b",
    "cipherparams": {
      "iv": "16d67ba0ce5a339ff2f07951253e6ba8"
    },
    "kdf": "scrypt",
    "kdfparams": {
      "dklen": 32,
      "n": 262144,
      "p": 1,
      "r": 8,
      "salt": "06870e5e6a24e183a5c807bd1c43afd86d573f7db303ff4853d135cd0fd3fe91"
    },
    "mac": "8ccded24da2e99a11d48cda146f9cc8213eb423e2ea0d8427f41c3be414424dd",
    "version": 1
  },
  "id": "0498f19a-59db-4d54-ac95-33901b4f1870",
  "version": 2
}
```

## 与第 2 版的变更 {#alterations-from-v2-2}

第 2 版是一个早期 C++ 实现，存在一些错误。与该版本相比，所有基本要素保持不变。
