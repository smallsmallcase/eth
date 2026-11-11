---
title: "递归长度前缀 (RLP) 序列化"
description: "以太坊执行层 RLP 编码的定义、编码规则与解码过程。"
lang: zh
sidebarDepth: 2
---

> **本文要点**
> - RLP 是执行层的主要序列化方法：只编码结构，把任意嵌套的二进制数组变成省空间的字节流
> - 编码按首字节分五档：单字节、短字符串、长字符串、短列表、长列表
> - 正整数用无前导零的大端序最短表示，整数 0 等同于空字节数组
> - 解码只看前缀就能确定数据类型、长度和偏移量

递归长度前缀（Recursive Length Prefix, RLP）序列化在以太坊执行客户端中广泛使用，它以省空间的格式标准化了节点之间的数据传输。RLP 的设计目标是编码任意嵌套的二进制数据数组，是执行层序列化对象的主要编码方法。它只负责编码结构；除正整数外，特定数据类型（如字符串、浮点数）的编码交给上层协议。正整数必须表示为无前导零的大端序二进制（因此整数 0 等同于空字节数组）；任何使用 RLP 的上层协议都必须把带前导零的反序列化正整数视为无效。

更多信息见[以太坊黄皮书（附录 B）](https://ethereum.github.io/yellowpaper/paper.pdf#page=19)。

要用 RLP 编码字典，推荐两种规范形式：

- 使用 `[[k1,v1],[k2,v2]...]`，键按字典序排列
- 像[以太坊](https://ethereum.org/zh/)那样，用更高层的帕特里夏树（Patricia Tree）编码

## 定义 {#definition}

RLP 编码函数接受一个「项目」（item）。项目的定义如下：

- 字符串（即字节数组）是一个项目
- 项目列表是一个项目
- 正整数是一个项目

例如，以下都是项目：

- 空字符串
- 包含单词 "cat" 的字符串
- 包含任意数量字符串的列表
- 更复杂的数据结构，如 `["cat", ["puppy", "cow"], "horse", [[]], "pig", [""], "sheep"]`
- 数字 `100`

注意：本页其余部分说的「字符串」指「若干字节的二进制数据」，不使用特殊编码，也不对字符串内容做任何假设（除了反对非最小正整数的规则）。

RLP 编码规则如下：

- 正整数：先转成能表示该整数的最短大端序字节数组，再按下面的字符串规则编码。
- 单字节且值在 `[0x00, 0x7f]`（十进制 `[0, 127]`）范围内：该字节本身就是它的 RLP 编码。
- 长度 0–55 字节的字符串：一个值为 **0x80**（十进制 128）加上字符串长度的单字节，后跟字符串本身。首字节范围 `[0x80, 0xb7]`（十进制 `[128, 183]`）。
- 超过 55 字节的字符串：首字节为 **0xb7**（十进制 183）加上「字符串长度的二进制表示占几个字节」，然后是字符串长度，再是字符串本身。例如 1024 字节的字符串编码为 `\xb9\x04\x00`（十进制 `185, 4, 0`）后跟该字符串：`0xb9`（183 + 2 = 185）是首字节，后跟表示实际长度的 2 个字节 `0x0400`（十进制 1024）。首字节范围 `[0xb8, 0xbf]`（十进制 `[184, 191]`）。
- 长度达到 2^64 字节或更长的字符串可能无法编码。
- 列表总有效载荷（所有项目 RLP 编码后拼接的长度）为 0–55 字节：首字节为 **0xc0** 加上有效载荷长度，后跟各项目 RLP 编码的拼接。首字节范围 `[0xc0, 0xf7]`（十进制 `[192, 247]`）。
- 列表总有效载荷超过 55 字节：首字节为 **0xf7** 加上「有效载荷长度的二进制表示占几个字节」，然后是有效载荷长度，再是各项目 RLP 编码的拼接。首字节范围 `[0xf8, 0xff]`（十进制 `[248, 255]`）。

简而言之：

| 范围 | 字节 1 | 字节 2 | ... | 字节 9 | 字节 10 | 含义 |
| ----------- | ---------- | ---------- | ---------- | --------------------- | ---------- | ----------------------------------------- |
| `0x00-0x7f` | `0ppppppp` |            |            |                       |            | 单字节字符串                        |
| `0x80-0xb7` | `10nnnnnn` | `pppppppp` | `...`      |                       |            | 短字符串（0-55 字节）                 |
| `0xb8-0xbf` | `10111NNN` | `nnnnnnnn` | `...`      | `nnnnnnnn`/`pppppppp` | `pppppppp` | 长字符串，N+1 字节表示长度，然后是有效载荷 |
| `0xc0-0xf7` | `11nnnnnn` | `pppppppp` | `...`      |                       |            | 短列表（0-55 字节）                   |
| `0xf8-0xff` | `11111NNN` | `nnnnnnnn` | `...`      | `nnnnnnnn`/`pppppppp` | `pppppppp` | 长列表，N+1 字节表示长度，然后是有效载荷 |

- `p` = 有效载荷
- `n` = 长度（有效载荷字节数）
- `N` = 长度的长度偏移量（后跟 N+1 个 `n` 字节）

用代码表示：

```python
def rlp_encode(input):
    if isinstance(input,str):
        if len(input) == 1 and ord(input) < 0x80:
            return input
        return encode_length(len(input), 0x80) + input
    elif isinstance(input, list):
        output = ''
        for item in input:
            output += rlp_encode(item)
        return encode_length(len(output), 0xc0) + output

def encode_length(L, offset):
    if L < 56:
         return chr(L + offset)
    elif L < 256**8:
         BL = to_binary(L)
         return chr(len(BL) + offset + 55) + BL
    raise Exception("input too long")

def to_binary(x):
    if x == 0:
        return ''
    return to_binary(int(x / 256)) + chr(x % 256)
```

## 示例 {#examples}

- 字符串 "dog" = `[ 0x83, 'd', 'o', 'g' ]`
- 列表 `[ "cat", "dog" ]` = `[ 0xc8, 0x83, 'c', 'a', 't', 0x83, 'd', 'o', 'g' ]`
- 空字符串（'null'）= `[ 0x80 ]`
- 空列表 = `[ 0xc0 ]`
- 整数 0 = `[ 0x80 ]`
- 字节 '\x00' = `[ 0x00 ]`
- 字节 '\x0f' = `[ 0x0f ]`
- 字节 '\x04\x00' = `[ 0x82, 0x04, 0x00 ]`
- 数字 3 的[集合论表示](https://en.wikipedia.org/wiki/Set-theoretic_definition_of_natural_numbers) `[ [], [[]], [ [], [[]] ] ]` = `[ 0xc7, 0xc0, 0xc1, 0xc0, 0xc3, 0xc0, 0xc1, 0xc0 ]`
- 字符串 "Lorem ipsum dolor sit amet, consectetur adipisicing elit" = `[ 0xb8, 0x38, 'L', 'o', 'r', 'e', 'm', ' ', ... , 'e', 'l', 'i', 't' ]`

## RLP 解码 {#rlp-decoding}

按编码规则，解码的输入视为二进制数据数组。解码过程：

1. 根据输入的第一个字节（前缀）判断数据类型、实际数据长度和偏移量；
2. 按类型和偏移量解码数据，遵守正整数的最小编码规则；
3. 继续解码输入的其余部分。

判断数据类型和偏移量的规则：

1. 前缀在 `[0x00, 0x7f]`：数据是字符串，就是第一个字节本身；
2. 前缀在 `[0x80, 0xb7]`：数据是字符串，长度等于前缀减去 0x80，字符串紧跟在前缀之后；
3. 前缀在 `[0xb8, 0xbf]`：数据是字符串，前缀减去 0xb7 得到长度字段占的字节数，长度字段紧跟前缀，字符串本身再跟在长度字段之后；
4. 前缀在 `[0xc0, 0xf7]`：数据是列表，总有效载荷长度等于前缀减去 0xc0，各项目 RLP 编码的拼接紧跟前缀；
5. 前缀在 `[0xf8, 0xff]`：数据是列表，前缀减去 0xf7 得到长度字段占的字节数，长度字段（即列表总有效载荷长度）紧跟前缀，各项目 RLP 编码的拼接再跟在长度字段之后。

用代码表示：

```python
def rlp_decode(input):
    if len(input) == 0:
        return
    output = ''
    (offset, dataLen, type) = decode_length(input)
    if type is str:
        output = instantiate_str(substr(input, offset, dataLen))
    elif type is list:
        output = instantiate_list(substr(input, offset, dataLen))
    output += rlp_decode(substr(input, offset + dataLen))
    return output

def decode_length(input):
    length = len(input)
    if length == 0:
        raise Exception("input is null")
    prefix = ord(input[0])
    if prefix <= 0x7f:
        return (0, 1, str)
    elif prefix <= 0xb7 and length > prefix - 0x80:
        strLen = prefix - 0x80
        return (1, strLen, str)
    elif prefix <= 0xbf and length > prefix - 0xb7 and length > prefix - 0xb7 + to_integer(substr(input, 1, prefix - 0xb7)):
        lenOfStrLen = prefix - 0xb7
        strLen = to_integer(substr(input, 1, lenOfStrLen))
        return (1 + lenOfStrLen, strLen, str)
    elif prefix <= 0xf7 and length > prefix - 0xc0:
        listLen = prefix - 0xc0;
        return (1, listLen, list)
    elif prefix <= 0xff and length > prefix - 0xf7 and length > prefix - 0xf7 + to_integer(substr(input, 1, prefix - 0xf7)):
        lenOfListLen = prefix - 0xf7
        listLen = to_integer(substr(input, 1, lenOfListLen))
        return (1 + lenOfListLen, listLen, list)
    raise Exception("input does not conform to RLP encoding form")

def to_integer(b):
    length = len(b)
    if length == 0:
        raise Exception("input is null")
    elif length == 1:
        return ord(b[0])
    return ord(substr(b, -1)) + to_integer(substr(b, 0, -1)) * 256
```

## 延伸阅读 {#further-reading}

- [以太坊中的 RLP](https://medium.com/coinmonks/data-structure-in-ethereum-episode-1-recursive-length-prefix-rlp-encoding-decoding-d1016832f919)
- [以太坊内部机制：RLP](https://medium.com/coinmonks/ethereum-under-the-hood-part-3-rlp-decoding-df236dc13e58)
- [Coglio, A. (2020). Ethereum's Recursive Length Prefix in ACL2. arXiv preprint arXiv:2009.13769.](https://arxiv.org/abs/2009.13769)

## 相关主题 {#related-topics}

- [帕特里夏默克尔前缀树（Patricia Merkle Trie）](帕特里夏默克尔前缀树.md)
