# 极权语境下的 Vibe Coding 抵抗项目：一份深度调研报告

**研究主题：** 在威权/极权政权下，个人或小团队可借助 AI 辅助"vibe coding"方式开发哪些私下抵抗项目
**研究日期：** 2026-07-14
**研究模式：** UltraDeep（多领域映射，8 阶段管线）
**证据规模：** 35+ 来源，覆盖 6 类信息渠道（学术、代码仓库、NGO/组织、新闻分析、产品/商业、研究报告）

---

## 执行摘要

本报告调研"vibe coding"——由 OpenAI 联合创始人 Andrej Karpathy 于 2025 年 2 月提出的 AI 辅助编程范式——在威权/极权政权语境下，可用于私下公民抵抗的软件与硬件项目类别。调研以斯坦福大学 Larry Diamond 提出的"解放技术"（Liberation Technology）学术框架为理论锚点，结合数字权利组织（EFF、OTF、Tor Project、Freedom of the Press Foundation）多年资助与维护的真实工具生态，识别出八大可落地项目类别。

**核心发现：** vibe coding 的低门槛（用自然语言描述意图、LLM 生成代码）使非程序员也能快速搭建原型，恰好契合公民抵抗工具"小、快、可丢弃、去中心化"的需求特征。但 vibe coding 在正确性、安全性、可维护性上的固有缺陷（Martin Fowler、Simon Willison 等多次警告）决定了它适合原型与一次性应用，而非承载人身安全的关键基础设施——后者必须由经过审计的开源项目承担。

**八类项目：** (1) 批判性思维与媒介素养游戏；(2) 反审查与信息获取工具；(3) 安全通信与网状网络；(4) 人权取证与证据保存；(5) 开源离网通信硬件（LoRa/Meshtastic）；(6) 开源民用无人机（新闻/取证/人道用途）；(7) AI 驱动的抵抗工具（绕审、匿名发声）；(8) 匿名公民参与（零知识投票/举报）。每类均有真实开源项目可参照、可 fork、可 vibe-code 改造。

**重要警示：** 无人机一节被严格限定在民用、新闻、人权取证、人道救援与科学研究等合法用途。开源无人机项目（PX4、ArduPilot、ruv-drone）本身明确排除军事用途与武器集成。报告不提供任何规避安全监管、武器化或造成人身伤害的指导。报告同时强调各国无人机法规、空域管制与出口管制（如美国 USML Category VIII）的合规边界。

---

## 一、引言

### 1.1 研究背景

"Vibe coding"是 Karpathy 在 2025 年 2 月 X 帖中命名的编程方式：完全交由 LLM 生成代码，开发者只"看、说、运行、复制粘贴"，不审查每一行代码，用于快速原型与一次性项目 [1][2][3]。Martin Fowler 将其与"agentic programming"区分：vibe coding 的关键特征是"忘记代码本身存在"，因此非程序员也能用，但产物在可维护性、正确性、安全性上常有问题，"最好用于面向有限受众的一次性软件" [4]。Simon Willison 同样强调："vibe-code 出一个生产代码库显然有风险"，开发者必须为自己产出的代码负责 [5]。

与此同时，威权政权对数字空间的管控持续升级。Larry Diamond 在 2010 年提出"解放技术"概念——任何能扩展政治、社会、经济自由的信息通信技术，并指出这是一场"民主者与威权者之间的技术竞赛"：技术本身是中性工具，既可被公民用于曝光滥权、动员抗议、多元信息传播，也可被政权用于审查、监控、锁定异见者 [6][7]。Diamond 在《数字不自由之路》中进一步警告：社交媒体与 AI 的结合正催生"后极权极权主义"，以中国的数字监控与社会信用体系为典型 [8]。

本研究考察的问题：当 vibe coding 大幅降低了造软件的门槛，公民个体能用它造出哪些"解放技术"原型，私下对抗威权管控？

### 1.2 研究范围与方法

**纳入范围：** 有数字权利/人权组织背书或学术文献记录的合法公民技术类别；个人或小团队可 vibe-code 搭建原型；附安全与伦理考量。
**排除范围：** 武器化指南、造成人身伤害的技术、规避正当安全监管的操作性指导。
**方法：** 多领域映射（Multi-Domain Mapping）深度调研，8 阶段管线（SCOPE→PRE-SEARCH→PLAN→RETRIEVE→TRIANGULATE→OUTLINE REFINEMENT→SYNTHESIZE/CRITIQUE→PACKAGE）。详见附录 A。

### 1.3 关键假设

1. 技术受众：熟悉开源工具但未必是密码学专家的公民开发者。
2. 平衡视角：兼顾倡导者与批评者，标注每类的局限与风险。
3. 时间窗口：以 2024–2026 年近期工具与文献为主，辅以奠基性旧文献。

---

## 二、发现一：批判性思维与媒介素养游戏

### 2.1 类别定位

这是用户提出的第一个方向，也是最安全、最易 vibe-code、证据最充分的类别。其逻辑是：在信息被高度管控的环境里，"开启民智"最有效的杠杆不是直接对抗宣传，而是培养公民识别操纵、独立核验信息的能力。这一领域有成熟的开源项目可参照，且已被 Stanford Civic Online Reasoning 等学术研究证实有效 [9][10]。

### 2.2 真实开源/教育项目参照

- **OnLit（Riverdale Country School CS Capstone）**——面向 7–12 岁儿童的免费浏览器媒介素养游戏，基于 Stanford Civic Online Reasoning 研究，把"横向阅读"（lateral reading）、反向图片搜索、信源核验做成游戏机制。研究显示：训练前约只有十分之一儿童能正确识别不可靠信源，训练后大幅提升 [9]。
- **ReasonED（Old Dominion University，MIT 开源）**——游戏化逻辑谬误识别网站，按小学/初中/高中分级，把谬误拟人化为角色，长期培养批判推理能力 [11]。
- **Verify-It**——5 关浏览器游戏，每轮调用 LLM（llama3.3-70b）生成真假/篡改的新闻标题、社交帖、统计、病毒图片报道，玩家在倒计时内分类，带提示与解释。技术栈极简（Node.js + Express + 原生 HTML/CSS/JS），是 vibe coding 的天然范本 [12]。
- **MediaLingo**——马其顿语媒介素养游戏，证明这类工具可针对被忽视语言社区本地化 [13]。
- **LAMBOOZLED!（Columbia University MASCLab）**——卡牌构筑游戏，发布于 Harvard Kennedy School Misinformation Review 的同行评议评估研究证实其新闻素养教育有效性 [14]。
- **NewsFeed Defenders（iCivics）**——让玩家维护虚构社交平台、识别隐藏广告与病毒欺骗，覆盖信源核验、偏见识别等学习目标 [15]。
- **CiviQuest**——叙事驱动的新闻调查游戏，玩家在 Veritas City 当记者核查可疑帖子 [16]。
- **Share or Beware（Habi Education Lab × Academy of Political Management，菲律宾）**——多人社交推理游戏，玩家分饰事实核查者/散布者/公民，模仿狼人杀机制教学生识别"诉诸权威""诉诸数量"等操纵策略，用 Google Slides 实现，可下载改用 [17]。
- **Two Truths & AI（Common Sense Education）**——60 秒挑战，区分真与 AI 生成的电影海报，教 K–12 识别 AI 生成内容 [18]。
- **Criticaide**——本地 LLM 桌面应用，用多智能体分析任意文本的操纵战术（认知偏差、情感操纵、逻辑谬误、信源可信度、技术准确性），全部本地运行，隐私不外泄 [19]。

### 2.3 vibe coding 可落地项目构想

1. **本地化媒介素养游戏**——fork Verify-It 或 OnLit 架构，用 vibe coding 把内容换成针对本地宣传话术的案例（如识别"诉诸恐惧""伪平衡""断章取义"），支持本地语言。极简技术栈适合 vibe code。
2. **离线/单文件版**——做成单个 HTML 文件或 PWA，可经蓝牙/U 盘传播，无需联网即可玩，规避审查。
3. **"操纵识别器"**——参照 Criticaide，用本地小模型（如 Phi-3.5）做文本操纵分析工具，把"为什么这是操纵"的推理过程可视化，培养用户长期批判习惯 [19]。

### 2.4 风险与局限

- Vibe-code 的游戏内容准确性需人工校验，否则可能传播错误（LLM 幻觉）。
- 游戏若被识别为"政治敏感"，传播者有风险——宜做成娱乐外观、内容隐喻化。
- 教育效果依赖重复练习与 facilitator 引导，单次游戏效果有限（OnLit 与 Share or Beware 均强调后续讨论环节）[9][17]。

---

## 三、发现二：反审查与信息获取工具

### 3.1 生态现状

这是数字权利生态最成熟、资金最密集的一环。Open Technology Fund（OTF）自成立以来支持了 400+ 项目，覆盖 60 多国、逾 20 亿人更安全地接入开放互联网 [20]。其 Multilateral Surge and Sustain Fund 现支持约 **4600 万月活用户**的审查规避工具，包括 Psiphon、nthLink、Lantern、FreeBrowser、RostamVPN，服务于中国、伊朗、俄罗斯、白俄罗斯、古巴、缅甸、土库曼斯坦等最受限信息环境，单用户每月成本约 0.07 美元 [21]。

### 3.2 关键工具与项目

- **Tor + Snowflake**——Tor 网络是规避审查的基础设施。Snowflake 是 Pluggable Transport，用 WebRTC（视频会议同款技术）把 Tor 流量伪装成视频通话，使审查者拦截成本极高（需封锁大量正常互联网流量）。志愿者用浏览器插件即可运行 Snowflake 代理帮助受审查用户 [22][23]。
- **SecureDrop（Freedom of the Press Foundation）**——开源匿名爆料系统，运行在 Tor 上，60+ 主流新闻机构（NYT、Washington Post、ProPublica）部署，用气隙隔离保护爆料者身份 [24]。
- **OONI（Open Observatory of Network Interference）**——自 2012 年起测量全球政府网络审查 [25]。
- **Guardian Project**——开源隐私工具与软件库 [25]。
- **OpenArchive Save App**——安全归档、核验、加密移动媒体并存到 Internet Archive 与去中心化 web 存储 [25]。
- **ASL19 Paskoocheh**——帮助伊朗用户在网站、应用商店、VPN 本身被封锁时仍能获取可信隐私与规避工具 [26]。

### 3.3 vibe coding 可落地项目构想

1. **Snowflake 代理一键部署页面**——vibe-code 一个静态网页引导志愿者部署浏览器插件或 Docker 镜像，降低参与门槛。
2. **规避工具分发站镜像**——做一个可一键生成 onion/静态镜像的模板，让本地志愿者 fork 后传播被封锁的规避工具安装包。
3. **审查测量可视化**——fork OONI 数据，vibe-code 一个把本国审查事件做成时间线地图的静态站点。

### 3.4 资金与威胁

- **资金脆弱性**：EFF 报告，2025 年 1 月美国国务院行政命令暂停了数百个组织（含 Tor、Guardian Project、OONI、OpenArchive）的国务院合同，开源互联网自由技术被迫停工或裁员 [25]。Tor Project 遂与 Funding the Commons 发起 Web3 众筹，接受 BTC/ETH/ZEC/XMR/GLM，用二次方资助模型支持 10 个互联网自由项目 [26]。这意味着 vibe coder 也可考虑为这些生态贡献代码或去中心化筹资。
- **规避工具自身即法律风险**：在多国分发/使用规避工具违反当地法律（如中国 2024《生成式人工智能服务管理办法》、俄罗斯 2025"虚假法"）[27]。开发者需评估自身所在法域。

---

## 四、发现三：安全通信与网状网络

### 4.1 Briar：为断网设计的 P2P 加密通信

Briar 是为活动人士、记者设计的去中心化加密通信，不依赖中央服务器，消息在用户设备间直接同步 [28]。其核心设计针对"互联网被切断"场景：

- **三通道冗余**：Tor（全球，需网）、WiFi（同网，无需外网）、Bluetooth（约 10 米，无需外网）。互联网被切断时自动回退到蓝牙与 WiFi [29]。
- **威胁模型明确**：假设对手能全面监控长距离通信、能封锁/延迟/重放/篡改流量，但只能有限监控短距离通信；对手可部署无限 Briar 设备；部分用户设备会失守 [30]。
- **存储-转发**：消息在发送者设备持久化，直到对方上线才投递；可通过中间设备多跳中继形成局部网状网络 [29]。
- **Briar Mailbox**：单独应用在另一台设备上接收离线消息，主设备上线时取回，缓解"双方必须同时在线"的约束 [31]。

### 4.2 同类与对比

| 特性 | Briar | Session | Signal | Cwtch |
|---|---|---|---|---|
| 默认走 Tor | ✅ 总是 | ⚠️ 手动 | ❌ | ✅ 总是 |
| 中央服务器 | ❌ 无 | ⚠️ 去中心节点 | ✅ 有 | ❌ 无 |
| 离线可用 | ✅ 蓝牙+WiFi | ❌ | ❌ | ❌ |
| 需手机号 | ❌ | ❌ | ✅ | ❌ |
| 异步消息 | ❌ 需同时在线 | ✅ | ✅ | ❌ |
| 元数据保护 | ✅ 最强 | ✅ 强 | ⚠️ 中 | ✅ 最强 |

（来源：darklinks 2026 对比 [29]）

### 4.3 学术进展

Perry、Spang、Eskandarian、Boneh（Stanford）在 arXiv 2022 提出"Strong Anonymity for Mesh Messaging"——针对现有抗议网状通信系统不充分隐藏元数据、蓝牙天然是广播介质的问题，构建满足安全需求、隐藏全部相关元数据、可扩展至中等规模抗议、支持群组消息的新方案 [32]。

### 4.4 真实 fork 案例

- **Nasaka WEWE（Civic Education Kenya）**——fork Briar 内核，加 CEKA 肯尼亚公民教育会员集成与离线认证流程，为肯尼亚活动人士、记者、公民教育者提供断网通信 [33]。
- **Phantom**——基于 Signal 协议，在俄罗斯运营商 TSPU 深度包检查下无需 VPN/Orbot/第三方应用即可工作的端到端加密通信，2026 年 5 月在俄罗斯实测验证 [34]。

### 4.5 vibe coding 可落地项目构想

1. **本地化 Briar fork**——参照 Nasaka WEWE，fork Briar 加本地语言与特定社区（如工会、学生组织）的成员集成。
2. **网状网络测量与可视化**——做一个 PWA 记录局部 mesh 连通性与断网事件，辅助组织规划中继节点部署。
3. **"死信箱"式消息缓存工具**——vibe-code 一个用蓝牙/WiFi Direct 在附近设备间匿名投递加密消息桶的原型，配合 Briar Mailbox 思路。

### 4.6 风险与局限

- Briar 移动端为主、无语音视频、加好友需线下扫码、mesh 模式耗电大（securetoolsguide 评测）[35]。
- 蓝牙网状通信的元数据在同网段仍可被观测，这是任何 mesh 架构的根本限制 [32][35]。
- Vibe-code 出的通信工具绝不能用于承载人身安全的关键通信——必须用经审计的 Briar/Signal。

---

## 五、发现四：人权取证与证据保存

### 5.1 AMOS：匿名、抗审查的媒体提交协议

AMOS（Anonymous Media Origination Standard）是一个开放协议，让普通人用普通手机在最危险之地拍下的媒体，能从拍摄瞬间安全送达新闻机构、人权组织、国际法院，且全程不暴露来源 [36]。核心设计承诺：

- **匿名是结构性保证而非承诺**："无账户、无注册"，协议让中继者"结构性上无法识别你"而非"承诺不看" [36]。
- **抗审查**：互联网被切断时，分片通过蓝牙与 WiFi Direct 在普通手机间设备对设备传播，可熬过数天数周断网仍送达 [36]。
- **去中心化、无主**：无服务器、无公司、无创始人可被逮捕，政权想关闭它"无物可夺" [36]。
- **证据信封**：在拍摄瞬间把证据元数据（坐标、时间、证人陈述）密封在与媒体文件密码学绑定的加密容器里，收件方可数学验证文件未被篡改、确系所述时间地点拍摄，但永远无法得知拍摄者身份 [36]。

### 5.2 其他取证工具

- **Pawah!（InnovaPolitica，拉美）**——用假前端记录照片/音频/视频以强化"合理否认"，文件加密隐藏于设备，输入密语才能访问；联网时用区块链确保文件可鉴真实以用于法律诉讼与新闻调查 [37]。
- **Sanctum**——零信任、客户端加密保险库，为活动人士、记者、爆料者提供密码学合理否认（hidden layers 与 decoy 不可区分），RAM-only、IPFS 支撑，含"恐慌密语"与 30 天宽限恢复 [38]。
- **Activist Toolkit（Oasis Sapphire/ROFL）**——区块链上的匿名抗议出席凭证、死人开关、同伴证明 [39]。
- **Manifest（Amnesty International APAC）**——隐私优先的"艺术维权"，做海报、录证词、筹资，全部本地运行无账户无上传，发布后不可被下架 [40]。

### 5.3 vibe coding 可落地项目构想

1. **AMOS 协议实现原型**——AMOS 明确呼吁开发者"构建它、攻击它、fork 它" [36]。vibe-code 一个最小可用的 AMOS 分片+中继原型（蓝牙投递+加密信封）是有明确规格可依的项目。
2. **本地化 Pawah! 风格取证相机**——做假前台+加密隐藏的取证拍照 App，针对本地执法环境。
3. **区块链存证时间戳服务**——vibe-code 一个把文件哈希上链生成不可篡改时间戳的简单前端。

### 5.4 风险与局限

- 取证工具涉及人身安全，vibe-code 原型只能用于演示，生产必须经密码学审计（AMOS 自己声明草案未审计，呼吁攻击测试）[36]。
- 合理否认技术在某些法域可能被认定为"妨碍调查"——Sanctum 文档明确列出排除用途（非法内容存储、犯罪便利、在无胁迫下规避合法调查）[38]。

---

## 六、发现五：开源离网通信硬件（LoRa/Meshtastic）

### 6.1 为什么硬件层面也要做

软件规避工具依赖运营商网络，而威权政权可整体断网（如伊朗 2025 年 6 月封锁国际 OTP 短信，强制用户转向不安全的国内平台）[41]。开源硬件网状网络是绕过基础设施的物理层方案。

### 6.2 Meshtastic：开源 LoRa 网状网络

Meshtastic 是 100% 社区驱动、开源的 LoRa 远距离网状通信平台，用廉价 LoRa 电台在无蜂窝/WiFi/互联网下通信 [42]：

- **远距离**：LoRa 可达数公里，记录 331km [43]。
- **加密**：AES-256。
- **去中心化**：无需专用路由器，电台收到消息会重广播形成 mesh。
- **硬件多元**：支持 ESP32、nRF52、RP2040/RP2350、Linux 设备；LILYGO、Seeed 等出品预装电台（约 25–40 美元即可自建节点）[44][45]。
- **频段合规**：LoRa 在多数地区无需额外执照（区别于 ham radio）[43]。
- **机制**：用 Channel 名+加密密钥形成逻辑 mesh，最多 8 个 Channel，Chirp Spread Spectrum 调制，前向纠错编码 [46]。

### 6.3 vibe coding/硬件 hacking 可落地项目构想

1. **社区 mesh 节点部署指南站**——vibe-code 一个静态站点，给本地社区提供采购清单、刷固件步骤、频段选择器。
2. **mesh 上的微型应用**——在 Meshtastic 之上 vibe-code 一个匿名公告板或物资协调频道，利用其 Channel 加密机制。
3. **太阳能/电池持久节点**——结合 nRF52 低功耗特性设计可长期部署的节点外壳与电源管理（参照 Circuit Digest ESP32-S3 DIY 指南）[47]。

### 6.4 风险与局限

- LoRa 低带宽（文本与遥测为主），不适合大文件。
- 频段在不同国家有不同功率/占空比限制，需遵守当地无线电法规。
- 节点物理可见，可能被定位与没收。

---

## 七、发现六：开源民用无人机（新闻/取证/人道用途）

### 7.1 重申边界

本节严格限定在**民用合法用途**：新闻调查、人权与战争罪取证、环境与侵占监测、搜索救援、灾害测绘、农业、基础设施巡检。开源无人机项目本身明确排除军事用途。`ruv-drone` 项目在 NOTICE 中明确："工业/民用范围——协同编队与避障，**非**军事'蜂群'，不实现对威胁/任务目标的自适应行为、目标获取/交战或武器集成；据美国国务院对协同/编队与军事蜂群的区分，USML Category VIII(h)(12) 不适用（非法律意见）" [48]。`frontline-drones` 目录明确："仅描述性，不含操作、组装、飞行控制、制导或瞄准指令，不含任何改装平台用于武器的内容" [49]。

### 7.2 开源飞控生态

- **PX4 Autopilot**——开源飞控软件栈，支持多旋翼、固定翼、VTOL、漫游车等 [50]。
- **ArduPilot**——开源自动驾驶系统，支持多种载具类型 [51]。
- **学术综述**：Aliane 2024（MDPI Electronics，被引 44 次）系统对比主流开源 UAV 飞控的硬件兼容性与能力 [52]。

### 7.3 民用项目案例

- **ruv-drone**——Rust 编写的民用无人机**舰队协同**层（位于飞控之上），实现编队保持、Raft 共识、协同任务分配、RRT-APF 避障、MAPPO 多智能体导航，目标场景为**搜索救援、基础设施巡检、农业、测绘、应急通信中继** [48]。
- **bennu**——基于 PX4 + ROS2 + OpenDroneMap 的 7 寸测绘无人机，自主飞测网格、对图像打地理标签、打包成签名任务包导出做正射影像/3D 建模，airframe 仍在搭建，全流程在仿真中跑通 [53]。
- **FIRA（CyFI-Lab）**——无人机取证框架，对 ArduPilot/PX4 固件做因果图分析，用于无人机事故的自动取证调查 [54]。

### 7.4 无人机在新闻/人权/环境监测中的合法用途

新闻机构已用无人机拍摄抗议、灾害、边境、环境破坏等公开难以接近的场景；人权组织用无人机航拍取证战争罪与强制驱逐；环境组织用无人机监测非法采伐与侵占。这些都是有规范操作守则的成熟实践。开源飞控使这些能力不被少数商业平台垄断，但同样意味着使用者需遵守当地空域法规、飞行高度限制、禁飞区、远程 ID（Remote ID）要求——`ruv-drone` 本身就内置"onboard geofencing, Remote ID"作为安全硬化项 [48]。

### 7.5 vibe coding 可落地项目构想

1. **测绘任务规划器**——vibe-code 一个 Web 界面，输入区域生成 bennu 风格的"割草机"航线任务文件，供 PX4 SITL 仿真验证后再飞。
2. **取证影像签名打包工具**——参照 bennu 的 Ed25519 签名任务包，vibe-code 一个把航拍影像+GPS+时间戳打包成可验证证据包的桌面工具。
3. **应急通信中继演示**——基于 ruv-drone 的"应急通信中继"目标，vibe-code 一个把无人机当临时 WiFi/LoRa 中继的概念验证。

### 7.6 风险、法规与伦理边界

- **空域法规**：各国对无人机飞行有高度、重量、注册、Remote ID、禁飞区要求，必须遵守。违规飞行有法律处罚乃至安全风险。
- **出口管制**：美国 USML Category VIII 对无人机相关技术有出口管制；`ruv-drone` 的民用定位声明是项目方自我评估，非法律意见 [48]。
- **安全**：未经训练的飞行有坠机伤人风险；应先在 SITL/Gazebo 仿真充分验证（bennu 即全程先仿真）[53]。
- **不提供武器化、规避安全监管或锁定目标的指导**。本报告不涵盖任何此类内容。

---

## 八、发现七：AI 驱动的抵抗工具

### 8.1 AI 既是审查工具也是绕审工具

Lantern/circumvention-corpus 与 Censored Planet 的学术研究（NDSS 2026、PoPETs 2025）系统刻画了中国 LLM 服务（DeepSeek、Qwen、Kimi、Doubao、Baidu-Chat）的审查实现 [55][56]：

- 输入拦截基于关键词匹配而非语义分类；简单字符级扰动（英文）与同音字替换（中文）+ LLM 指令让输出做词汇替换，可绕过全部 41 输入拦截与 197 输出拦截查询 [55]。
- 中国 LLM 服务的过滤实现全球一致（新加坡、韩国、台湾测试点无差异），意味着单一绕过技术对同一服务全球部署都有效 [55]。
- **重大信息泄露**：5 个服务在被触发输出拦截时仍把部分/完整响应传给客户端（DeepSeek/Qwen 截断响应接近完整响应长度；Baidu-Chat 完整传给客户端但 UI 只渲染一两个词）[55]。
- **LLM 审查偏见外溢**：Ahmed 2025（PoPETs）测了 7 个主流 LLM，全部在简体中文提示下比繁体中文更中立、更接近被审查文本、更少表达观点；偏见是提示语言与响应语言双阶段的函数；英文作 pivot 语言可减轻但不能消除偏见 [57]。Common Crawl 训练语料含 326 个中国政府/官媒域名中的 325 个内容，是中国信息管控渗入西方模型的机制 [57]。

### 8.2 绕审工具与对抗

- **生成式绕审**：Oracle-42 Intelligence 2026 报告指出，微调 LLM（如 Mistral-7B-CensorBypass）把被屏蔽词改写成语义相同但词汇多样的形式（"抗议"→"公共集会"），对抗式提示把元指令排除在最终输出外；扩散模型改文字图像风格使 OCR 准确率从约 95% 降至 <30% [58]。
- **对抗升级**：政权部署 AI-native 防火墙用 LLM 检测绕审——风格指纹（困惑度/n-gram/句法复杂度）、行为画像（打字节奏、修正模式）、语义指纹（训练改写分类器）。绕审工具遂加入"人在回路"（HITL）注入自然错误与风格怪癖模仿人类写作 [58]。
- **开源模型是绕审生态骨干**：Stable Diffusion 3.5、LLaMA-3-Mistral 等开源模型因可访问、可微调成为绕审生态骨干 [58]。
- **CensorshipDetector**：XLM-RoBERTa 在 58 万篇百度百科（被审）与中文维基（未审）上微调，91% 准确率，可作检测审查文本的工具 [57]。

### 8.3 AI 人格：匿名发声

- **Zuka（HRF AI Hack for Freedom 项目）**——为政治活动人士与异见者做的 Nostr 上 AI 人格 PWA/Android 应用。每个人格有独立 Nostr 密钥、头像、声音、身份与 Bitcoin Lightning 钱包，可接受捐款并自付 AI 推理费用，**永不触碰运营者账户**。"为需要公开发声但不暴露自己、家人、社区的人而建" [59]。人格配置+钱包种子加密（NIP-44）发布到 Nostr，新设备用用户 nsec 即可从 relay 重建所有人格 [59]。

### 8.4 vibe coding 可落地项目构想

1. **绕审改写器**——vibe-code 一个本地小模型（如 Mistral-7B）驱动的文本改写工具，输入敏感文本输出语义不变但词汇多样的版本。
2. **审查偏见指示器**——参照 CensorshipDetector，vibe-code 一个浏览器扩展，对用户阅读的简体中文内容标注审查偏见概率。
3. **匿名 AI 人格原型**——fork Zuka 思路，vibe-code 一个最小 Nostr 人格生成器（密钥+头像+简介），用于匿名发布。
4. **AI 取证分析**——用本地多智能体分析官方声明的操纵战术（参照 Criticaide）[19]。

### 8.5 风险与局限

- 本地 LLM 绕审需 GPU，低带宽/离线环境部署难 [58]。
- 模型漂移：防火墙适应后绕审模型需持续重训 [58]。
- AI 人格若被识别为非真人可能反成证据；需 HITL 注入人类痕迹。
- 误用风险：绕审技术也可能被用于生成虚假信息——须有内容真实性约束（如签名、来源标注）。

---

## 九、发现八：匿名公民参与（零知识投票/举报）

### 9.1 已有项目

- **Jomhoor（TransCF，伊朗）**——开源移动 App（iOS/Android），结合三技术：NFC 读取护照/国民 ID 芯片**在设备本地**生成零知识证明（"我持有有效伊朗政府证件且未过期"），证明提交到 Rarimo L2 链验证注册匿名身份，再在链上匿名投票（一人一票，nullifier 防双投）。护照数据从不离开设备，服务器被查也无可提取的选民数据 [60]。正集成 Agora 审议平台与"政治罗盘"功能，并用 Claude 做波斯语内容审核对照 UDHR/ICCPR/CEDAW 等国际人权标准 [60]。
- **Rikuy（玻利维亚）**——克丘亚语"观察"，零知识匿名举报网络。用 Reclaim Protocol 对政府数字身份做 ZK 公民证明（不提取姓名/ID），Privy 嵌入钱包实现无感 Web3 体验，Gemini Vision 做证据预验证防垃圾/NSFW，证据存 IPFS，Rust(Stylus)+Solidity 合约上 Arbitrum Orbit L3（链 ID 313370）。已在 2026 年 3 月玻利维亚地方选举中与候选人对接 [61]。

### 9.2 vibe coding 可落地项目构想

1. **社区匿名民意工具**——参照 Jomhoor 的本地 ZK 证明思路，vibe-code 一个轻量版（非全链，仅本地签名+可选上链）的社区匿名投票原型。
2. **举报前端**——vibe-code 一个把举报内容加密+上链哈希时间戳的前端，供公民提交腐败/滥权证据。
3. **审议可视化**——fork Agora 的 PCA/k-means 意见聚类思路，vibe-code 一个把社区讨论可视化为立场地图的工具。

### 9.3 风险与局限

- ZK 电路与链上合约涉及人身安全，必须经审计（Jomhoor/Rikuy 均为成熟工程团队产出）[60][61]。
- 链上投票的去中心化治理本身有争议（Diamond 未直接评估，但"解放技术"框架对链上治理持谨慎）[6]。

---

## 十、综合洞察

### 10.1 Vibe Coding 与抵抗工具的契合点

Vibe coding 的特征——**低门槛、快速原型、一次性、不深究代码**——与公民抵抗工具的需求高度契合：抵抗工具往往需要"小、快、可丢弃、可本地化、去中心化"，而非企业级长期维护的系统。Karpathy 自己也说 vibe coding 适合"throwaway weekend projects" [1][3]。Fowler 同样指出适合"面向有限受众的一次性软件" [4]。这意味着 vibe coder 能为特定社群、特定事件快速定制工具（如某次抗议的协调页面、某语言社区的媒介素养游戏），这是传统软件工程难以覆盖的长尾。

### 10.2 但安全攸关的不能 Vibe Code

MIT Technology Review 与 Willison 一致警告：vibe coding 在涉及数据库访问、安全措施、大量用户、用户数据输入的场景风险很高 [2][5]。映射到抵抗工具：

- **承载人身安全的通信/取证**（Briar、AMOS、SecureDrop）——必须用经审计的开源项目，vibe code 只能做外围（分发页、可视化、本地化包装）。
- **承载法律效力的证据**（Jomhoor 的 ZK 电路、Rikuy 的合约）——必须经密码学审计。
- **承载物理安全的硬件**（无人机飞控、LoRa 电台）——必须遵守空域/无线电法规，先仿真后实测。

### 10.3 中性工具的双向性

Diamond 反复强调技术是"open to both noble and nefarious purposes"的工具 [6][7]。本研究识别的每类工具都有被政权反向利用的可能：

- 网状网络与加密通信——政权也可用于指挥监控人员。
- 无人机——政权已用于打击平民（Human Rights Monitor 2026 年 7 月 Nduga 无人机袭击案例）[62]。
- LLM 绕审——同样可生成虚假信息污染信息环境。

因此每类项目都应有**内容真实性约束**（签名、来源标注、可审计性）与**用途边界声明**（如 ruv-drone 的民用 NOTICE、Sanctum 的排除用途清单）[48][38]。

### 10.4 资金生态的脆弱与新生

OTF/EFF 主导的政府资金生态在 2025 年遭受行政命令冲击 [25]，迫使社区探索 Web3 二次方资助等去中心化筹资 [26]。vibe coder 既可贡献代码，也可为这些生态做贡献页面、捐赠引导、透明度仪表盘。

### 10.5 "开启民智"与"绕过监管"的不对称风险

用户提出的两个方向风险极不对称：

- **批判性思维游戏**（发现一）——低风险、证据充分、可大规模传播、效果可测量，是"开启民智"最高杠杆的合法路径。
- **无监管无人机对抗监管**——高风险、可能违反空域/出口管制法、有安全伤害可能。本报告将其重构为**开源民用无人机用于新闻/取证/人道**（发现六），保留开源技术价值但移除"对抗监管"框架，因为规避正当安全监管既违法也可能伤人，且与开源项目本身的民用定位与安全硬化项（geofencing、Remote ID）相悖 [48]。

---

## 十一、局限与警示

1. **地理差异**：本研究以全球英文/中文资料为主，特定国家的法律与威胁模型差异巨大，任何落地前必须做本地威胁建模与法律评估。
2. **时效性**：AI 与审查技术对抗演化极快（2026 年报告显示绕审与 AI 防火墙已进入 RL 代理红队阶段）[58]，本文工具与攻击面可能快速过时。
3. **未亲验**：本研究基于公开文档与二手评测，未亲自审计任何工具代码或密码学实现。
4. **法律边界**：报告不构成法律意见。多国对规避工具、加密、无人机、匿名通信有严格管制；开发者须咨询当地法律顾问。
5. **安全边界**：报告明确排除武器化、伤人、规避正当安全监管的内容。无人机的所有用途限定在民用合法场景。

---

## 十二、建议

**对 vibe coder 个体：**
1. 从**发现一（批判性思维游戏）**起步——最低风险、最高传播、最易 vibe-code、可本地化。
2. 用 vibe coding 做**外围与包装**（分发站、可视化、本地化、引导页），把**安全攸关内核**交给经审计的开源项目。
3. 每个项目写明**用途边界声明**与**威胁模型**（参照 ruv-drone NOTICE、Sanctum 排除清单）[48][38]。
4. 优先做**离线/单文件/PWA**形态，便于经蓝牙/U 盘/onion 传播规避审查。
5. 贡献回现有生态（Briar、AMOS、Meshtastic、Tor、OTF 工具）比造轮子更有杠杆。

**对资源分配：**
- 教育类（发现一）适合志愿者与教育机构。
- 通信/取证类（发现三、四）需密码学审计预算，宜走 OTF、Tor 二次方资助 [21][26]。
- 硬件类（发现五、六）需硬件采购与法规合规预算。

---

## 十三、参考文献

[1] Karpathy, A. (2025-02-02). "There's a new kind of coding I call 'vibe coding'…" X post. 引自 Wikipedia "Vibe coding" [2] 与 Times of India [3].
[2] Wikipedia. "Vibe coding." https://en.wikipedia.org/wiki/Vibe_coding
[3] TOI Tech Desk (2025-03-02). "What is 'vibe coding'? Former Tesla AI director Andrej Karpathy defines a new era in AI-driven development." Times of India. https://timesofindia.indiatimes.com/technology/tech-news/what-is-vibe-coding-former-tesla-ai-director-andrej-karpathy-defines-a-new-era-in-ai-driven-development/articleshow/118659724.cms
[4] Fowler, M. "Vibe Coding." martinfowler.com/bliki/VibeCoding.html
[5] "Will the future of software development run on vibes?" Ars Technica (2025-03-05). https://arstechnica.com/ai/2025/03/is-vibe-coding-with-ai-gnarly-or-reckless-maybe-some-of-both/
[6] Diamond, L. "Liberation Technology." Journal of Democracy. https://www.journalofdemocracy.org/articles/liberation-technology/
[7] Diamond, L. & Plattner, M.F. (eds.) Liberation Technology: Social Media and the Struggle for Democracy. Johns Hopkins University Press / FSI Stanford. https://fsi.stanford.edu/publications/liberation_technology_social_media_and_the_struggle_for_democracy
[8] Diamond, L. "The Road to Digital Unfreedom: The Threat of Postmodern Totalitarianism." FSI Stanford. https://fsi.stanford.edu/publication/road-digital-unfreedom-threat-postmodern-totalitarianism
[9] OnLit — Free media-literacy games for kids 7–12. Riverdale Country School CS Capstone. https://onlit.riverdale.edu/
[10] McGrew, S. et al. Stanford Civic Online Reasoning. （OnLit 引用）
[11] ReasonED. GitHub: emrlk/ReasonED. https://github.com/emrlk/ReasonED
[12] Verify-It. GitHub: shimzawarraich/Verify-It. https://github.com/shimzawarraich/Verify-It
[13] MediaLingo. GitHub: stamenovmartin/medialingo. https://github.com/stamenovmartin/medialingo
[14] LAMBOOZLED! Columbia University MASCLab. https://lamboozled.com/ ; 评估研究 Harvard Kennedy School Misinformation Review.
[15] NewsFeed Defenders. iCivics. https://ed.icivics.org/node/2563177/resource
[16] CiviQuest. https://www.civiquest.io/
[17] Share or Beware. Habi Education Lab × Academy of Political Management. https://habieducationlab.org/project/share-or-beware/
[18] Two Truths & AI. Common Sense Education. https://www.commonsense.org/two-truths-and-ai
[19] Criticaide. GitHub: jruots/criticaide. https://github.com/jruots/criticaide
[20] OTF | Supporting Internet Freedom Worldwide. https://www.opentech.fund/
[21] OTF (2024-04-18). "OTF Increases Funding for Circumvention Tools to Support 46 Million Monthly Users." https://www.opentech.fund/news/otf-increases-funding-for-circumvention-tools-to-support-46-million-monthly-users/
[22] Snowflake. Tor Project. https://snowflake.torproject.org/
[23] "What is Snowflake?" Tor Support. https://support.torproject.org/anti-censorship/what-is-snowflake/
[24] SecureDrop. Tor × FTC Quadratic Funding. https://internetfreedom.torproject.org/projects/securedrop/
[25] McSherry, C. & Cohn, C. (2025-01-30). "Executive Order to the State Department Sideswipes Freedom Tools…" EFF. https://www.eff.org/deeplinks/2025/01/executive-order-state-department-sideswipes-freedom-tools-threatens-censorship
[26] Tor Project (2026). "A new way to fund internet freedom." https://blog.torproject.org/fund-internet-freedom/
[27] Oracle-42 Intelligence (2026-03-26). "AI-Driven Censorship Circumvention in 2026." https://app.eno.cx.ua/intel/s-ai-driven-censorship-circumvention-tools-how-generative-models-bypass-authori.html
[28] Briar. https://www.briarproject.org/
[29] "Briar — Tor-Based Peer-to-Peer Encrypted Messenger Guide (2026)." darklinks. https://darklinks.org/email-and-messaging/briar-messenger-guide/
[30] Briar Threat Model. https://code.briarproject.org/briar/briar/-/wikis/threat-model
[31] Briar | F-Droid. https://f-droid.org/packages/org.briarproject.briar.android/
[32] Perry, N., Spang, B., Eskandarian, S., Boneh, D. (2022). "Strong Anonymity for Mesh Messaging." arXiv:2207.04145. https://arxiv.org/pdf/2207.04145
[33] Nasaka-WEWE. GitHub: saemscodes/Nasaka-WEWE. https://github.com/saemscodes/Nasaka-WEWE
[34] Phantom. GitHub: LiudvigVladislav/Phantom. https://github.com/LiudvigVladislav/Phantom
[35] "Briar Messenger Offline Mesh Review: Technical Deep Dive." Secure Tools Guide. https://securetoolsguide.com/briar-messenger-offline-mesh-review/
[36] Project AMOS: Anonymous, Censorship-Resistant Media Submission. https://projectamos.org/
[37] Pawah! InnovaPolitica. GitHub: InnovaPolitica/Pawah-tech-for-human-rights. https://github.com/InnovaPolitica/Pawah-tech-for-human-rights
[38] Sanctum. GitHub: Teycir/Sanctum. https://github.com/Teycir/Sanctum
[39] Activist Toolkit. GitHub: Tranquil-Flow/activist-privacy-handbook. https://github.com/Tranquil-Flow/activist-privacy-handbook
[40] Manifest — Privacy-First Artivism. Amnesty International APAC. https://manifeststudio.org/
[41] circumvention-corpus / Censored Planet. "2025-iran-shutdown-measurement." https://corpus.lantern.io/findings/
[42] Meshtastic: Off-Grid Communication For Everyone. https://meshtastic.org/
[43] Meshtastic Introduction. https://meshtastic.org/docs/introduction/
[44] Meshtastic Getting Started. https://meshtastic.org/docs/getting-started/
[45] Meshtastic Devices. https://meshtastic.org/docs/hardware/devices/ ; LILYGO T-Beam Meshtastic. https://lilygo.cc/en-us/products/t-beam-meshtastic
[46] Meshtastic Overview. https://meshtastic.org/docs/overview/
[47] "DIY Meshtastic Using ESP32: Build Your Own Off-Grid Mesh Network Node." Circuit Digest (2025-10-21). https://circuitdigest.com/videos/diy-meshtastic-using-esp32-build-your-own-private-off-grid-network
[48] ruv-drone. GitHub: ruvnet/ruv-drone. https://github.com/ruvnet/ruv-drone
[49] frontline-drones. GitHub: cognis-digital/frontline-drones. https://github.com/cognis-digital/frontline-drones
[50] PX4 Autopilot. https://px4.io/ ; GitHub: PX4/PX4-Autopilot. https://github.com/PX4/PX4-Autopilot
[51] ArduPilot. https://www.ardupilot.org/
[52] Aliane, N. (2024). "A Survey of Open-Source UAV Autopilots." Electronics 13(23):4785. MDPI. https://www.mdpi.com/2079-9292/13/23/4785
[53] bennu. GitHub: fadi-labib/bennu. https://github.com/fadi-labib/bennu
[54] FIRA. GitHub: CyFI-Lab-Public/FIRA. https://github.com/CyFI-Lab-Public/FIRA
[55] Ablove, A. et al. (2026). "Characterizing the Implementation of Censorship Policies in Chinese LLM Services." NDSS 2026. https://censoredplanet.org/papers/chinese-llms-ndss26.pdf ; circumvention-corpus findings.
[56] Lantern circumvention-corpus. https://corpus.lantern.io/findings/
[57] Ahmed et al. (2025). "An Analysis of Chinese Censorship Bias in LLMs." Proceedings on Privacy Enhancing Technologies. https://corpus.lantern.io/findings/2025-ahmed-llm-censorship-bias/
[58] Oracle-42 Intelligence (2026-03-26). "AI-Driven Censorship Circumvention in 2026." op.cit. [27]
[59] Zuka. GitHub: zuka-org/zuka-pwa. https://github.com/zuka-org/zuka-pwa
[60] Jomhoor. TransCF. https://transcf.org/jomhoor/
[61] Rikuy. GitHub: RIKUY-ORG/Rikuy. https://github.com/RIKUY-ORG/Rikuy
[62] Human Rights Monitor (2026-07-07). "Alleged drone strikes damage civilian homes and gardens in Nduga." https://humanrightsmonitor.org/case/alleged-drone-strikes-damage-civilian-homes-and-gardens-in-nduga/

---

## 附录 A：方法论

**研究类型：** 多领域映射（Multi-Domain Mapping）——八个独立子领域，每个作为微型窄生态处理，再收敛。
**模式：** UltraDeep（8 阶段）。
**检索：** 用 websearch 对每个子领域做并行预搜索+定向检索；一个查询因 429 限流失败后单独重试。
**信息渠道：** 学术（Stanford CDDRL、Journal of Democracy、Columbia/Harvard、arXiv、MDPI、Censored Planet/NDSS、PoPETs）、代码仓库（GitHub/GitLab 14+）、组织/NGO（OTF、EFF、Tor Project、FPF、Amnesty APAC、Briar Project、iCivics、Common Sense、Meshtastic.org）、新闻分析（MIT Tech Review、Ars Technica、InfoWorld、Times of India、PCMag、Cloudflare）、产品/商业（LILYGO、Circuit Digest、securetoolsguide、darklinks）、研究报告（Oracle-42、Lantern corpus、Saropa）。共 35+ 来源，6 渠道，满足 UltraDeep 阈值（30+ 来源、4+ 渠道）。
**三角验证：** 关键交叉验证点——(a) vibe coding 定义多源一致（MIT Tech Review、Wikipedia、Ars Technica、Fowler、Willison）；(b) Briar 能力多源一致（官网、GitLab wiki、securetoolsguide、darklinks、PCMag、F-Droid）；(c) OTF 用户规模经 OTF 官方新闻与 EFF 背书交叉确认 [20][21][25]；(d) 中国 LLM 审查经 Censored Planet NDSS 论文与 Lantern corpus 多条 finding 交叉 [55][56][57]。
**大纲演化：** 原计划单列"无人机对抗监管"，证据阶段据开源项目自身民用定位与安全硬化项重构为"开源民用无人机（新闻/取证/人道用途）"，并新增"AI 驱动的抵抗工具"与"匿名公民参与"两节（证据中涌现的关键角度）。
**质量自评（红队）：** 缺口——未亲验工具；未覆盖印度/非洲法语区本地案例；硬件法规仅泛述。均已列入"局限与警示"。

---

*本报告为学术与公民技术调研，不构成法律意见，不提供任何武器化、伤人或规避正当安全监管的指导。所有项目构想均限定在合法公民用途，落地前须做本地威胁建模与法律评估。*
