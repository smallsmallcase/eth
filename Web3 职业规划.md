---
title: "Web3 职业规划"
description: "阿里交易团队后端转 Web3 远程：要不要准备、选哪个方向、准备什么、学习资料。"
lang: zh
date: 2026-12-06
---

# Web3 职业规划

写给一个在阿里核心电商交易团队做了 6 年后端、人在大陆、想最终靠 Web3 远程办公兼顾家庭的人。

先给结论：**要准备，但别现在辞职。** 你的优势不是"会写合约"，而是做过资金和交易系统——撮合、清算、对账、幂等、风控。这套能力在 Web3 里稀缺，而且不随币价贬值。真正的门槛有三个：拿得出手的公开作品、英语面试、以及"这些公司到底雇不雇大陆居民"。第三个最容易被忽略，也最致命。

路线上我更推荐**先平移进跨境支付/清结算，再切稳定币**，而不是直接从阿里跳币圈。理由在第二节。

---

## 一、要不要现在准备

要。三个理由都不依赖对行情的预测：

1. **你是平移，不是转行。** Solidity 开发者供给过剩，训练营批量产出；但能写撮合引擎、清算对账、资金安全、峰值容量的人很少。你在阿里做的东西，在 Web3 的 JD 里就叫 matching engine、settlement、ledger reconciliation、idempotency、risk engine。熊市先裁运营和市场，资金系统核心后端最后才动。
2. **行业重心正移向你的能力区间。** 2025–2026 从"发币叙事"转向稳定币支付、RWA、合规基础设施、机构托管。这些赛道在传统金融化，招聘时明确要支付/清结算背景。三年前你的经验算跨行，现在算对口。
3. **在职准备的成本远低于离职后准备。** 有现金流时你能挑雇主、能拒绝坏条款、能承受项目烂尾；没现金流时你只能接第一个来的 offer。

### 三个真瓶颈

**公开作品。** Web3 招聘看可验证的证据，大厂 title 在这里背书不了你。面试官可能不知道阿里交易团队的含金量，也可能知道但不信你碰过链。所以重心是做出能点开、能复现的东西，不是再多读五十篇文档。

**英语听说。** 远程 Web3 的全部界面是英文：JD、文档、Discord、issue、面试、系统设计白板。读写靠强制切换三到六个月能达标；面试口语无法突击，要六到十八个月。这是硬门槛，不是加分项。

**可雇佣性。** 多数转型攻略评的是"这份工作会不会让我犯法"，但真正决定你能否拿到 offer 的是另一个问题：这些公司会不会雇一个大陆居民？合规驱动越强的公司，地理和身份筛选越严。Circle、Paxos、Stripe、PayPal、Coinbase、Kraken 这些行业里"最好"的雇主，远程雇佣基本是批准国家白名单制，对大陆居民命中率接近零，而且你提升技术能力改变不了这个结果。按"最好的雇主"投递，你会在一年里反复收拒信，还分不清是"我不够格"还是"他们不雇大陆"。所以第二节的方向排序按可达性来，不按名气来。

唯一不需要雇主先批准你国籍的路径是开源贡献：给 Reth 或 Lighthouse 提 PR 不用任何人同意你的护照。这是你在可雇佣性受限的前提下，唯一能单方面启动的行业身份积累。

### 别裸辞，且设止损

裸辞的代价不只是没收入。社保和公积金断缴会牵动医保连续性、子女入学、房贷资格——对要兼顾家庭的你，这是最大的隐性成本。而且没有公开作品的转型者在当前市场处于最弱势位置，裸辞还会丢掉谈判地位。

但"失败了还能回传统后端"这个底在变薄：6 年经验意味着你现在三十岁上下，两年后逼近大陆后端的 35 岁线。所以不能无限期加码，要设改道触发条件：第 12 个月如果仍没有任何来自行业内的主动接触（内推、DM、面试邀请），且 GitHub 没有被合并的上游 PR，就转第二节的路径 B，别再按原计划投入。

### 政策红线

2021 年十部门《关于进一步防范和处置虚拟货币交易炒作风险的通知》（银发〔2021〕237 号）的基调至今没放宽：虚拟货币相关业务属非法金融活动，境外交易所不得向境内提供服务。读原文，别读二手解读。下面这些一律不碰，可能触发非法经营、非吸、帮信、洗钱：

- 面向境内用户的获客、中文运营、市场推广
- 代理、返佣、拉新分成
- 人民币收付、OTC 出入金、撮合交易
- 面向境内的发币融资、代币销售
- 矿机托管、算力销售

相对安全区是：纯技术岗、服务海外用户、雇主为海外主体、不碰资金通道和市场推广。风险显著降低但非零。以下是风险识别，不是法律意见，落地前找专业人士复核（第三节有要问的清单）。

### 收款、税、社保

- **稳定币收款 + OTC 兑人民币：不要走。** 帮信、洗钱、非法买卖外汇的真实敞口，是转型者最常见的翻车点。
- **境外电汇 + 自行申报个税：** 相对合规，但要处理外汇额度和申报口径（劳务报酬和经营所得的税负不一样）。不申报是长期悬着的风险。
- **EOR 平台（Deel / Remote）：别假设可行。** 加密行业是它们合规团队的高风险名单常客，很可能直接拒绝为这类雇主提供中国 EOR。即使走通，你签的是与境内主体的劳动合同、拿人民币、代扣个税——风险只是换了形态，还留下完整书面记录；而且 EOR 管不到 token 那条腿。接 offer 前就先问平台"接不接受这个雇主的中国 EOR"。
- **拿个香港身份不解决收款问题。** 你的户籍、家庭和经济利益中心还在大陆，你就是大陆个税居民，跟钱从哪条通道进来无关。港永居要通常居住满 7 年，高才/优才也要先拿到签证再熬年限。它是 3–7 年的迁居选项，不是收款技巧。
- **社保接续**要单独问清楚（第三节清单第 4 条）。

### 在职期间的自保

不用公司邮箱、设备、网络、工作时间做 Web3 项目；GitHub 早期用不关联真名的独立账号；不在同事圈、内网、脉脉宣传。立刻查一遍劳动合同和员工手册里的兼职、竞业、利益冲突条款，以及是否明文禁止参与虚拟货币活动。

特别注意"并行试用"：在阿里全职期间给海外加密公司做一到三个月试用，几乎必然违反你刚查出来的兼职条款，后果是《劳动合同法》39 条的过失性解除——无补偿、影响未归属 RSU 和年终、进背调记录。合法形态只有两种：限定在已提离职、进入 notice period 之后；或降级为低强度按小时计费的 contractor 并书面确认不构成冲突。不要把它当必经步骤。

### 网络可达性

Discord、X、Telegram 在大陆被墙。而你的求职漏斗（混社区→被内推）和入职后的日常沟通（incident、on-call、设计评审）都跑在上面。一个要求 7×24 on-call 的雇主加上你不稳定的接入，这个 offer 就不可接。把"团队日常 IM 是什么""有没有 on-call"写进筛雇主的硬条件，并诚实评估自己的网络能否长期稳定支撑。

---

## 二、选哪个方向

排序按"大陆远程可达"来，它比薪资上限更能决定你实际拿到 offer 的概率。

> 本节各方向对应的链下系统全景（节点客户端、索引器、对账清算、交易所后端、钱包托管、合规数据管道等，含真实例子、工程难点与 S 阶段映射）见配套笔记[《以太坊链下系统全景》](<以太坊链下系统全景.md>)。

| 方向 | 你的契合 | 大陆远程可达 | 定位 |
| --- | --- | --- | --- |
| 跨境支付 / 清结算（含稳定币业务） | 高 | 高 | 主攻（路径 B 载体） |
| 合规工具商（Chainalysis / TRM / Elliptic） | 高 | 中高 | 第一梯队 |
| 华人系持牌机构（HashKey / OSL / Cobo / Ceffu） | 中高 | 高 | 第一梯队 |
| 做市 / 机构交易的执行-清算-风控后台 | 中高 | 中高 | 第一梯队，薪资上限最高 |
| 协议 / 链基础设施（开源贡献） | 中高 | 高（不需雇主批准） | 辅线，建身份 |
| 交易所核心后端 | 高 | 中（亚洲岗多要求到岗） | 备选 |
| 钱包 / 托管 / 账户抽象 | 中高 | 中 | 备选 |
| 美系强合规稳定币发行方（Circle / Paxos / Stripe） | 高 | 低（白名单制） | 远期，先解决身份 |
| 智能合约 / DeFi 开发 | 低 | 高 | 必修基础，非主线 |
| MEV / 区块构建研究、ZK、DePIN / GameFi | 低 | 高 | 不建议 |

### 路径 A 与路径 B

路径 A 是多数攻略默认的那条：留在大厂→业余学→跳进币圈。路径 B 是先平移进跨境支付/清结算，再从内部或跳板切稳定币。目标公司：Airwallex、PingPong、XTransfer、连连、Ant International / WorldFirst、Nium、Thunes、Zero Hash，以及 Chainalysis / TRM / Elliptic 的新加坡或伦敦团队。

| | 路径 A | 路径 B |
| --- | --- | --- |
| 政策与社保 | 需持续避红线，社保易断 | 大陆/港/新有正常招聘主体，社保连续 |
| 收入 | 可能中断 | 带薪，通常不低于当前 |
| 清结算领域纵深 | 业余读文档补不出来 | 在工作里自然获得 |
| 两年后跳 Circle/BVNK 的简历 | 阿里电商交易 + 业余索引器 | 跨境支付清结算 + 稳定币结算项目 |
| 身份 | 不变 | 可能已在新/港有工签，白名单雇主变得可达 |
| 失败代价 | 高，可能两头落空 | 低，跨境支付本身就是更抗周期的赛道 |

以你的画像，B 或 B→A 的期望值明显高于 A。关键不是 B 更安全，而是 B 解决了 A 的两个死结：清结算的领域纵深只能靠工作获得；美系强合规雇主的可雇佣性需要身份，而身份需要时间和一个海外雇主——B 正好提供这两样。

B 不是放弃 Web3。路径 B 期间，公开作品、英语、开源贡献全部照做。你的目标公司本身就在做稳定币业务，进去之后的内部转岗才是真正的"A"。

### 这几个方向为什么排前面

**跨境支付/清结算。** 入职第一天做的就是储备金对账、清结算、出入金通道、合规审计追踪——正是你想去的方向的全部内容，只是带薪、合法、可写进简历。

**合规工具商。** Chainalysis、TRM、Elliptic 做制裁筛查和资金流追踪，JD 本质就是资金系统工程：高吞吐数据管道、图计算、规则引擎、对账。文化比币圈原生团队更接近传统金融，在新/伦敦有团队，对大陆背景相对可达。这是最少被攻略提到、但我最想推荐的一类。

**华人系持牌机构。** HashKey、OSL / BC Technology、Cobo、Ceffu（原 Binance Custody）、BitGo APAC。语言门槛低、政策摩擦小、在港/新持牌所以受监管相对稳定。Ceffu 这类机构托管清算与你的画像匹配度可能高于 Circle。它们不是"英语弱时的退路"，是命中率最高的第一梯队。

**做市/主经纪商的执行-清算-风控后台。** Wintermute、GSR、Auros、Amber、QCP、FalconX、Copper，集中在港/新/迪拜，华人工程师占比高。注意别把它和 MEV 混为一谈：MEV searcher 和区块构建是延迟军备竞赛、门槛极高；但做市所的 OMS/EMS/风控/清算后台是纯系统工程，reconciliation、settlement、risk engine、idempotency 逐字就是你的简历。

### 交易所：契合高，但两个坑

撮合引擎本质是极致优化的订单系统，你的状态机、幂等、分库分表、消息一致性、双 11 容量规划全部直接可用，部分交易所以 Java/Go 为主力栈，语言迁移成本最低。但一是亚洲岗位大多要求到岗（新/迪拜/曼谷/港），不是远程，直接冲击你兼顾家庭的目标；二是强周期加监管不确定，部分岗位会碰境内业务。投递前问清这两点。

### 辅线：开源贡献，用数据选仓库

这是唯一不需要雇主批准你国籍的身份积累路径，而且这类团队大量岗位不公开发布，直接从 Discord/GitHub 的活跃贡献者里捞人。

选仓库别凭印象。2026-12-03 用 GitHub API 查过：Lighthouse 有 11 个开放 good first issue 加 CONTRIBUTING.md，新人入口最明确；Reth 标签为 0 但有 CONTRIBUTING.md、靠 Discord 派活、外部贡献生态活跃；Erigon 只有 1 个新人标签且无贡献者文档，适合精读（Go + staged-sync 对后端最易读）但不适合作为第一个 PR 的目标。标签数只是弱代理，更可靠的判据是统计候选仓库近 90 天外部首次贡献者 PR 的合并率与中位合并时长、新人标签下未关闭 issue 的数量与年龄、有没有活跃 contributor 频道。读和投可以分开：读 Erigon 理解架构，把 PR 提到 review 带宽更充裕的仓库。

### 不建议主攻的

**智能合约/DeFi 开发。** 供给过剩；是写业务逻辑不是写系统，你 6 年分布式经验几乎用不上；熊市第一批被裁。但必须懂——能读、能用 Foundry 写并测一个 ERC-20，这是行业通用语言、面试必问。投入一到两个月封顶。

**审计竞赛当副业。** 听起来"不受地域限制、不需雇主、可匿名"，但前两条里有一条站不住：平台要发奖金就得处理 OFAC 合规，普遍有 KYC 和辖区核验，"匿名"最多是对同行匿名；奖金结算又落回收款风险。更关键的是在每周 10 小时（8 主线 + 2 英语）的预算下，一条要一两年高强度练习、还和主线抢同一种时间的支线是分流器不是加速器，而且 Code4rena 名次对清结算后端岗位几乎没有信号价值。安全资料保留为风险素养（见 3.2 的 SlowMist 与 Rekt），不作为收入路径。

**MEV 研究、ZK、DePIN/GameFi/AI×Crypto。** 前两者门槛和转型成本太高（18–36 个月），后者叙事驱动、初创居多、发薪不稳定，都不适合作为第一份 Web3 工作。

### 组合

主线走跨境支付/清结算，再进合规工具商或华人系持牌机构；辅线做协议基础设施开源贡献争取 contributor 身份；Solidity + Foundry 作必修基础封顶两个月；远期看做市/机构后台或身份迁移后的美系发行方。审计副业砍掉。

---

## 三、要准备什么（含资料与链接）

每一项都按「为什么 → 怎么做 → 读什么」组织，资料链接直接附在对应的小节里，不用跳到别处找。**执行顺序看 3.0**：3.1–3.11 是按需查的资料库，3.0 才是按周推进的计划，先读它再回来查表。

推荐度：★★★★★ 必读，★★★★ 强烈推荐，★★★ 推荐，★★ 可选。94 个外链在 2026-12-07 用真实浏览器逐条打开核验，全部可达（`congress.gov` 有人机校验，浏览器能过）。核验链接别只信命令行：本机 curl 会因 DNS 污染给出假失败，`blockscout.com` 就被解析到 Facebook 的 IP 段。三个域名已失效、不要再访问：`ethfans.org`（被抢注，跳转无关网站）、`course.rs`（跳转 beatai.org 后 404）、`glenbrookllc.com`（域名废弃，2018 年起挂在出售页，Glenbrook 现用 `glenbrook.com`）；中文社区用登链、中文 Rust 用官方中译本。

### 3.0 学习计划：按这个顺序执行

24 个月后你手里有：两个可演示的公开作品——稳定币对账 demo 和有真实使用者的链上数据集，一个被合并的上游 PR，以及独立撑完 45 分钟英文技术面试的能力。这条路线对你成立，因为它不要求你变成加密原生，而是把你 6 年 Java 资金系统的经验翻译成链上语言：对账、幂等、一致性正是目标雇主 JD 里逐字写着的词。Web3 零基础不是缺口——词汇 24 个月补得完，补不出来的是资金系统的直觉，而你已经有了。

**总览：十步一眼看全**

| 阶段 | 时间 | 预算 | 一句话目标 |
| --- | --- | --- | --- |
| S0 自保与地基 | 第 1 周 | 约 4 小时（计入缓冲） | 拿到合同允许、税务师已约、Discord 可达、公共 RPC 打得通、Go 模块下得来五个结论 |
| S1 链的最小词汇表 + Go 起步 | M1 | 约 28 小时 | 第一次用 Go 拉到真实 USDC（美元稳定币）转账事件 |
| S2 Go 并发到面试级 + 索引器骨架 | M2–M3 | 约 56 小时 | 骨架持续运转、断点续传、回滚不写脏数据 |
| S3 Solidity/Foundry 封顶冲刺 | M4 | 约 36 小时 | 从零写测一个代币合约并部署测试网 + 可升级版本 |
| S4 稳定币对账 demo + 首篇英文博客 | M5–M6 | 约 60 小时 | 旗舰作品面试可现场演示，M6 检查点达成 |
| S5 索引器升级为有使用者的公开数据集 | M7–M9 | 约 60 小时 | 有外部使用者或下游引用，不是"代码写完了" |
| S6 首个被合并的上游 PR | M7–M12 | 约 80 小时 | ≥1 个合并 PR，贡献全程英文 |
| S7 支付清结算与监管词汇 | M8–M12 | 约 36 小时 | 能用英文讲清稳定币跨境支付 vs SWIFT 对比 |
| S8 面试机器 | M13–M18 | 约 120 小时 | M18 ≥2 次真实面试，撑住 45 分钟英文技术面试 |
| S9 贡献、触达、投递、落地 | M13–M24 | M13–M18 约 60 小时，其后以投递面试为主 | M24 满足全部离职条件，否则回 M12 判断路径 B |

**怎么读这个计划**：每周只看「做→验」，验不过就重做，砍范围不砍期限；每步的排序理由、成本算术、失败预案在本节末尾的[附录](<#附：S0–S9 的排序论证>)，第一次采纳时通读一遍，想跳步时再回去读那一步。[3.1](<#3.1 语言与系统能力>)–[3.11](<#3.11 什么时候才离职>) 是资料库，回答"有什么"；这一节回答"先做什么、后做什么、为什么是这一步"。94 个链接不是待办清单，是字典——整个计划只按顺序用到其中约 40 个，其余按需查；[3.12](<#3.12 24 个月时间表>) 的检查点不变，这里是它的执行序列。

**预算口径**：每周 10 小时桌面时间 = 8 小时主线 + 2 小时英语（[italki](https://www.italki.com)、英文读写）；每天 30 分钟播客影子跟读放在通勤和运动里，不占桌面预算。每阶段的小时数已扣掉约 15% 缓冲——你在交易团队，618/双11 大促 on-call 和家庭事务必然吃掉某些周，缓冲就是为这个留的。某步超时，砍范围不砍期限；周预算掉到 8 小时以下时按文末降级规则砍，不要拉长战线。

**两条贯穿线，从第一个月就开始，不等主线**：

- 英语听说：[italki](https://www.italki.com) 每周 1 次从 M2 起（口语要 6–18 个月，M12 要撑 30 分钟技术对话，倒推必须现在起步）；播客先 [Odd Lots](https://www.bloomberg.com/oddlots)——清结算词汇你已有，听得懂别人听不懂的部分——再 [Go Time](https://changelog.com/gotime)。
- 英文可见度与触达：M6 起英文博客每 6–8 周一篇；M7 起 LinkedIn 英文 profile 上线、GitHub/Discord 英文参与；M9 起对目标团队核心开发者先贡献再 DM（见 [3.9](<#3.9 筛雇主：硬条件、尽调与触达>)）。M12 的改道判据是"行业内主动接触"，别人得先看得见你、你也得先伸出手——M13 才开始触达，判据就先于动作了。

**M7–M12 并行期每周分配**：S5/S6/S7 三线并行，主线 8 小时这样分（英语 2 小时与通勤跟读不占此表）：

| 时段 | 周数 | S5 数据集 | S6 上游 PR | S7 支付/监管词汇 | 周合计 |
| --- | --- | --- | --- | --- | --- |
| M7 | 4 周 | 5h | 3h | — | 8h |
| M8–M9 | 9 周 | 4.5h | 2.5h | 1h | 8h |
| M10–M12 | 13 周 | — | 3.5h | 2h | 5.5h |

核算：S5≈60h（M9 内完成）、S6≈80h、S7≈35h，合计约 176h ≤ 26 周 × 8h = 208h，余量给缓冲。大促周按降级规则砍，别拉长战线。M13–M18 的 S8+S9 合计 180h/26 周≈7h/周，同一口径。

**S0 · 第 1 周 · 约 4 小时（计入缓冲） · 自保与地基**

一千小时的主线开始前，先花 4 小时拿到五个结论：合同允许、税务师已约、Discord 可达、公共 RPC 打得通、Go 模块下得来。这一步不产出代码，产出的是整个计划能不能成立的前提——后两条尤其容易被忽略，而它们在大陆网络下最可能吃掉 S1 的全部预算。

做：
1. 查劳动合同的兼职/竞业/利益冲突条款（红线见[第一节](<#一、要不要现在准备>)）。
2. 约一位跨境+加密税务师，问题直接用 [3.10](<#3.10 问税务师/律师的清单>) 的清单。
3. 把技术资料、IDE、系统语言切成英文；注册一个不关联真名的独立 GitHub 账号。
4. 实测 Discord/GitHub/X 的网络稳定性——不能稳定接入 Discord 的团队，按 [3.9](<#3.9 筛雇主：硬条件、尽调与触达>) 硬筛直接排除。
5. **把 S1 要用的两类基础设施也在这 3 小时里一起测掉**，别等 M1 才发现下载不动：
   - 公共 RPC 端点通不通——`curl -s -X POST https://ethereum-rpc.publicnode.com -H 'Content-Type: application/json' --data '{"jsonrpc":"2.0","id":1,"method":"eth_blockNumber","params":[]}'`，能返回 `0x…` 区块号就算通；
   - Go 模块下不下得来——`go env GOPROXY` 看是不是国内镜像，不是就换，理由和做法见 [Golang 篇 §2「环境准备」](<以太坊客户端 API/编程语言/Golang.md>)。

   大陆网络下这两项任意一项不通，S1 那 28 小时会全耗在等下载上。

验（当场做到才算过）：
- 合同条款有书面结论；
- 税务师已约；
- 连续一周稳定访问 Discord；
- 公共 RPC 端点返回过真实区块号，`go env GOPROXY` 已确认可用。

注意：在职准备违反兼职条款是《劳动合同法》39 条过失性解除，无补偿、影响未归属 RSU。

**S1 · M1 · 约 28 小时 · 链的最小词汇表 + Go 起步**

自保和网络地基打好了。这一步结束时，你第一次能用 Go 从以太坊上拉到真实的 USDC 转账数据——后面两个作品的所有数据都从这一个入口来。

做：
1. 过一遍 [A Tour of Go](https://go.dev/tour/)，再读 [Effective Go](https://go.dev/doc/effective_go)（见 [3.1](<#3.1 语言与系统能力>)）。中文可补充读 [LearnKu《高效的 Go 编程 Effective Go》](https://learnku.com/docs/effective-go/2020)：官方英文原文自 2009 年发布后不再积极更新（官方 Note 已声明不覆盖泛型/modules 等新内容），该译文与官方核心内容基本对齐，中文通读阻力小，适合入门。6 年 Java 背景一两天就能过完 Tour，重点是把 Java 味改掉。**建议 8h**——超时先砍 Effective Go 的通读（Tour 过完就够动手了），别砍 Tour。
2. 只读四篇，**按这个顺序读**（优先级出处见 [3.2](<#3.2 以太坊基础与本仓库>)；每篇标了建议配时，合计 15h）：
   - [JSON-RPC](<以太坊客户端 API/JSON-RPC.md>) 懂协议（6h）——**不必通读 1500 多行**，用该篇开头的「阅读路线」表挑 §1、§4.1、§5「演练一」、§7.1–7.2。§2 的 Engine API、§6 的费用市场这个月用不到，§8 是参考手册按需查；
   - [ERC-20](<进阶/标准/代币标准/ERC-20：同质化代币.md>) 的 §4「Transfer 事件在链上长什么样」懂数据（2h）；
   - [Golang](<以太坊客户端 API/编程语言/Golang.md>) 的 §2「环境准备」+ §3「演练一」照着跑通（6h）。§2 别跳——建工程、`go.mod`、以及三个会让你卡一下午的坑都在那里（工具链被静默升级、模块缓存不可写、大陆网络下的 `GOPROXY`）。**§4「演练二」这一步先只看讲解和实测输出，代码别打开**，那是第 3 步你要自己写的东西；
   - [后端 API](<以太坊客户端 API/后端 API.md>) 的 §3「免费公共端点实测对比」选端点（1h）。

   [开发网络](<以太坊技术栈/开发网络.md>)留到你要本地起链时再读（§4「Foundry / anvil」是完整用法）。其余语言库篇按需速读，demo 用 Go 写。
3. 用公共 RPC 手写第一个 `eth_getLogs` 调用（**建议 5h**），拉 USDC 合约的 Transfer 事件，处理分页与确认数。**[Golang 篇 §4「演练二」](<以太坊客户端 API/编程语言/Golang.md>) 有一份完整可跑的参考实现**（分页 + 确认缓冲 + 重试），先自己写、卡住了再对照。本地链用 anvil 起 devnet（[开发网络篇 §4「Foundry / anvil：推荐的第一个选择」](<以太坊技术栈/开发网络.md>) 有完整用法与默认值），不跑主网全节点。

验（当场做到才算过）：
- 手写 getLogs 拉到真实 Transfer 事件，能说出 `topics[0]/[1]/[2]` 和 `data` 各是什么（[ERC-20 篇 §4](<进阶/标准/代币标准/ERC-20：同质化代币.md>)）；
- 能讲清为什么大区间要分页——**给出实测量级**：USDC 每块约 90 笔转账，一次拉 2000 块会返回约 110 MB、5000 块约 251 MB（体积表在 [Golang 篇 §7「分页块大小」](<以太坊客户端 API/编程语言/Golang.md>)，不在后端 API 篇）；
- 能讲清为什么等 `finalized`（中文常译"最终性"）再落库（[JSON-RPC 篇 §4.2](<以太坊客户端 API/JSON-RPC.md>)）；
- 能说出 `removed=true` **为什么**会出现（reorg 把已上链的日志撤销），以及你的索引器打算怎么应对（用 `(blockHash, logIndex)` 当主键 + 能回滚已入账记录）。**S1 只要求说清，实现是 S2 的验收项。** 别因为"跑通了却从没见过 `removed=true`"而怀疑自己：用固定区间查 `eth_getLogs` 时它恒为 `false`，只有 `eth_getFilterChanges` / `eth_subscribe` 的增量推送里才会出现（[JSON-RPC 篇 §7.4](<以太坊客户端 API/JSON-RPC.md>)）。

注意：大陆家宽同步主网全节点按周计，M1–6 的"跑通节点"用 devnet + 测试网满足，全节点等网络稳定后再补。**publicnode 这类免费全节点端点只保留最近 1 万个区块的日志（约 33 小时，实测）**；免费的归档端点（drpc/tenderly）确实能查到 2016 年，但有跨度和结果条数的双重上限（drpc 100 块/次、tenderly 1,500 块/次且单次最多 2 万条），回填 USDC 全链要 14 小时到 3 天（见 [S5](<#3.0 学习计划：按这个顺序执行>)）。所以索引器仍应从第一天就持续跑——这条限制直接决定 S5 的做法。

**S2 · M2–M3 · 约 56 小时 · Go 并发到面试级 + 索引器骨架**

S1 结束时你能手动拉到一条 USDC 转账事件；这一步把它变成一台持续运转的索引器骨架——断点续传、链重组（reorg，链上历史短暂改写）时能回滚不写脏数据。这是 M6 检查点的主体，也是面试最爱问的一关。

做：
1. 读[《100 Go Mistakes》](https://100go.co)并发/context 章节、[Go Memory Model](https://go.dev/ref/mem)、[Go 博客 profiling](https://go.dev/blog/pprof)（见 [3.1](<#3.1 语言与系统能力>)）。
2. 写并发索引器骨架：worker pool 拉块、断点续传、reorg 检测与回滚。
3. 配读[节点架构](<基础主题/节点和客户端/节点架构.md>)、[归档节点](<基础主题/节点和客户端/归档节点.md>)、[RLP](<进阶/数据结构和编码/递归长度前缀 (RLP).md>)（[3.2](<#3.2 以太坊基础与本仓库>) P1，按需）。

验（当场做到才算过）：
- `-race` 下跑通；
- 人为制造 reorg 能回滚不写脏数据；
- 能讲清 context 取消怎么传播。

**S3 · M4 · 约 36 小时 · Solidity/Foundry 封顶冲刺**

骨架已经能持续拉数据；这一步你手里多一个从零写测、部署上测试网的代币合约，外加它的可升级版本——面试必问的语法，4 周封顶冲刺，到点就停。

做：
1. 上 [Cyfrin Updraft](https://updraft.cyfrin.io) 的 Foundry 课，配 [Foundry Book](https://www.getfoundry.sh/)（见 [3.2](<#3.2 以太坊基础与本仓库>)）。
2. 速读智能合约 9 篇（篇目见 [3.2](<#3.2 以太坊基础与本仓库>) P0），达到能读、能用 Foundry 写并测。
3. 从零写 ERC-20 带测试、部署测试网，再写一个可升级版本。

验（当场做到才算过）：
- 用 Foundry 从零写一个 ERC-20 带测试，部署到测试网，再写一个可升级版本（出处：[3.2](<#3.2 以太坊基础与本仓库>) P0 验收第 2 条）。

**S4 · M5–M6 · 约 60 小时 · 稳定币对账 demo（旗舰作品）+ 首篇英文博客**

S3 结束时你有了链上词汇和一个合约作品；这一步产出全计划第一件旗舰产物——面试能现场演示的稳定币对账 demo，外加第一篇英文博客。M6 检查点拿的就是这两样。

做：
1. 先读 [Circle Transparency](https://www.circle.com/transparency) 的月度 attestation（会计师事务所出的储备金证明报告）、[Circle 开发者文档](https://developers.circle.com)、[BVNK 文档](https://docs.bvnk.com)、[Safe 文档](https://docs.safe.global)（见 [3.3](<#3.3 支付、清结算与监管（主攻方向的领域知识）>)）。
2. 在 S2 索引器数据上做储备金对账、出入金流水对账、差错处理与幂等、多签金库核对。**用 `anvil --fork-url` 把主网状态克隆到本地开发**（[开发网络篇 §4.3「杀手级功能：fork 主网状态」](<以太坊技术栈/开发网络.md>)）：这样你能对着**真实 USDC 状态**写对账逻辑、还能用 `anvil_impersonateAccount` 冒充任意地址构造测试场景，零资金风险。fork 历史区块需要归档端点，用 `eth.drpc.org`（[后端 API 篇 §3](<以太坊客户端 API/后端 API.md>)）。
3. 写第一篇英文博客：索引器 reorg 一致性模型（选题红线见 [3.5](<#3.5 公开作品>)）。

验（当场做到才算过）：
- 面试可现场演示；
- 能讲清 demo 与 Circle attestation 的对应关系；
- 英文博客发布——M6 检查点达成。

注意：demo 只读公开链上数据与公开 attestation，不接任何真实资金通道、不碰人民币收付；代理行/差错处理纵深做不出来，博客和面试里别装。

**S5 · M7–M9 · 约 60 小时 · 索引器升级为有使用者的公开数据集**

对账 demo 证明了你能做资金系统工程；这一步把索引器从"代码写完了"升级成有真实使用者的公开数据集——全计划最难的一关，也是 M12 改道判据的核心证据。

做：
1. 精读 [Ponder](https://ponder.sh) 的 reorg 处理（[3.5](<#3.5 公开作品>) 对标表），对照 [The Graph 文档](https://thegraph.com/docs/en/)。
2. 补 P1 理论：[帕特里夏默克尔前缀树（MPT）](<进阶/数据结构和编码/帕特里夏默克尔前缀树.md>)、[SSZ](<进阶/数据结构和编码/简单序列化 (SSZ).md>)、[网络层](<进阶/网络层/网络层.md>)、[数据可用性](<进阶/数据可用性/数据可用性.md>)（见 [3.2](<#3.2 以太坊基础与本仓库>)）。
3. 把索引器定义成某发行方全链 USDC/USDT 转账与储备金变动数据集，公开每日更新可查询，配 [Dune](https://dune.com) dashboard。

**回填成本先算清（实测数据，2026-12-16）**：USDC 合约部署于区块 **6,082,465**，全链历史约 **2,056 万个区块**。免费端点里**能实际用于回填的只有** `mainnet.gateway.tenderly.co` 和 `eth.drpc.org`：`eth-mainnet.public.blastapi.io` 同样有归档，但它的 `eth_getLogs` 每次只给 10 块跨度，回填要 205 万次请求，直接出局。两家的约束不一样——**drpc 限 100 块/请求；tenderly 限 1,500 块/请求，但另有一条"单次最多返回 20,000 条"的上限**。USDC 的日志密度从 2018 年的 0.3 条/块涨到现在的 86 条/块，所以 tenderly 的页大小必须**按密度自适应**（稀疏的早年能用满 1,500 块，最近一年只能用到约 180 块；实测 230 块就会间歇性撞上 20,000 条上限）。按密度剖面分段累加：

| 方案 | 请求数 | 单线程 | 5 路并发 |
| --- | --- | --- | --- |
| **tenderly**（自适应页 180–1,500） | ≈24,536 | **≈13.8 小时** | ≈2.8 小时 |
| drpc（100 块固定页） | 205,613 | ≈73 小时（3 天） | ≈15 小时 |

**但比耗时更要紧的是存储量：全链约 3.38 亿条 Transfer 日志，原始 JSON 约 215 GB。** 这个数字决定了技术选型（列存/分区表，不是 SQLite），也决定了"只存每日聚合流量"可能是更聪明的范围界定。这意味着：

- 回填**在免费额度内技术可行**，但它是个需要断点续传、失败重试、进程可重启的真项目——正好复用 S2 骨架，不是额外负担；
- 上面的耗时是单线程估算，**持续跑十几到几十小时是否触发免费层日配额未经验证**，动手前先用小批量试探；
- **保留窗口是移动的**：publicnode 那 10,000 块窗口跟着 head 以 12s/块的速度前移，**一个你两分钟前还查得到的区块之后可能永久查不到**——所以贴边的失败重试无效，断点续传也不能假设"读过的还能再读"（见 [Golang 篇 §7](<以太坊客户端 API/编程语言/Golang.md>)）；
- 免费端点的策略随时会变，跑长任务前重新探一次（能力对比见 [后端 API 篇 §3「免费公共端点实测对比」](<以太坊客户端 API/后端 API.md>)，**二分探边界的具体做法**见 [Golang 篇 §7「三条历史边界」](<以太坊客户端 API/编程语言/Golang.md>)）；
- 如果实测跑不动，退路是**只做增量数据集**（从今天起持续索引）+ 用 [Dune](https://dune.com) 补历史——数据集的价值在"每日更新可查询"，不在"从 2018 年齐全"。

验（当场做到才算过）：
- 有外部使用者或下游引用，不是"代码写完了"；
- 能说出你的数据集覆盖的区块范围、回填用了多久、断点续传怎么实现的——这三个问题是面试必问，也是区分"抄教程"和"真做过"的地方。

**S6 · M7–M12 · 约 80 小时 · 首个被合并的上游 PR**

对账 demo 和索引器已经在手；这一步与 S5 并行，拿到第一个被别人仓库合并的 PR——不需要任何人批准你的护照，合并记录就是你的行业身份。它是 M12 改道判据之一，不能拖到 M12 才动手。

做：
1. 按[第二节](<#二、选哪个方向>)判据实测候选仓库近 90 天外部首次贡献者 PR 的合并率，再选目标。
2. 读 [Erigon](https://github.com/erigontech/erigon) 理解 staged-sync（分阶段同步架构）——Go 写的，对后端最易读。
3. 若选 Rust 仓库，先补 [tokio tutorial](https://tokio.rs/tokio/tutorial)、[The Rust Book](https://doc.rust-lang.org/book/)、[《Rust Atomics and Locks》](https://mara.nl/atomics/)（见 [3.1](<#3.1 语言与系统能力>)/[3.4](<#3.4 协议客户端与开源贡献>)）再提 PR。
4. 若 review 带宽实测不足，[go-ethereum](https://github.com/ethereum/go-ethereum)（Go）是语言成本最低的备选，Rust 深读推迟到 M13+。

验（当场做到才算过）：
- ≥1 个被合并 PR；
- 贡献过程全程英文。

注意：Rust 前置约 50 小时，80 小时预算里只剩 30 小时给选仓库和提 PR——从 S7 或缓冲借不到时间，就 Go 仓库先行。

**S7 · M8–M12 · 约 36 小时 · 支付清结算与监管词汇（路径 B 的面试语言）**

S4 的 demo 加这一步的词汇，凑齐路径 B（[第二节](<#二、选哪个方向>)）的面试语言——能用英文讲清一笔稳定币跨境支付与 SWIFT 代理行路径的对比。与 S5/S6 并行，每周分配见开头「M7–M12 并行期每周分配」表。

做：
1. 先读[《Payments Systems in the U.S.》](https://glenbrook.com/product/payments-systems-in-the-us-a-guide-for-the-payments-professionals/)，再读 [ISO 20022](https://www.iso20022.org) 的 pacs（清算结算）/pain（支付发起）报文族。
2. 读 [GENIUS Act](https://www.congress.gov/bill/119th-congress/senate-bill/1582) 原文，再读 [MiCA](https://www.esma.europa.eu/esmas-activities/digital-finance-and-innovation/markets-crypto-assets-regulation-mica)/[HKMA](https://www.hkma.gov.hk)/[MAS](https://www.mas.gov.sg/regulation) 监管框架。
3. 最后读 [FATF Travel Rule](https://www.fatf-gafi.org/en/publications/Fatfrecommendations/update-Recommendation-16-payment-transparency-june-2025.html) + [Notabene 文档](https://devx.notabene.id/) + [OFAC SDN](https://ofac.treasury.gov)（资料详解见 [3.3](<#3.3 支付、清结算与监管（主攻方向的领域知识）>)）。

验（当场做到才算过）：
- 能用英文讲清一笔稳定币跨境支付与 SWIFT 代理行路径的对比；
- 能说出 GENIUS Act 对储备金的要求。

注意：路径 B 雇主在大陆/港/新正常招聘、社保连续，投递不必等 M12 改道——M9 起可边投边学。

**S8 · M13–M18 · 约 120 小时 · 面试机器**

作品、PR、词汇都在手了；这一步把它们变成面试表现：算法手感重建、系统设计能用英文按框架讲清、简历翻译成 Web3 语境。M18 时你至少已经坐进过 2 次真实面试。

做：
1. 用 Go 刷 [NeetCode 150](https://neetcode.io)（见 [3.8](<#3.8 面试>)）。
2. 用 [System Design Primer](https://github.com/donnemartin/system-design-primer) + [Hello Interview](https://www.hellointerview.com) 练英文框架化表达。
3. 上 [interviewing.io](https://interviewing.io) 做真人模拟，≥3 次。
4. 英文简历按 [3.6](<#3.6 简历怎么翻译>) 对照表翻译。

验（当场做到才算过）：
- M18 ≥2 次真实面试；
- 45 分钟英文技术面试能独立撑完。

**S9 · M13–M24 · M13–M18 约 60 小时，其后以投递面试为主 · 贡献、触达、投递、落地**

面试机器已经运转；这一步是落地闭环：持续贡献和触达带来机会，投递过硬筛与尽调，offer 后落地收款税务，条件全齐才离职。M24 时你要么带着全部条件走人，要么确认自己已在路径 B。

做：
1. 保持目标仓库持续贡献；扩大 M9 已开始的触达，对核心开发者先贡献再 DM（见 [3.9](<#3.9 筛雇主：硬条件、尽调与触达>)）。
2. [ETHGlobal](https://ethglobal.com/events) 线上异步赛选一场，用 S5/S6 现成仓库参赛（见 [3.5](<#3.5 公开作品>)；赛程以官网当年为准，报名前核 Rules 页）。
3. 投递前逐条过 [3.9](<#3.9 筛雇主：硬条件、尽调与触达>) 硬筛与尽调。
4. offer 后按 [3.10](<#3.10 问税务师/律师的清单>) 落地收款税务，满足 [3.11](<#3.11 什么时候才离职>) 全部条件才离职。

验（当场做到才算过）：
- M24 满足 [3.11](<#3.11 什么时候才离职>) 全部离职条件；否则回 M12 判断是否已在路径 B。

注意：并行试用只在 notice period 后、或书面确认的低强度 contractor 形态；奖金 USDC 先问能否法币电汇，不能就留在海外钱包当信用资产，不趟 OTC。

#### 附：S0–S9 的排序论证

以下是每一步为什么这么排、成本怎么算、卡住了怎么办。执行时不用读；第一次采纳计划时通读，想跳步或改序时读对应那步。

**S0**：[第一节](<#一、要不要现在准备>)红线——在职准备违反兼职条款是《劳动合同法》39 条过失性解除，无补偿、影响未归属 RSU；这 4 小时保护的是后面一千小时。网络实测决定 [3.9](<#3.9 筛雇主：硬条件、尽调与触达>) 硬筛能否成立：不能稳定接入 Discord 的团队直接排除，这个结论越早拿到越好。把公共 RPC 与 Go 模块代理也放进 S0 而不是 S1，是因为它们同属"网络可达性"这一类风险，但代价不对称：Discord 不通只影响你选哪些雇主，RPC 或模块下载不通会让 S1 的 28 小时直接归零——而排查 `GOPROXY` 只要十分钟，第一周顺手做掉，比 M1 卡住时再回头查便宜得多。

**S1**：JSON-RPC 是你两个作品唯一的数据入口，先通它，后面每一步都有数据可用。不跑主网全节点——大陆家宽同步按周计（[3.12](<#3.12 24 个月时间表>) 末），RPC 起步不让网络卡住第一个月；3.12 M1–6 的"跑通节点"用本地 devnet（anvil，[开发网络篇 §4「Foundry / anvil」](<以太坊技术栈/开发网络.md>)）加测试网满足，主网全节点等网络稳定后再补。Go 先行因为 Java 迁移最平滑、是目标雇主主力栈（[3.1](<#3.1 语言与系统能力>)）；ERC-20 先读概念因为稳定币就是一个 ERC-20，对账 demo 的数据就是它的 Transfer 事件。

四篇的阅读顺序不是随意的：**协议（JSON-RPC）→ 数据语义（ERC-20 §4 的字节格式）→ 动手（Golang §2–§3）→ 选型（后端 API §3）**。先懂 wire 格式再写代码，你才知道库在替你做什么；端点选型放最后，因为那时你已经知道自己需要哪种能力（跨度还是归档）。

**这条路线有个隐藏约束必须现在就知道**：publicnode 这类免费全节点端点只保留最近约 1 万个区块的日志（实测精确 10,000 块 ≈ 33 小时）。**事后回填不是不可能，而是很贵**——免费归档端点有跨度与结果条数双重上限，补完 USDC 全链要 14 小时到 3 天、约 3.38 亿条日志（算术见 S5）。而且**保留窗口是移动的**：publicnode 那 1 万块边界跟着 head 前移，两分钟前查得到的区块之后可能永久查不到。这不是 S5 才需要操心的事：S1 写的第一个脚本就应该把游标 `(blockNumber, logIndex)` 落到本地、能从上次位置接着跑。并发与 reorg 回滚是 S2 的活，但"跑完就退出、什么都不存"的版本到 M7 一定要推倒重来。

**S2**：goroutine/channel/context/data race 正是 Java 转 Go 的面试翻车点（[3.1](<#3.1 语言与系统能力>)），也是 M6 检查点"独立写出并发索引器骨架"的直接要求。reorg 处理是 [3.2](<#3.2 以太坊基础与本仓库>) P1 验收第 1 条、索引器面试的核心考点，骨架阶段就做对，后面不用返工。

**S3**：必修非主线（[第二节](<#二、选哪个方向>)）——供给过剩、你的分布式经验几乎用不上，但面试必问，且不懂 ERC-20 的业务语义你连对账 demo 都讲不清。放在 S2 之后因为此时链上词汇已齐，学合约只是补语法。封顶 36 小时/4 周，到点就停，超出的时间是主线失血。

**S4**：这是 [3.5](<#3.5 公开作品>) 排第一的作品，因为它是 JD 逐字命中的证据（settlement reconciliation、idempotency），也是你 6 年资金系统经验唯一能直接变现的载体。先读 attestation 再动手，保证 demo 对得上真实发行方的披露形态而不是自造玩具。政策边界：demo 只读公开链上数据与公开 attestation，不接任何真实资金通道、不碰人民币收付——这让它落在[第一节](<#一、要不要现在准备>)"纯技术、服务海外"的相对安全区里。范围要诚实：链上储备金证明对账你能做，代理行/差错处理纵深做不出来——那部分按[第二节](<#二、选哪个方向>)只能在路径 B 的工作里长，博客和面试里别装。博客只写通用原理和自己项目，不写前雇主架构（[3.5](<#3.5 公开作品>) 红线）。

**S5**："写一个索引器"在作品集里等于 todo-list（[3.5](<#3.5 公开作品>)），M12 检查点要的是真实使用者——这是全计划最难的一关，所以 M7 就启动而不是 M10。先读对标再动手，避免重造已被解决的轮子；数据集选题与对账 demo 同源，一份数据两个作品。失败模式预案：M10 仍无使用者就停止加功能，把时间全转分发——把数据集发到 The Graph/Dune 社区、在相关 issue 里提供数据换取引用；M12 仍无就执行改道判据，别用"再打磨打磨"回避判断。

**"全链"这个词的成本要提前认清**（实测数据见 S5 正文）：USDC 历史约 2,056 万区块、约 3.38 亿条 Transfer 日志（原始 JSON 约 215 GB），免费归档端点最快也要约 2.5 万次请求、单线程约 14 小时（走 drpc 则是 20.5 万次、73 小时）。这有两种解读，都对：① 它是负担，会吃掉 S5 预算里可观的一块；② **它是机会**——正因为回填这么麻烦，"我已经跑完了、数据每天更新、可查询"本身就是别人不愿意做的脏活，这就是"有真实使用者"的来源。别人不会为一个自己花一两天就能建的东西引用你的数据集，但会为一个持续维护七年历史的数据集引用。所以别把回填当成前置苦役，把它当成作品的一部分写进 README 和博客（用了多久、多少次请求、怎么处理失败重试和断点续传）——这些数字比"我写了个索引器"有说服力得多。如果实测跑不动，退路是做增量数据集 + Dune 补历史，价值在"每日更新"不在"从 2018 年齐全"。

**S6**：开源是唯一不需要雇主批准你国籍的身份积累（[第一节](<#一、要不要现在准备>)）——白名单制把美系雇主锁死，但提 PR 不用任何人同意你的护照。合并 PR 是 M12 改道判据之一，不能拖到 M12 才动手。算清成本：Rust 前置约 50 小时，80 小时预算里只剩 30 小时给选仓库和提 PR——选 Rust 路线就要从 S7 或缓冲再借 30 小时，借不到就 Go 仓库先行，身份积累不等语言完美。

**S7**：[第二节](<#二、选哪个方向>)主线是路径 B，这些是目标雇主（Airwallex/XTransfer/Chainalysis/HashKey）JD 里的领域词汇。读它们的目标是"能把链上结算 vs 传统清算讲透"（[3.3](<#3.3 支付、清结算与监管（主攻方向的领域知识）>)），不是冒充清结算专家——纵深只能在工作里长。监管原文也是筛雇主工具：用 HKMA/MAS 入口核牌照真伪（[3.9](<#3.9 筛雇主：硬条件、尽调与触达>)）。注意：路径 B 雇主在大陆/港/新正常招聘、社保连续，投递不需要等 M12 改道——S4 demo 加本步词汇，M9 起就具备 B 的面试能力，可以边投边学；进了 B 之后本计划照做（[第二节](<#二、选哪个方向>)：路径 B 期间公开作品、英语、开源全部照做），M12 判据只是 Web3 原生那条腿的止损线。

**S8**：6 年没参加外部面试、阿里晋升不考算法（[3.8](<#3.8 面试>)），算法手感必须重建；系统设计你有实战，缺的是英文按框架讲清楚，真人模拟比刷题更能定位问题。take-home（带回家的编码作业；修 indexer reorg bug、补对账幂等）恰好复用 S2/S4 作品——这是把项目做扎实的第二重回报。

**S9**：协议团队大量岗位不公开发布，直接从活跃贡献者里捞人（[3.4](<#3.4 协议客户端与开源贡献>)）。异步赛 8–13 天吃得下在职预算，但它是替换当周主线时间，不是叠加。奖金 USDC 按[第一节](<#一、要不要现在准备>)红线处理：先问能否法币电汇，不能就留在海外钱包当信用资产，不趟 OTC。并行试用只在 notice period 后、或书面确认的低强度 contractor 形态（[第一节](<#一、要不要现在准备>)）。

**降级规则（周预算掉到 8 小时以下时）**

砍的顺序：Rust 深读（保 Go 仓库 PR）→ 黑客松（约两周整块时间）→ P1 里 reorg 之外的理论 → 索引器"真实使用者"降级为 Dune 公开 dashboard 被引用。不砍的：英语（硬门槛）、对账 demo（JD 命中）、合并 PR（改道判据）、S0 自保。任何阶段停摆，已完成的 S4/S5 都是独立可展示资产，不会两头落空。

### 3.1 语言与系统能力

- **Go 优先**：协议客户端、RPC 基础设施、交易所后端、跨境支付公司大量用，从 Java 迁移最平滑。但"能写"到"能过面试"隔着 goroutine/channel 与 select、context 取消传播、data race 与 `-race`、pprof/trace、Go 内存模型——这些正是 Java 转 Go 最容易翻车、也是面试核心考点，资料见下表。
- **Rust 其次**：上限最高（Reth、Solana、高性能撮合），但 Reth 是 tokio 重度异步项目，只读完 The Rust Book 提不了 PR，必须补 async 和并发。
- **Java 别丢**：是最低成本入场券。
- **Solidity**：必修非主线，封顶两个月。
- **TypeScript**：顺带，写工具够用。

**系统经典（撮合/低延迟方向）**

| 资料 | 推荐 | 链接 | 为什么 |
| --- | --- | --- | --- |
| 《数据密集型应用系统设计》DDIA | ★★★★★ | [dataintensive.net](https://dataintensive.net) | 用 Web3 视角重读，把每章映射到链上系统，是极好的博客素材 |
| LMAX Disruptor 论文（2011） | ★★★★★ | [lmax-exchange.github.io/disruptor](https://lmax-exchange.github.io/disruptor/disruptor.html) | 低延迟交易系统经典，撮合方向必读；搭配下面两条现代来源 |
| Mechanical Sympathy | ★★★★ | [mechanical-sympathy.blogspot.com](https://mechanical-sympathy.blogspot.com) | Disruptor 作者的后续思考，JVM/硬件层低延迟 |
| Aeron | ★★★ | [github.com/aeron-io/aeron](https://github.com/aeron-io/aeron) | Disruptor 思想的现代工程化落地 |
| Kafka 文档 | ★★★★ | [kafka.apache.org/documentation](https://kafka.apache.org/documentation/) | Web3 基础设施与合规工具商的默认消息层 |

**Go（主线语言）**

| 资料 | 推荐 | 链接 | 为什么 |
| --- | --- | --- | --- |
| A Tour of Go | ★★★★★ | [go.dev/tour](https://go.dev/tour/) | Java 背景一两天过完 |
| Effective Go | ★★★★★ | [go.dev/doc/effective_go](https://go.dev/doc/effective_go)；中文版 [learnku.com/docs/effective-go/2020](https://learnku.com/docs/effective-go/2020) | 专治 Java 味的 Go。官方原文 2009 年后不再积极更新（不覆盖泛型/modules），中文译文与核心内容基本对齐，入门通读阻力小 |
| 《100 Go Mistakes》 | ★★★★★ | [100go.co](https://100go.co) | 并发/context/性能陷阱，Java 转 Go 必读 |
| Go Memory Model | ★★★★★ | [go.dev/ref/mem](https://go.dev/ref/mem) | 面试核心考点，也是索引器做对并发的前提 |
| Go 博客 profiling | ★★★★ | [go.dev/blog/pprof](https://go.dev/blog/pprof) | 把你的性能优化经验迁到 Go 工具链 |
| Learn Go with Tests | ★★★ | [quii.gitbook.io/learn-go-with-tests](https://quii.gitbook.io/learn-go-with-tests) | TDD 学 Go，工程习惯正 |

**Rust（辅线，提 Rust 仓库 PR 前读）**

| 资料 | 推荐 | 链接 | 为什么 |
| --- | --- | --- | --- |
| tokio tutorial | ★★★★★ | [tokio.rs/tokio/tutorial](https://tokio.rs/tokio/tutorial) | 不读这个给 Reth 提 PR 不现实 |
| The Rust Book | ★★★★ | [doc.rust-lang.org/book](https://doc.rust-lang.org/book/) | 官方教程 |
| 《Rust 程序设计语言》中译 | ★★★ | [kaisery.github.io/trpl-zh-cn](https://kaisery.github.io/trpl-zh-cn/) | 官方中译，与英文原版对照对齐术语 |
| 《Rust Atomics and Locks》 | ★★★ | [mara.nl/atomics](https://mara.nl/atomics/) | 免费，Rust 并发模型，读 Reth 的前置 |

### 3.2 以太坊基础与本仓库

这个仓库是 ethereum.org 中文开发者文档的镜像，一百来篇，本质是**参考手册不是教程**。按目录顺序通读要花掉几个月，而且大半内容与你的目标无关。下面这份优先级清单回答的是另一个问题：在每周 10 小时（8 主线 + 2 英语）的预算里，哪些篇目会改变面试结果，哪些是纯消耗。

判断读完的标准不是"看完了"，是能不能做到某件具体的事。做不到就是没读。

**P0：面试默认你已经会的词汇表**（约 17 篇，M1–M6 内读完）

这不是加分项，是及格线。面试官不会先问你阿里做过什么，而是默认你既然投 Web3 就已经懂这些。答不上来，你 6 年交易系统的经验根本没机会被听到。

- [JSON-RPC](<以太坊客户端 API/JSON-RPC.md>)：最高优先级。后端每天调的接口，也是你两个项目唯一的数据入口
- [Golang](<以太坊客户端 API/编程语言/Golang.md>)：Go 侧完整教学主线。**§3–§4 是可跑演练**（连主网读 USDC、分页拉 Transfer 事件），§5 是 `ethclient` ↔ JSON-RPC 方法对照表，§7 是实测踩坑（免费端点的三条历史边界、403 误报、分页体积）。S1 的动手部分照它做
- [后端 API](<以太坊客户端 API/后端 API.md>)：**§3 免费公共端点实测对比**是选型依据（哪家有归档、跨度限多少、哪些端点已失效），§4 是各语言库现状推荐
- 编程语言里的 [Rust](<以太坊客户端 API/编程语言/Rust.md>) / [Java](<以太坊客户端 API/编程语言/Java.md>) / [JavaScript](<以太坊客户端 API/编程语言/JavaScript.md>)：**这三篇仍是 upstream 的外链清单形态，没有教学层**，别照抄里面的项目选择（`ethers-rs` 已进维护模式、新项目该用 `alloy`；JS 侧该用 `viem`）——现状判断直接看 [后端 API 篇 §4](<以太坊客户端 API/后端 API.md>)。你的 demo 用 Go，这三篇按需速读即可
- 智能合约 9 篇，达到能读、能用 Foundry 写并测：
  - [智能合约](<以太坊技术栈/智能合约/智能合约.md>)
  - [剖析](<以太坊技术栈/智能合约/智能合约剖析.md>)
  - [与智能合约交互](<以太坊技术栈/智能合约/与智能合约交互.md>)
  - [测试](<以太坊技术栈/智能合约/测试智能合约.md>)
  - [部署](<以太坊技术栈/智能合约/部署智能合约.md>)
  - [安全](<以太坊技术栈/智能合约/智能合约安全.md>)
  - [库](<以太坊技术栈/智能合约/智能合约库.md>)
  - [编译](<以太坊技术栈/智能合约/编译智能合约.md>)
  - [升级](<以太坊技术栈/智能合约/升级智能合约.md>)
- [ERC-20](<进阶/标准/代币标准/ERC-20：同质化代币.md>)：稳定币就是一个 ERC-20 合约，支付方向的核心标准。**§4 讲 Transfer 事件在链上的字节格式**（`topics`/`data` 各是什么、铸造燃烧怎么区分、`decimals` 为什么不能写死 18），§6 是实测到的非标准实现坑（USDT `transfer` 返回 0 字节、USDC 是非 EIP-1967 代理）。§4 是你解码索引器数据的直接依据
- [开发网络](<以太坊技术栈/开发网络.md>)：讲本地测试网怎么起。**§4 是 anvil 完整用法**（默认值、常用 flag、配 Go 使用），**§4.3 的 `--fork-url` 能把主网真实状态克隆到本地**——S4 对账 demo 靠它对着真实 USDC 开发而零资金风险；§5.3 有 Sepolia/Hoodi 的实测数据（Holesky 已退役，别再用）

验收，能当场做到才算读完：

1. 手写一个 `eth_getLogs` 调用，拉某 USDC 合约的 Transfer 事件，并解释为什么大区间要分页、为什么要等最终性再落库——**这与 [S1 的验收](<#3.0 学习计划：按这个顺序执行>)是同一道题**，要能复述的具体量级（分页体积、`finalized`、`removed=true`）列在那里，不在此重复
2. 用 Foundry 从零写一个 ERC-20 带测试，部署到测试网，再写一个可升级版本
3. 讲清一笔转账从签名到确认经过哪些环节、每个环节可能怎么失败、你的系统该怎么处理失败

**P1：走协议基础设施辅线才需要**（约 11 篇，M7–M12）

只有当你要给 Reth / Lighthouse / Erigon 提 PR，或把索引器做成有外部使用者的项目时才需要。它是索引器的理论底座：不懂这些，你的索引器就只是"照着教程抄了一遍"，面试一问深就露。

- 节点和客户端：[节点架构](<基础主题/节点和客户端/节点架构.md>)、[运行节点](<基础主题/节点和客户端/运行节点.md>)、[轻客户端](<基础主题/节点和客户端/轻客户端.md>)、[归档节点](<基础主题/节点和客户端/归档节点.md>)
- 数据结构与编码：[帕特里夏默克尔前缀树](<进阶/数据结构和编码/帕特里夏默克尔前缀树.md>)、[RLP](<进阶/数据结构和编码/递归长度前缀 (RLP).md>)、[SSZ](<进阶/数据结构和编码/简单序列化 (SSZ).md>)、[Web3 密钥存储定义](<进阶/数据结构和编码/Web3 密钥存储定义.md>)
- [网络层](<进阶/网络层/网络层.md>)、[数据可用性](<进阶/数据可用性/数据可用性.md>)、[数据与分析](<以太坊客户端 API/数据与分析/数据与分析.md>)

验收：

1. 解释链重组为什么会让索引器写出脏数据，你的项目用什么机制防住——这正是 3.5 第 2 个作品的核心考点
2. 解释"查某地址在 100 万个区块前的余额"为什么慢，归档节点和索引器各自怎么解决
3. 在 Erigon 或 Reth 里找到 staged-sync 的对应代码，说清它在做什么

**P2：市场判断，不影响技术面**（零散时间读）

用来判断哪些公司在做真东西、聊行业时不露怯，以及看招聘 JD 时能读懂对方的技术栈。

- [扩容](<进阶/扩容/扩容.md>)→[乐观汇总](<进阶/扩容/乐观汇总.md>)→[零知识汇总](<进阶/扩容/零知识汇总.md>)
- [跨链桥](<进阶/跨链桥.md>)：支付方向必须懂的风险案例，历史上最大的几笔被盗都发生在桥上
- [预言机](<进阶/预言机.md>)、[MEV](<进阶/最大可提取价值 (MEV).md>)
- PoS 全部 11 篇，配合 Eth2 Book 读

**跳过**：设计基础（UX）、非目标语言（Delphi/Dart/Elixir/Ruby/.NET/Python）、ERC-721/1155（NFT）、PoW 全部尤其 Ethash（已被 PoS 取代，知道历史和"内存困难"思想即可）、形式化验证与命名合约。省下的是几十小时。

本仓库之外的配套资料：

**核心教材与规范**

| 资料 | 推荐 | 链接 | 为什么 |
| --- | --- | --- | --- |
| 本仓库（ethereum.org 中文镜像） | ★★★★★ | [目录](<目录.md>) | 最正确的起点，按上面 P0/P1/P2 的优先级读，不要顺目录通读 |
| 《精通以太坊》（开源书） | ★★★★★ | [ethereumbook](https://github.com/ethereumbook/ethereumbook) | 最系统的以太坊技术书，有中文版。官网偏概念、本书偏实现 |
| Eth2 Book | ★★★★★ | [eth2book.info](https://eth2book.info) | 共识层最权威的技术书，按 fork 分版，读最新版 |
| consensus-specs | ★★★ | [github.com/ethereum/consensus-specs](https://github.com/ethereum/consensus-specs) | 共识层规范，配合 Eth2 Book |
| EIPs | ★★★ | [eips.ethereum.org](https://eips.ethereum.org) · [github.com/ethereum/EIPs](https://github.com/ethereum/EIPs) | ERC-20/4337/6551 原文 |

**合约工具链（S3 冲刺用）**

| 资料 | 推荐 | 链接 | 为什么 |
| --- | --- | --- | --- |
| Cyfrin Updraft（免费课） | ★★★★★ | [updraft.cyfrin.io](https://updraft.cyfrin.io) | Foundry 全流程，只看一个课就看这个 |
| Foundry Book | ★★★★★ | [getfoundry.sh](https://www.getfoundry.sh/) | 新合约项目主流工具链，必须熟练 |
| Solidity 官方文档 | ★★★★ | [docs.soliditylang.org](https://docs.soliditylang.org/en/latest/) | 重点读 Common Patterns 和 Security Considerations 两章 |
| EVM Codes | ★★★★ | [evm.codes](https://www.evm.codes) | 操作码的 Gas/堆栈/内存交互速查，比仓库里的操作码表好用 |

**风险素养（事故复盘）**

| 资料 | 推荐 | 链接 | 为什么 |
| --- | --- | --- | --- |
| SlowMist 被黑档案（中文） | ★★★★★ | [hacked.slowmist.io](https://hacked.slowmist.io) | 读事故复盘是理解链上资金风险最快的方式 |
| Rekt News | ★★★★★ | [rekt.news/zh](https://rekt.news/zh) | 历史攻击深度复盘，有中文版 |
| Damn Vulnerable DeFi | ★★★★ | [damnvulnerabledefi.xyz](https://www.damnvulnerabledefi.xyz) | DeFi 漏洞练习，做三五题建立直觉即可 |

**行业视野**

| 资料 | 推荐 | 链接 | 为什么 |
| --- | --- | --- | --- |
| Vitalik 博客 | ★★★★ | [vitalik.eth.limo](https://vitalik.eth.limo) | 协议演进的第一手思考 |
| Paradigm Writing | ★★★★ | [paradigm.xyz/writing](https://www.paradigm.xyz/writing) | 技术型 VC 的研究，MEV/共识/密码学质量高 |

**中文社区与教程**

| 资料 | 推荐 | 链接 | 为什么 |
| --- | --- | --- | --- |
| 登链社区 | ★★★★★ | [learnblockchain.cn](https://learnblockchain.cn) | 中文最全的区块链开发者社区 |
| WTF Academy | ★★★★ | [wtf.academy](https://www.wtf.academy) | 中文最系统的 Solidity 免费教程 |

### 3.3 支付、清结算与监管（主攻方向的领域知识）

这是主攻方向的领域知识，也是本仓库完全不覆盖的部分——它只讲以太坊本身，不讲你要进的那个行业。要补的是：

- DeFi 机制（AMM、借贷、清算）
- 稳定币三种模型与失败案例
- ERC-4337/6551
- 监管（GENIUS Act、MiCA、HKMA、MAS）
- 传统清算（SWIFT、ISO 20022、T+0/T+2、代理行）
- 合规工程（KYC/AML、Travel Rule、制裁筛查）

其中传统清结算的纵深业余补不出来——没做过对账、没处理过差错、没对接过代理行，面试一问就露。这正是第二节推荐路径 B 的核心理由：这部分能力只能在工作里长出来，读文档读不出来。

**支付与清结算**

**传统支付基础（先读，不懂原版讲不出对比）**

| 资料 | 推荐 | 链接 | 为什么 |
| --- | --- | --- | --- |
| 《Payments Systems in the U.S.》（书） | ★★★★★ | [glenbrook.com](https://glenbrook.com/product/payments-systems-in-the-us-a-guide-for-the-payments-professionals/) | 支付清结算的标准入门书，讲清 ACH/卡/电汇/清算所怎么运作。你要做链上版本的这些，不懂原版讲不出对比 |
| ISO 20022（标准） | ★★★★★ | [iso20022.org](https://www.iso20022.org) | 链上结算要对接的报文标准。看懂 pacs/pain 报文族，面试就能把链上结算 vs 传统清算讲透，多数候选人讲不出 |
| SWIFT ISO 20022 迁移 | ★★★★ | [swift.com/standards/iso-20022](https://www.swift.com/standards/iso-20022) | 传统跨境汇款的现状与痛点，反衬稳定币结算的价值 |
| BIS CPMI / FSB 跨境支付路线图 | ★★★★ | [bis.org](https://www.bis.org) · [fsb.org](https://www.fsb.org) | "为什么稳定币被严肃对待"的官方叙事。深链已改版，进站搜 CPMI 或 cross-border payments roadmap |

**发行方与支付公司文档（做对账 demo 前读）**

| 资料 | 推荐 | 链接 | 为什么 |
| --- | --- | --- | --- |
| Circle Transparency（USDC 月度 attestation） | ★★★★★ | [circle.com/transparency](https://www.circle.com/transparency) | 储备金对账的真实工程与审计形态，比 API 文档有用十倍。做对账 demo 前先看它 |
| Circle 开发者文档 | ★★★★ | [developers.circle.com](https://developers.circle.com) | 发行方怎么把 Mint/Burn/Transfer 包装成企业接口 |
| Paxos Attestations | ★★★★ | [paxos.com](https://paxos.com) | 与 Circle 对照，看不同发行方的储备金披露差异 |
| BVNK 文档 | ★★★★ | [docs.bvnk.com](https://docs.bvnk.com) | 跨境支付公司怎么把链上结算包装成企业 API，就是你要做的事 |
| Stripe Stablecoins 文档 | ★★★ | [docs.stripe.com/stablecoins](https://docs.stripe.com/stablecoins) | 传统支付巨头收购 Bridge 后如何集成稳定币，文档已从 crypto 改名 stablecoins |
| Zero Hash | ★★★ | [zerohash.com](https://zerohash.com) | 稳定币 BaaS 基础设施，也是路径 B 的目标雇主类型 |

**DeFi 与托管机制**

| 资料 | 推荐 | 链接 | 为什么 |
| --- | --- | --- | --- |
| Aave 文档 | ★★★★ | [aave.com/docs](https://aave.com/docs) | 借贷与清算机制。清算是资金系统工程，与你背景最贴、面试高频 |
| Uniswap 文档 + V3 whitepaper | ★★★ | [developers.uniswap.org/docs](https://developers.uniswap.org/docs) | AMM 与集中流动性 |
| Fireblocks 文档 | ★★★ | [developers.fireblocks.com](https://developers.fireblocks.com/) | 机构托管与 MPC 钱包的工程实践 |
| Safe 文档 | ★★★ | [docs.safe.global](https://docs.safe.global) | 多签金库事实标准，对账 demo 会用到 |

**监管与合规工程**

**监管原文（读原文，别读二手解读）**

| 资料 | 推荐 | 链接 | 为什么 |
| --- | --- | --- | --- |
| GENIUS Act（美国稳定币法） | ★★★★★ | [congress.gov S.1582](https://www.congress.gov/bill/119th-congress/senate-bill/1582) | 你目标雇主的商业前提：准入与储备金要求。读原文 |
| 银发〔2021〕237 号 | ★★★★★ | 人民银行官网检索文号 | 你自己风险的定性来源，第一节红线全部出自它 |
| ESMA — MiCA | ★★★★ | [esma.europa.eu](https://www.esma.europa.eu/esmas-activities/digital-finance-and-innovation/markets-crypto-assets-regulation-mica) | 欧盟框架，重点 Title III/IV |
| HKMA 稳定币制度 | ★★★★ | [hkma.gov.hk](https://www.hkma.gov.hk) | 港稳定币条例与牌照名单，也是核雇主牌照真伪的入口 |
| MAS 稳定币框架 | ★★★★ | [mas.gov.sg/regulation](https://www.mas.gov.sg/regulation) | 新加坡框架，路径 B 的主要落脚点之一 |
| FinCEN | ★★★ | [fincen.gov](https://www.fincen.gov) | 美国反洗钱监管，Travel Rule 源头 |
| FATF Travel Rule 指引 | ★★★★ | [fatf-gafi.org](https://www.fatf-gafi.org/en/publications/Fatfrecommendations/update-Recommendation-16-payment-transparency-june-2025.html) | Recommendation 16 就是 Travel Rule 本体，稳定币支付公司的核心合规义务。注意官方域名是 fatf-gafi.org |

**合规工程接口（日常工作形态）**

| 资料 | 推荐 | 链接 | 为什么 |
| --- | --- | --- | --- |
| Notabene 集成文档 | ★★★★ | [devx.notabene.id](https://devx.notabene.id/) | Travel Rule 在 API 层长什么样，比政策原文更接近日常工作 |
| OFAC SDN 名单 | ★★★★ | [ofac.treasury.gov](https://ofac.treasury.gov) | 制裁筛查数据源，合规加密公司都在对接 |

**合规工具商（学习资料，也是第一梯队雇主）**

| 资料 | 推荐 | 链接 | 为什么 |
| --- | --- | --- | --- |
| Chainalysis | ★★★★ | [chainalysis.com](https://www.chainalysis.com) | 资金流追踪龙头，也是第一梯队雇主。读它的公开文档就是在备它的面试 |
| TRM Labs | ★★★★ | [trmlabs.com](https://www.trmlabs.com) | 同上，风险情报与合规 |
| Elliptic | ★★★ | [elliptic.co](https://www.elliptic.co) | 同上，伦敦团队，对 APAC 相对友好 |

### 3.4 协议客户端与开源贡献

走第二节那条辅线才需要深读。顺序建议：先用 Erigon 理解 staged-sync 的整体架构（Go，对后端最易读），再按第二节的数据判据选一个 review 带宽充裕的仓库提 PR。读 Reth 之前必须先补完 3.1 里的 tokio 与 Rust 并发，否则读不动。

| 资料 | 推荐 | 链接 | 为什么 |
| --- | --- | --- | --- |
| Erigon（Go） | ★★★★★ | [github.com/erigontech/erigon](https://github.com/erigontech/erigon) | 精读首选，staged-sync 对后端最易读；但不适合作第一个 PR 目标 |
| Reth（Rust） | ★★★★★ | [github.com/paradigmxyz/reth](https://github.com/paradigmxyz/reth) | 代码质量最高、贡献生态活跃；先补 Rust async 再读 |
| Lighthouse（Rust） | ★★★★ | [github.com/sigp/lighthouse](https://github.com/sigp/lighthouse) | 新人入口最明确：11 个 good first issue + CONTRIBUTING.md |
| go-ethereum | ★★★★ | [github.com/ethereum/go-ethereum](https://github.com/ethereum/go-ethereum) | 生态基石，多数 Go 工具底层 |
| Nethermind | ★★★ | [nethermind.io](https://www.nethermind.io) | C# 客户端，有贡献者文档，也是潜在雇主 |
| Prysm 文档 | ★★★ | [prysm.offchainlabs.com/docs](https://prysm.offchainlabs.com/docs/) | Go 共识客户端，文档清晰 |
| alloy（Rust 库） | ★★★ | [github.com/alloy-rs/alloy](https://github.com/alloy-rs/alloy) | ethers-rs 已进维护模式，新项目用 alloy |
| viem（TS 库） | ★★★ | [viem.sh](https://viem.sh) | TS 新项目主流选择，写工具用它 |

### 3.5 公开作品

按这个顺序做：

1. **稳定币对账/清算 demo。** 从发行方视角做储备金对账、多签金库、出入金流水对账、差错处理与幂等。验收是面试能现场演示、能讲清和真实发行方 attestation 的对应关系。这才是 JD 直接命中的证据。
2. **链上数据索引器。** 但"写一个索引器"在 Web3 作品集里基本等同 todo-list，是新手教程的默认终点。先读下表的对标项目（Ponder、Envio、Goldsky、Subsquid、The Graph），搞清 reorg 处理/背压/断点续传里哪些已被解决、哪些还有空间。然后把它定义成有真实使用者的数据集，比如某发行方全链 USDC/USDT 转账与储备金变动、公开每日更新可查询。验收是"有外部使用者或下游引用"，不是"代码写完了"。
3. **上游 PR。** 至少一个被合并，仓库按第二节判据选。

博客写中文也写英文，英文价值远高于中文。但有一条法律红线：**只写通用工程原理和你自己项目的实现，不写任何前雇主的架构、数据、故障或流程细节。** 写阿里内部的分库分表方案、幂等实现、双 11 容量数据、故障复盘，可能违反保密协议构成商业秘密泄露，而你正准备靠这些博客去面试潜在竞争者。安全选题例如：为链上索引器设计 reorg 安全的一致性模型；用金融对账的思路做稳定币储备金证明；链上结算 vs SWIFT（只写公开标准）；一个 Java 后端读 Rust 客户端的记录。

黑客松有两条互不相干的渠道，别混。**ETHGlobal 线上赛**（官网标 Async Hackathon）一年约四场，每场 8–13 天全程异步，Apply to Attend 制；upcoming 里不挂下一场就得主动盯日历，大致一季度一次。按每周 10 小时（8 主线 + 2 英语）的预算，两周异步赛吃得下，不需要请假。IRL 场次在戛纳、纽约、东京、里斯本，签证加请假对兼顾家庭不划算，只有东京勉强可考虑。**L2 生态赛不在 ETHGlobal**：Scroll/Arbitrum/Base 各自办自己的 builder 计划，要投得去它们官网。

2026 年 ETHGlobal 改了规则，"your project doesn't have to start at zero"，新增 Extend Open Source 赛道，允许带自己维护的仓库、或扩展已有开源项目参赛。这意味着上面第 2、3 个作品能直接当参赛作品，不必为比赛另做一个玩具；每场报名前先去 Rules 页确认。选题挑赞助商里做标准与数据基础设施的那条——与作品 2 是同一件事，而 agent 类主题赛道人满为患。

Grant 看 Ethereum Foundation ESP（滚动申请，不是年度一轮）、Arbitrum、Scroll 生态资助，背书价值远大于钱。但奖金和 grant 普遍以 USDC 打到需验证的钱包——这正是第一节的收款红线。申请前先问能否法币电汇；不能就把这笔钱当留在海外钱包的信用资产，别为几千美元去趟 OTC。评委名单是另一份回报：评委就是"混社区→被内推"里该混熟的对象，也印证 3.9 的触达方式。具体赛程、赞助商与奖金数额见下方时效块，以官网当年为准。

**2026 赛事实况（查于 2026-12-07，会过期，报名前以官网当年为准）**

- 2026 年的四场是 HackMoney（1/30–2/11）、Open Agents（4/24–5/6）、ETHOnline（9/4–9/16）、Agentic Markets（12/3–12/10）
- 2026 年两场线上赛的赞助商是 The Graph、Hedera、Arc、World、1inch、ENS、Uniswap、Ledger、Privy、Chainlink，没有 Scroll/Arbitrum/Base
- Extend Open Source 新规则目前只在 Agentic Markets 一场宣布过
- The Graph 的 Best Use of Composable or Standardized Graph Products 明确写了"为新兴标准贡献可复用 Substreams 模块也算"
- ETHOnline 2026 Finalist 就是每人 1000 USDC
- ETHGlobal 各场评委来自 The Graph、Hedera、Uniswap、ENS、Chainlink、Ledger、Privy、BuidlGuidl

做第 2 个作品之前先读对标，搞清哪些已经被解决：

| 资料 | 推荐 | 链接 | 为什么 |
| --- | --- | --- | --- |
| The Graph 文档 | ★★★★ | [thegraph.com/docs](https://thegraph.com/docs/en/) | 最成熟的去中心化索引，schema/subgraph 是行业参照系 |
| Ponder | ★★★★ | [ponder.sh](https://ponder.sh) | 代码量小可读性高，最适合精读 reorg 处理 |
| Envio HyperIndex | ★★★ | [envio.dev](https://envio.dev) | 高性能索引，看设计取舍 |
| Goldsky / Substreams | ★★★ | [goldsky.com](https://goldsky.com) | 流式索引与并行处理 |
| Subsquid / SQD | ★★★ | [sqd.dev](https://sqd.dev/) | 与 Ponder 对比架构 |
| Blockscout | ★★★ | [blockscout.com](https://www.blockscout.com) | 开源浏览器全栈，看索引+API+前端如何组织 |
| Otterscan | ★★ | [otterscan.io](https://otterscan.io) | 跑在 Erigon 上的轻量浏览器，与精读路线衔接 |
| ETHGlobal | ★★★★ | [ethglobal.com/events](https://ethglobal.com/events) | Async Hackathon 一年约四场、每场 8–13 天异步，最适合在职；IRL 场次签证成本高。2026 起允许带现成仓库参赛 |

### 3.6 简历怎么翻译

| 你有的 | Web3 语境 |
| --- | --- |
| 分库分表、读写分离 | 状态分片、索引层水平扩展 |
| 消息队列一致性 | 事件日志消费、区块流水线、最终一致性 |
| 幂等设计 | 交易重放防护、nonce 管理、reorg 幂等 |
| 双 11 容量规划 | 高 TPS 链的吞吐与延迟优化 |
| 资金对账、差错处理 | 储备金证明、清算对账、settlement reconciliation |
| 稳定性、可观测性 | 节点运维、SLA、链上监控告警 |

别写"负责交易链路开发"，写"设计并落地日均 X 亿笔订单的状态机与幂等方案，峰值 X QPS 下 P99 < X ms，资金差错率 0"。关键词对齐 JD：资金安全、一致性、对账、峰值容量、稳定性、风控。另外准备一份英文简历和 LinkedIn 英文 profile——最后半年的全部内容就是英文求职。

### 3.7 英语

立刻把技术资料、文档、IDE、系统语言切成英文。每天 30 分钟英文技术播客加影子跟读（清单见下表）。在 Discord/GitHub 上用英文提问讨论，这是最有效的练习，顺便完成开源身份积累。italki 一对一口语陪练每周 1 次、从 M2 起，专练技术面试场景：自我介绍、项目讲解、系统设计讨论，录音回听。面试前做模拟面试。听说确实弱就先投华人系持牌机构——那不是退路，是第一梯队。

| 资料 | 推荐 | 链接 | 为什么 |
| --- | --- | --- | --- |
| Odd Lots（Bloomberg 播客） | ★★★★★ | [bloomberg.com/oddlots](https://www.bloomberg.com/oddlots) | 传统金融/支付视角，你听得懂清结算所以能听懂别人听不懂的部分 |
| Go Time（播客） | ★★★★★ | [changelog.com/gotime](https://changelog.com/gotime) | 边练英语边补 Go |
| Software Engineering Daily | ★★★★ | [softwareengineeringdaily.com](https://softwareengineeringdaily.com) | 语速适中，适合影子跟读起步 |
| Bankless | ★★★★ | [bankless.com](https://www.bankless.com) | 听懂英文社区的共同语境 |
| Unchained | ★★★ | [unchainedcrypto.com/podcasts](https://unchainedcrypto.com/podcasts/) | 行业人物访谈，语速清晰 |
| italki | ★★★★ | [italki.com](https://www.italki.com) | 一对一，专练技术面试场景 |

### 3.8 面试

你的缺口很具体：6 年没参加过外部面试（阿里内部晋升不考算法）、英文技术表达、Web3 特有的面试形态。算法用 Go 刷 NeetCode 150，同时练语言。系统设计你有实战，缺的是用英文按框架讲清楚。很多 Web3 岗位是 take-home 加代码走查而不是白板：给一段合约找问题、给一个 indexer 修 reorg bug、给一个对账脚本补幂等——后两种恰好复用你的两个项目，这是把项目做扎实的第二重回报。

| 资料 | 推荐 | 链接 | 为什么 |
| --- | --- | --- | --- |
| NeetCode 150 | ★★★★★ | [neetcode.io](https://neetcode.io) | 用 Go 实现，恢复算法手感同时练语言 |
| System Design Primer | ★★★★★ | [github.com/donnemartin/system-design-primer](https://github.com/donnemartin/system-design-primer) | 补"用英文按框架讲清楚"的表达 |
| Hello Interview | ★★★★ | [hellointerview.com](https://www.hellointerview.com) | 系统设计专项，贴近真实面试 |
| interviewing.io | ★★★★ | [interviewing.io](https://interviewing.io) | 真人匿名模拟面试加反馈，比刷题更能定位问题 |

### 3.9 筛雇主：硬条件、尽调与触达

硬条件，不满足直接放弃：

- **雇佣形式**：是否雇佣大陆居民（contractor 还是 EOR）
- **时区 overlap 窗口**：美东=北京 21:00–01:00，欧洲=15:00–23:00，这是每天的成本且入职后无法谈判
- **到岗**：是否要求到岗
- **IM 与网络**：团队日常 IM 是什么、你的网络能否稳定接入
- **on-call**：有没有 on-call 及响应时限
- **境内业务**：业务是否碰境内（直接问"有没有面向中国大陆用户的业务"，正规公司会明确回答）

接 offer 前逐条过：

**主体与牌照**

- 注册主体在哪个辖区
- 是否持牌（用 HKMA/MAS 官方入口核真伪）
- 合同适用法律

**团队与融资**

- 融资轮次和投资方，只接受知名 VC 背书或已盈利的，种子轮加匿名团队是高风险
- 团队是否实名、创始人历史可否查证

**薪酬与发薪**

- 薪资是法币还是 token 计价
- token 占比与 vesting
- 发薪主体与方式（决定整条合规路径能否走通，接 offer 前确认）

**流程红旗**

- 试用期是否有偿（无偿试用加"先做个项目看看"是常见剥削）
- 有无"先充值/买 token/垫付"环节（有则 100% 骗局）

**外部信号**

- Glassdoor/Blind/华人 TG 搜负面
- 用 DefiLlama 查 TVL、Dune 查链上活跃度

| 资料 | 推荐 | 链接 | 为什么 |
| --- | --- | --- | --- |
| Electric Capital Developer Report | ★★★★★ | [developerreport.com](https://www.developerreport.com) | 判断行业开发者规模与流向的硬数据，每年一份 |
| DefiLlama | ★★★★★ | [defillama.com](https://defillama.com) | TVL/稳定币供应量/链活跃度，判断赛道热度也是筛雇主工具 |
| a16z State of Crypto（原 a16z crypto，现 a16z Frontier） | ★★★★ | [a16zfrontier.com](https://a16zfrontier.com/posts/article/state-of-crypto-report-2025/) | 行业结构与趋势，每年更新读最新版 |
| Dune | ★★★★ | [dune.com](https://dune.com) | SQL 查链上数据，公开 dashboard 可放简历 |
| CryptoJobs | ★★★★★ | [cryptocurrencyjobs.co](https://cryptocurrencyjobs.co) | 覆盖面广，可按 remote/engineering 筛 |
| Web3.career | ★★★★ | [web3.career](https://web3.career) | 远程岗为主带薪资区间 |
| Remote3 | ★★★★ | [remote3.co](https://remote3.co) | 只做 Web3 远程岗 |
| LinkedIn | ★★★★★ | [linkedin.com](https://www.linkedin.com) | 交易所/合规/跨境支付公司的主渠道 |
| Wellfound | ★★★ | [wellfound.com](https://wellfound.com) | 初创为主，能看融资阶段用于尽调 |
| Deel / Remote | ★★★ | [deel.com](https://www.deel.com) · [remote.com](https://remote.com) | EOR 发薪平台，先确认接不接受加密雇主的中国服务 |

触达方式：对目标团队核心开发者在 GitHub/Discord 做有价值的贡献再 DM，协议团队大量岗位不公开发布。择时：Web3 招聘强周期，BTC 上涨后三到六个月扩招，简历要在牛市前准备好。

### 3.10 问税务师/律师的清单

找四大或本土所的跨境税务组、有 VASP 客户经验的律所。这笔钱比任何课程都值。要问：

1. 发薪币种如何定性
2. 我是 contractor 还是雇员、合同适用法律
3. 个税口径劳务报酬 vs 经营所得差多少
4. **社保公积金如何接续**
5. 外汇额度够不够、超额怎么办
6. 要不要个体户或灵活用工平台
7. token 部分的合规兑现路径（别接受"走 OTC"这个答案）
8. 竞业范围、我现在的准备是否已构成冲突
9. 如何举证业务不面向境内
10. EOR 对加密雇主的中国服务是否可用
11. 黑客松奖金与 grant 以 USDC 打到钱包时如何定性，能否只保留背书不领取、或要求改法币电汇

### 3.11 什么时候才离职

同时满足才走，缺一条继续等：

- [ ] 有书面 offer 且**法币部分独立覆盖家庭全部开支，token 一律按 0 计**
- [ ] 比较口径是扣掉社保、公积金、未归属 RSU、年终后的实得，不是名义总包
- [ ] 硬筛和尽调全过、收款税务路径已实际落地
- [ ] 有至少 12 个月家庭开支的现金储备
- [ ] GitHub 有至少两个可展示项目（含一个有真实使用者）加一个被合并 PR
- [ ] 英语能独立撑完 45 分钟技术面试
- [ ] 并行试用（如需）已按合法形态安排

### 3.12 24 个月时间表

按每周 10 小时（8 主线 + 2 英语）算，是 24 个月不是 18 个月。执行顺序与每步佐证见 3.0，本表只保留分级检查点，未达标就改道：

| 阶段 | 目标 | 检查点 |
| --- | --- | --- |
| M1–6 | 读完 P0；Go 能写并发；跑通节点；Foundry 写测一个 ERC-20；选定目标仓库 | M6：Go 独立写出并发索引器骨架 + 1 篇英文博客 |
| M7–12 | 对账 demo 可演示；索引器公开有使用者；首个上游 PR；英文社区持续参与 | M12：索引器有真实使用者 + 1 个合并 PR + 撑住 30 分钟英文技术对话。**仍无行业内主动接触→转路径 B** |
| M13–18 | 成为某仓库持续贡献者；英文简历/LinkedIn 就绪；NeetCode(Go) 与系统设计表达过关；接触目标公司的人 | M18：至少 2 次真实面试（不是 offer） |
| M19–24 | 投递面试拿 offer；咨询落地；满足离职条件后走 | M24：满足全部离职条件→离职；否则回 M12 判断是否已在路径 B |

一个物理成本别低估：在大陆家用网络同步以太坊全节点现实耗时按周计，要 2TB+ NVMe 和稳定国际带宽。先同步测试网、或用轻客户端、或直接用 RPC 服务商起步，全节点放到有稳定网络后再补。别让这一步卡住前三个月。

**但"用 RPC 起步"有个代价要记在账上**：publicnode 这类免费全节点端点只保留最近约 1 万个区块的日志（实测 33 小时），且不支持历史状态查询。用 RPC 起步意味着**你的索引器必须从第一天就持续跑**——停一周，那一周的数据就落下了，只能事后用归档端点慢慢补，而那是**按天计**的（成本算术见 [S5](<#3.0 学习计划：按这个顺序执行>)）。所以 M1 写的第一个脚本就要能长期运行、能从上次位置接着跑，别等 S2 才补。端点能力对比见[后端 API 篇 §3](<以太坊客户端 API/后端 API.md>)，探边界的方法见 [Golang 篇 §7](<以太坊客户端 API/编程语言/Golang.md>)。

---

---

## 现在就能做的三件事

1. 把技术资料、IDE、系统语言切成英文；查劳动合同的兼职/竞业/利益冲突条款；约一位跨境+加密的税务师。
2. 按 3.0 的 S0/S1 启动：读 [JSON-RPC](<以太坊客户端 API/JSON-RPC.md>)，开始 [A Tour of Go](https://go.dev/tour/)，用公共 RPC 手写第一个 `eth_getLogs`——[Golang 篇](<以太坊客户端 API/编程语言/Golang.md>)的两节演练（「演练一：连上主网，读 USDC 元数据」「演练二：分页拉取真实 USDC Transfer 事件」）有完整可跑的参考实现和实测输出，端点选 [后端 API 篇](<以太坊客户端 API/后端 API.md>)「免费公共端点实测对比」里实测过的那几个；按第二节判据统计候选仓库的贡献者数据。
3. 记住第 12 个月的改道条件：没有行业内主动接触、没有合并 PR，就转路径 B。

---

*2026-12-07 整理。仓库贡献者数据查于 2026-12-03；ETHGlobal 赛程、赞助商与奖项查于 2026-12-07；94 个外链同日经浏览器逐条打开核验，途中修掉三个写错的域名（FATF 是 fatf-gafi.org 不是 fatf-gaf.org、Notabene 文档在 devx 子域、Glenbrook 已迁到 glenbrook.com）。多数行业站点有 Cloudflare 质询，curl 会 403 或因 DNS 污染假失败，日后复核请用浏览器。建议每半年用 3.9 的数据源重新校准。文中不给薪资数字：美国 base 档需要美国工作许可、与你无关，你能拿的是 global remote 档，且多按地理系数打折，谈判时以对方书面报价为准。本文不是法律或税务意见。*
