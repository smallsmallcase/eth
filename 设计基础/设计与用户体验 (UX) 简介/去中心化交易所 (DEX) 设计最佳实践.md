---
title: "去中心化交易所 (DEX) 设计最佳实践"
description: "代币兑换界面的 UX/UI 决策指南：结构、关键信息、按钮行为与风格变体。"
lang: zh
---

> **本文要点**
> - DEX 界面已高度趋同：主表单 + 按钮 + 详情面板三件套，这是行业「实时演化」筛选出的结果
> - 必备信息：钱包余额、Max 按钮、法币等值、价格影响；专业细节按需折叠
> - 授权（approve）不要单独设按钮，合并进「兑换」流程；按钮本身可以兼任错误提示和快捷操作
> - 文末附 Figma 线框图工具包，可直接拿去搭自己的设计

自 2018 年 Uniswap 上线以来，几十条链上涌现了数百个去中心化交易所（DEX）。各家都加了自己的特色，但界面整体形态几乎没变。

原因之一是[雅各布定律（Jakob's Law）](https://lawsofux.com/jakobs-law/)：

> 用户把大部分时间花在别的网站上，所以他们希望你的网站和他们已经熟悉的网站运作方式一致。

得益于 Uniswap、PancakeSwap、SushiSwap 这些早期探索者，DeFi 用户对「DEX 长什么样」已经有了共同认知，一套事实上的最佳实践正在形成。可以把 DEX 的演化看作一场巨大的实时 A/B 测试：有效的设计被保留，无效的被淘汰。个性仍有空间，但基本标准应当遵守。

本文总结三件事：

- 界面应该包含哪些内容
- 如何让它尽可能易用
- 定制化设计的主要方向

文中所有线框图都是为本文专门绘制的，但均基于真实项目。文末附有 Figma 工具包，欢迎用来加速你自己的线框图设计。

## 去中心化交易所的基本剖析 {#basic-anatomy-of-a-dex}

DEX 界面通常由三个元素组成：

1. 主表单
2. 按钮
3. 详情面板

![通用 DEX 界面，展示三个主要元素](https://ethereum.org/content/developers/docs/design-and-ux/dex-design-best-practice/1.png)

## 变体 {#variations}

这三个元素有多种组织方式，「详情面板」可以：

- 放在按钮上方
- 放在按钮下方
- 收进折叠面板（accordion）
- 和/或放进「预览」弹窗

注意：预览弹窗是可选的——但如果你在主界面上展示的细节很少，它就变得必不可少。

## 主表单的结构 {#structure-of-the-main-form}

主表单是用户选择兑换代币的地方，核心是一行输入框加一个代币选择按钮。

DEX 通常在这一行的上方和下方各加一行辅助信息，具体配置可以变化。

![输入行，上下各有一行辅助信息](https://ethereum.org/content/developers/docs/design-and-ux/dex-design-best-practice/2.png)

## 变体 {#variations2}

两种常见风格：一种完全无边框，视觉开放；另一种给输入行加边框，把焦点集中到这个元素上。

![主表单的两种 UI 变体](https://ethereum.org/content/developers/docs/design-and-ux/dex-design-best-practice/3.png)

这种基本结构留出了**四个关键信息位**——上下两行的四个角各一个。如果只有一行辅助信息，就只有两个位置。

DeFi 发展过程中，这四个位置放过各种各样的内容。

## 需包含的关键信息 {#key-info-to-include}

- 钱包余额
- 最大值（Max）按钮
- 法币等值金额
- 「接收」金额的价格影响

早期 DeFi 产品常常不显示法币等值，但今天做任何 Web3 产品都应该显示：用户仍然习惯用本国货币思考，这是贴合现实心智模型的基本要求。

在第二个输入框（选择目标代币的那一行），可以用输入金额与预估输出金额的差值算出价格影响，显示在法币金额旁边——非常实用的细节。

百分比按钮（25%、50%、75%）和百分比滑块是有用的功能，但占空间、增加操作点和心理负担，要不要加取决于你的品牌和用户类型。

更多细节可以放在主表单下方。这类信息主要面向专业用户，合理的做法是：

- 尽可能精简，或者
- 收进折叠面板

![主表单四角展示关键细节](https://ethereum.org/content/developers/docs/design-and-ux/dex-design-best-practice/4.png)

## 需包含的额外信息 {#extra-info-to-include}

- 代币价格
- 滑点
- 最低接收量
- 预期输出
- 价格影响
- Gas 成本估算
- 其他费用
- 订单路由

其中一些可以说是可选的。

订单路由看起来有趣，但对大多数用户没什么实际影响。另一些细节只是同一件事的不同说法：「最低接收量」和「滑点」是一枚硬币的两面——滑点设为 1%，最低接收量 = 预期输出 − 1%。有的界面把预期金额、最低金额、滑点全列出来，有用，但冗余。何况大多数用户根本不会改默认滑点。

「价格影响」通常已经显示在「接收」行的法币金额旁边（括号里）。这是个好细节——但既然这里有了，详情面板里还要再显示一次吗？预览弹窗里再来一次？

许多用户（尤其是小额兑换的）不关心这些细节：输入数字，点兑换，完事。

![有些细节展示的是同一件事](https://ethereum.org/content/developers/docs/design-and-ux/dex-design-best-practice/5.png)

具体展示哪些，取决于你的受众和你想让产品呈现什么气质。

如果详情面板里放了滑点容差，就应该让它在那里直接可编辑。这是「加速器」的典型例子：一个巧妙的 UX 技巧，让熟练用户更快，又不影响整体可用性。

![滑点可以直接在详情面板中修改](https://ethereum.org/content/developers/docs/design-and-ux/dex-design-best-practice/6.png)

好的做法是思考整个流程，而不只是单个屏幕上的单条信息：主表单输入数字 → 浏览详情 → 点进预览弹窗（如果有的话）。详情面板应该常驻可见，还是点击展开？要不要用预览弹窗刻意制造一点「摩擦」，让用户慢下来核对交易？这可能有价值——但他们真的想再看一遍完全相同的信息吗？此刻对他们最有用的是什么？

## 设计选项 {#design-options}

前面说过，这在很大程度上取决于你的风格定位：用户是谁？品牌是什么？想要展示每个细节的「专业」界面，还是极简主义？

即使你的目标是掌握一切信息的专业用户，也请记住艾伦·库珀（Alan Cooper）的名言：

> 无论你的界面多么漂亮、多么酷炫，如果能少一点就更好了。

### 结构 {#structure}

- 代币选择按钮在左还是在右
- 2 行还是 3 行
- 详情在按钮上方还是下方
- 详情展开、最小化还是不显示

### 组件样式 {#component-style}

- 留白（empty）
- 轮廓（outlined）
- 填充（filled）

纯从 UX 角度看，视觉样式的重要性没有想象中那么大：视觉趋势循环往复，很多偏好是主观的。

感受差异最好的办法是看示例、自己动手试。附带的 Figma 工具包里有留白、轮廓、填充三种组件，下面的示例展示了它们的不同组合方式：

![填充风格的 3 行布局](https://ethereum.org/content/developers/docs/design-and-ux/dex-design-best-practice/7.png)

![轮廓风格的 3 行布局](https://ethereum.org/content/developers/docs/design-and-ux/dex-design-best-practice/8.png)

![留白风格的 2 行布局](https://ethereum.org/content/developers/docs/design-and-ux/dex-design-best-practice/9.png)

![轮廓风格的 3 行布局，带详情面板](https://ethereum.org/content/developers/docs/design-and-ux/dex-design-best-practice/10.png)

![3 行布局，仅输入行用轮廓风格](https://ethereum.org/content/developers/docs/design-and-ux/dex-design-best-practice/11.png)

![填充风格的 2 行布局](https://ethereum.org/content/developers/docs/design-and-ux/dex-design-best-practice/12.png)

## 但是代币应该放在哪一边？ {#but-which-side-should-the-token-go-on}

说到底，这对可用性影响不大，但有几个因素可能让你倾向某一边。

观察这个潮流随时间变化挺有意思：Uniswap 最初把代币放在左侧，后来移到了右侧；SushiSwap 在改版时也做了同样的改变，大多数（不是全部）协议跟进。

传统金融惯例把货币符号放在数字前面（$50、€50、£50），但我们*说*的是「50 美元」。对普通用户——尤其是从左到右、从上到下阅读的人——代币在右侧可能更自然。

![代币在左侧的界面](https://ethereum.org/content/developers/docs/design-and-ux/dex-design-best-practice/13.png)

代币在左、数字全部右对齐，布局对称美观，这是优点；但也有缺点。格式塔心理学的接近法则（law of proximity）指出：靠得近的元素会被认为相关。代币余额和代币本身直接相关，且每次换代币都会变，所以余额放在代币选择按钮旁边更合理——挪到代币下方也行，但会破坏对称性。

两种方案各有利弊，不过目前的趋势是代币放右侧。

## 按钮行为 {#button-behavior}

不要为授权（approve）单独设按钮，也不要让用户单独点一次。用户想的是「兑换」，按钮就写「兑换」，把授权作为流程的第一步自动启动。弹窗里用步进器展示进度，或者简单提示「交易 1/2 — 授权中」。

![授权和兑换分成两个按钮的界面（不推荐）](https://ethereum.org/content/developers/docs/design-and-ux/dex-design-best-practice/14.png)

![只有一个按钮、显示「授权」的界面](https://ethereum.org/content/developers/docs/design-and-ux/dex-design-best-practice/15.png)

### 按钮作为上下文帮助 {#button-as-contextual-help}

按钮可以兼任提示！

这在 Web3 之外很少见，但在 Web3 里已是标准做法。它省空间、聚焦注意力，是个好创新。

当主操作（兑换）因错误不可用时，用按钮本身解释原因：

- 切换网络
- 连接钱包
- 各种错误状态

按钮还可以**直接映射到需要执行的操作**：用户因为网络不对而无法兑换时，按钮显示「切换到以太坊」，点一下就直接切网络。这显著加快了用户流程。

![从主 CTA 直接发起关键操作](https://ethereum.org/content/developers/docs/design-and-ux/dex-design-best-practice/16.png)

![主 CTA 内显示错误信息](https://ethereum.org/content/developers/docs/design-and-ux/dex-design-best-practice/17.png)

## 使用此 Figma 文件构建你自己的设计 {#build-your-own-with-this-figma-file}

得益于众多协议的持续打磨，DEX 设计已经进步了很多：用户需要什么信息、该怎么展示、流程如何最顺畅，都有了相当清晰的答案。希望本文给了你一份扎实的 UX 原则概览。

想动手实验的话，直接用这个 Figma 线框图工具包：它刻意保持简单，但足够灵活，能搭出各种基本结构。

[Figma 线框图工具包](https://www.figma.com/community/file/1393606680816807382/dex-wireframes-kit)

DeFi 还会继续演化，改进空间永远存在。祝设计顺利！