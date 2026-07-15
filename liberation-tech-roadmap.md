# Liberation Technology Learning Roadmap 解放技术学习路线图

**配套文档**：[`awesome-liberation-tech.md`](./awesome-liberation-tech.md)（精选资源清单，按场景组织）、`极权语境下的Vibe_Coding解放技术调研报告.md`、`公民技术与解放技术_文献阅读报告.md`
**目标读者**：想深入理解技术细节并能动手实践的开发者
**编写日期**：2026-07-15（重构）
**学习理念**：先威胁建模、再打地基、再起高楼。每个知识点都标注前置知识，可按依赖关系循序渐进。
**组织方式**：与配套 awesome-list 一致，按"威胁模型 × 资源类型"二维编排，共 12 大场景。原文档中的 `§X` 编号保持不变，作为稳定跨文引用锚点，不再代表线性 Track 顺序。

---

## 目录

- [如何使用本文档](#如何使用本文档)
- [🧭 起步与威胁建模](#-起步与威胁建模-getting-started--threat-modeling)
- [🧱 基础知识地基](#-基础知识地基-foundations)
- [🕳️ 突破审查与匿名访问](#️-突破审查与匿名访问-circumvention)
- [🛡️ 安全通信](#-安全通信-secure-communication)
- [📡 自主权基础设施](#-自主权基础设施-sovereign-infrastructure)
- [👁️ 反监控与对抗硬件](#️-反监控与对抗硬件-counter-surveillance)
- [🆔 证据、身份与匿名参与](#-证据身份与匿名参与-evidence--identity)
- [🤖 AI 抵抗技术](#-ai-抵抗技术-ai-resistance)
- [🛩️ 无人机与空间自主](#️-无人机与空间自主-drones--spatial)
- [📚 培训与课程](#-培训与课程-training--curricula)
- [📜 政策、法律与倡导](#-政策法律与倡导-policy--advocacy)
- [🔬 研究与测量](#-研究与测量-research--measurement)
- [综合学习进度建议](#综合学习进度建议)
- [附录：术语速查](#附录术语速查)
- [附录：开放精神劳动参与路径](#附录开放精神劳动参与路径)
- [最后](#最后)

---

## 如何使用本文档

本文档把配套调研报告与 awesome-list 中出现的技术知识点**逐个深入讲解**，每个知识点包含：

- **一句话定义**——快速建立认知锚点
- **前置知识**——学习本知识点前应先掌握的内容（标注 § 引用本文档其他章节）
- **核心概念**——关键术语与原理
- **动手练习**——把概念落到键盘/烙铁上
- **延伸资源**——官方文档、论文、教程链接

**学习路径图（场景导向）**

```
              ┌────────────────────────────────────────────────┐
              │ 🧭 起步与威胁建模（先做，无技术依赖）             │
              └────────────────────┬───────────────────────────┘
                                   │
              ┌────────────────────▼───────────────────────────┐
              │ 🧱 基础知识地基（§A1-§A4，所有后续场景的依赖）    │
              └─┬───────┬───────┬───────┬────────┬────────────┘
                │       │       │       │        │
    ┌───────────▼─┐ ┌───▼──┐ ┌──▼──┐ ┌─▼──────┐ ┌▼──────────┐
    │🕳️ 突破审查    │ │🛡️安全 │ │📡主权 │ │👁️反监控 │ │🆔证据身份  │
    │§B1-B9       │ │§C1-C5 │ │§D1-D3│ │§D4-D7  │ │§E1-E6    │
    │+ §D9       │ │      │ │,D8,D9│ │+ §D10  │ │          │
    │             │ │      │ │      │ │  §D11  │ │          │
    └─────────────┘ └──────┘ └──────┘ └────────┘ └──────────┘
                                   │
              ┌────────────────────▼───────────────────────────┐
              │ 🤖 AI 抵抗技术（§F1-§F4）                        │
              └────────────────────┬───────────────────────────┘
                                   │
              ┌────────────────────▼───────────────────────────┐
              │ 🛩️ 无人机与空间自主（§G1-§G5，合规警示先行）    │
              └────────────────────────────────────────────────┘

横切：📚 培训与课程  ·  📜 政策法律与倡导  ·  🔬 研究与测量
```

**按威胁场景选栈**（与 awesome-list "如何使用本清单"对应）：

- "深度审查下发布长文" → 🕳️ + 🆔 §E1
- "监控硬件遍布的街头行动" → 👁️ + 🛡️
- "断网 + 断电的灾后" → 📡 §D9 + 🛡️ §C5
- "匿名参与投票" → 🆔 §E2 + §E3 + §E4
- "敏感爆料" → 🕳️ §B7 + 🆔 §E1
- "被监控网络匿名浏览" → 🕳️ §B1 + §B2

各场景细节见下文对应章节。配套 `awesome-liberation-tech.md` 给出每个场景下的精选资源链接。

---

# 🧭 起步与威胁建模 (Getting Started & Threat Modeling)

**WHY**：任何工具都不是"绝对安全"的。威胁建模（Threat Modeling）是解放技术的第一步——先明确"对手是谁、能力多大、我能承受什么风险"，再选技术。没有威胁建模，工具选择等于盲选。本节给出方法论框架，详细资源入口见配套 awesome-list 的"🧭 起步与威胁建模"节。

## 起步方法论

- **威胁模型四问**：对手是谁？能力多大？我要保护什么？我能承受什么后果？任何技术选型之前先答这四问。
- **SSD / Security in a Box / Access Now Helpline** 是起步首读资源（详见 awesome-list）。
- **学习路径**：本文档每个场景首节自带前置知识链，按依赖关系循序渐进——看不懂就回查 §A 基础。

## §0 威胁建模与风险边界（不可越线）

本节是本文档所有后续工作的**前置**。学习目标：能在动手写任何代码/部署任何工具前，列出自威胁模型与对应红线。

以下原则**任何时候都不可破**（详见"风险与边界"附录）：

1. 不可用于攻击/锁定目标/武器化。
2. 不可凭 vibe code 实现承载人身安全的密码学层——必须移植经审计的开源代码。
3. 不可做规避正当航空监管的无人机设计。
4. 不可宣传任何工具为"绝对安全""不可追踪"——内置"已知局限"。
5. 不可默认收集用户身份——"最小收集"原则。
6. 不可上传原始材料到 AI API——除非用户明确同意。
7. 不可在缺乏本地法律评估下部署。
8. 不可绕过国家航空监管/出口管制。

---

# 🧱 基础知识地基 (Foundations)

**WHY**：所有后续场景的高级工具（Tor、Signal、Meshtastic、ZK 投票）都建立在这一层之上。不懂 TLS 握手就无法理解 VLESS+Reality；不懂 Ed25519 就无法理解 Nostr 身份。这是"先打地基、再起高楼"的一层。**必须先过这一关。**

## §A1 密码学基础

**一句话定义**：在不信任的信道上保证机密性、完整性、真实性与不可抵赖性的数学方法。

**前置知识**：高中数学（模运算、指数）、基本编程（任意一门语言）。

**学习目标**：能看懂 Briar、Nostr、Signal、Zerion 文档中所有密码学术语；能解释"加密不等于匿名"。

**核心概念**

| 术语 | 含义 | 在本文档中的应用 |
|------|------|------------------|
| 对称加密（AES-256） | 加密解密用同一密钥 | Meshtastic、LibertyGuard |
| 非对称加密（公钥/私钥） | 公钥加密，私钥解密 | Nostr 身份、Briar、所有 E2E |
| 椭圆曲线（X25519、Ed25519） | 现代非对称加密曲线 | Signal X3DH、Nostr 签名、bennu 任务包 |
| 密钥协商（DH、ECDH） | 双方在不安全信道协商共享密钥 | TLS、Signal、Briar |
| 哈希函数（SHA-256、BLAKE2） | 任意输入→固定长度输出，单向、抗碰撞 | 文件完整性、IPFS CID、区块链 |
| MAC / AEAD | 同时保证加密与完整性 | Signal、Briar |
| 数字签名 | 私钥签名，公钥验签 | Nostr 事件、PGP、SecureDrop |
| 熵（entropy） | 随机性度量，决定密钥强度 | 密码生成、首包熵检测 |
| 后量子密码（ML-KEM-768、ML-DSA-65） | 抗量子计算机解密的新一代算法 | Zerion、TiredVPN |

**关键原理**

1. **加密保护内容，不保护元数据**——对手能看到"谁和谁通信、何时、何地、多大消息"，只是看不到内容。这是 EFF 反复强调的核心限制。
2. **完美前向保密（PFS）**——每次会话用临时密钥；长期密钥泄露不影响过去会话。Signal、Briar、TLS 1.3 都实现 PFS。
3. **后量子"收割现在，解密以后"攻击**——对手今天存储加密流量，等量子计算机成熟后解密。Zerion 用 ML-KEM-768 防御。
4. **合理否认（plausible deniability）**——Sanctum 的"hidden layers 与 decoy 不可区分"、Zerion 的"恐慌 PIN 显示假账户"。

**动手练习**

1. 用 Python `cryptography` 库生成 Ed25519 密钥对，签名一段文字，再用公钥验签。
2. 计算一个文件的 SHA-256 哈希，对比修改一字节后的哈希变化。
3. 安装 `age` 加密工具（modern alternative 到 GPG），加密文件给另一个人的公钥。
4. 用 `openssl s_client` 连一个 HTTPS 站点，观察 TLS 1.3 握手中的 ECDHE 与证书链。

**延伸资源**

- 《Serious Cryptography》Jean-Philippe Aumasson（No Starch Press, 2017）——业界公认最佳入门书
- 《Cryptography Engineering》Bruce Schneier et al.——工程实践角度
- Kahn Academy"计算机科学"中"密码学"系列——免费入门视频
- CryptoHack.io——互动式密码学练习平台
- Soatok "End-to-End Encryption for Engineers"——面向开发者的 E2EE 实战指南

---

## §A2 网络与协议基础

**一句话定义**：互联网如何把数据从一台机器送到另一台机器。

**前置知识**：会使用浏览器与命令行；§A1（密码学基础）。

**学习目标**：能解释 TCP/UDP/TLS/HTTP/DNS 各层在做什么；能读懂 OONI 审查测量报告；能理解 DPI（深度包检查）如何在网络层工作。

**核心概念**

| 层级 | 协议 | 关键点 |
|------|------|--------|
| 物理层 | WiFi、BLE、LoRa | 见📡反监控/📡自主权 |
| 链路层 | Ethernet、ARP | MAC 地址 |
| 网络层 | IP（v4/v6） | 路由、包过滤 |
| 传输层 | TCP、UDP | TCP 三次握手、可靠传输；UDP 无连接 |
| 应用层 | DNS、HTTP、TLS | DNS 解析、HTTP 请求响应、TLS 握手 |

**子主题（必学）**

**A2.1 TLS 1.3**
- 学习目标：理解一次 TLS 握手发生了什么；理解 uTLS Chrome 指纹如何伪装浏览器流量。
- 关键术语：ClientHello、ServerHello、ALPN、SNI（Server Name Indication，整合报告中 SNI 重写是关键规避手段）。
- 为什么重要：Samizdat (Lantern) 等反审查工具对抗 TSPU 的核心就是 TLS 指纹与握手伪装。

**A2.2 DNS（域名系统）**
- 学习目标：理解递归解析、权威服务器、根服务器；理解 DNS 隧道（DNSTT）如何把数据藏进 DNS 查询。
- 关键术语：A/AAAA 记录、CNAME、TXT、DNS-over-HTTPS (DoH)、DNS-over-TLS (DoT)、DNSSEC。
- 为什么重要：Nooshdaroo 用 DNS 隧道穿越极端审查；SlipNet 也在 DNS 隧道基础上扩展。

**A2.3 DPI（深度包检查）**
- 学习目标：理解审查设备如何在 IP/TCP/应用层做模式匹配；理解关键词匹配、首包熵检测、TLS-over-TLS 检测、主动探测四种主动手段。
- 关键术语：TSPU（俄罗斯）、GFW（中国）、Suricata、Snort、nDPI。

**A2.4 TCP/IP 中央概念**

- **IP 地址**：每台联网设备的逻辑地址。Tor 通过中继隐藏你的真实 IP。
- **端口**：一台机器上区分不同服务的编号（HTTP 80、HTTPS 443、DNS 53、Tor 9001）。
- **路由**：数据包从源到目的经过的中间节点；traceroute 命令可视化这条路径。
- **NAT（网络地址转换）**：把内网多个 IP 映射到一个公网 IP。Tor 中继可能受 NAT 限制。

**动手练习**

1. 用 `tcpdump` 或 Wireshark 抓一次访问 https://example.com 的全过程，按时间顺序列出每个包属于哪一层。
2. 用 `dig` 查询 example.com 的 A、AAAA、MX、TXT 记录，观察 TTL。
3. 用 `curl -v` 观察一次 HTTPS 请求的 SNI、证书链、ALPN 协商。
4. 安装并运行一次 OONI Probe，理解它测量哪些类型的审查。

**延伸资源**

- 《计算机网络：自顶向下方法》Kurose & Ross——经典教材
- 《TCP/IP 详解》卷 1 W. Richard Stevens
- Wireshark 官方"User's Guide"
- Cloudflare"Birthday Attack"博客系列——TLS 与 DPI 实战

---

## §A3 Web 与离线优先开发

**一句话定义**：用浏览器与 Web 技术构建可在断网环境运行的应用。

**前置知识**：基本 HTML/CSS/JavaScript；会用文本编辑器。

**学习目标**：能构建单文件 HTML 应用 / PWA；能解释为什么"单文件、可经蓝牙/U 盘传播"对规避审查至关重要。

**核心概念**

| 技术 | 是什么 | 在本文档中的应用 |
|------|--------|------------------|
| HTML/CSS/JS | 浏览器三大基础语言 | 所有批判性游戏、教育工具 |
| PWA（渐进式 Web 应用） | 可安装到桌面的网页，支持离线缓存 | Criticaide、Zuka |
| Service Worker | 后台运行的 JS 脚本，拦截网络请求做缓存 | PWA 离线能力的核心 |
| IndexedDB | 浏览器中的 NoSQL 数据库 | 离线游戏存档、证据登记表 |
| WebRTC | 浏览器点对点音视频与数据 | Snowflake 用 WebRTC 伪装 Tor 流量 |
| Web Crypto API | 浏览器内置密码学 | 客户端加密、签名验证 |
| WASM（WebAssembly） | 浏览器中接近原生速度的二进制格式 | CensorshipDetector、本地小模型推理 |
| LocalStorage / SessionStorage | 浏览器键值存储 | 不上云的本地状态 |

**PWA 关键原理**

1. **manifest.json** 描述应用，让浏览器允许"添加到主屏幕"。
2. **Service Worker** 拦截网络请求：先查缓存→命中则离线返回→未命中再请求网络→缓存结果。
3. **IndexedDB** 存储结构化数据，可离线读写。
4. **HTTPS 是 PWA 的硬性要求**（例外：localhost 用于开发）。

**离线优先设计模式**

最关键的洞察来自 Mirshak 2019 与配套调研报告第七章：**离线工具比在线工具更可靠，因为它们不依赖审查者可关闭的网络**。

设计原则：

1. **单文件 HTML**——所有 JS/CSS 内联，可经蓝牙/U 盘/onion 传播。
2. **不调用远程 API**——所有逻辑在本地运行；不依赖 Google Fonts 等"看似无害"的外部资源。
3. **不收集任何身份信息**——不要账号、不要邮箱、不要手机号。
4. **不默认联网**——只在用户明确点击"同步"时才访问网络。
5. **可审计**——所有行为都在用户设备上，用户可以看到代码做了什么。

**动手练习**

1. 用 `vite` 创建一个空白 Web 项目，写一个工作正常的 todo list。
2. 用 `vite-plugin-pwa` 让它变成可安装的 PWA，断开网络仍可用。
3. 把所有 JS/CSS/图片内联进单个 HTML 文件，用浏览器双击打开验证完全离线可用。
4. 用 Web Crypto API 生成密钥对、签名数据、验签。

**延伸资源**

- MDN Web Docs（developer.mozilla.org）——权威参考
- web.dev "Learn PWA"系列
- Google Workbox——Service Worker 工具集
- 阮一峰《ECMAScript 6 入门》——中文 ES6 标准

---

## §A4 AI/ML 与本地大模型

**一句话定义**：让计算机从数据中学习并进行推理的技术；近年的"大语言模型"（LLM）是其中最成功的一支。

**前置知识**：基本 Python；高中线性代数（矩阵乘法）；§A1（密码学，理解"训练数据污染"问题）。

**学习目标**：能理解 vibe coding 的工作原理；能区分训练/微调/推理；能解释为什么开源模型是绕审生态骨干。

**核心概念**

| 术语 | 含义 | 在本文档中的应用 |
|------|------|------------------|
| Transformer | 主流神经网络架构，自注意力机制 | 所有主流 LLM |
| Tokenizer | 把文本切成词元 | 中文分词差异影响审查 |
| 预训练（pre-training） | 用海量文本学习通用语言能力 | GPT、Claude、Llama 都先预训练 |
| 微调（fine-tuning） | 在预训练模型上用小数据集调整 | Mistral-7B-CensorBypass |
| RLHF / DPO | 用人类反馈对齐模型 | Llama-3-Mistral |
| 量化（quantization） | 降低模型精度以在消费级硬件运行 | 本地小模型部署 |
| 推理（inference） | 用训练好的模型产生输出 | vibe coding、审查检测 |
| 幻觉（hallucination） | 模型生成看似合理但错误的内容 | 批判性游戏案例需人工审核 |
| 代理（agent） | 用 LLM 调用工具完成多步任务 | vibe coding 的延伸形态 |

**为什么开源模型是绕审生态骨干**

- 闭源模型（GPT、Claude、Gemini）服务方可观察所有输入输出，可被政权施压审查。
- 开源模型（Mistral、LLaMA-3、DeepSeek 开源版）可在本地运行，服务方无法观察。
- 但开源模型训练数据本身可能被污染——Common Crawl 含 326 个中国政府/官媒域名中的 325 个内容（Ahmed 2025 PoPETs）。

**关键技术差异**

- **简单字符级扰动**——同音字替换、英文插入空格——可绕过关键词匹配型审查。
- **微调改写**——Mistral-7B-CensorBypass 把"抗议"改写为"公共集会"，语义不变词面多样。
- **风格指纹对抗**——政权用困惑度、n-gram、句法复杂度做指纹；绕审工具加"人在回路"注入自然错误。

**动手练习**

1. 用 `transformers` 库加载一个量化后的 Mistral-7B（GGUF 格式，用 `llama.cpp` 或 `Ollama`），让它生成一段中文。
2. 写一个最简提示词："请把下面这句话用不同词语改写但保持语义：<敏感文本>"，观察输出。
3. 用 Hugging Face `transformers` 跑一次 `xlm-roberta-base` 的文本分类，理解 CensorshipDetector 怎么训练。

**延伸资源**

- Andrej Karpathy "Let's build GPT from scratch" YouTube 视频
- Hugging Face "Course"（huggingface.co/learn）
- 《Natural Language Processing with Transformers》Tunstall et al.（O'Reilly, 2022）
- `llama.cpp` GitHub README——本地推理实践

---

# 🕳️ 突破审查与匿名访问 (Circumvention)

**WHY**：当对手控制网络入口（封锁 IP、DNS 污染、关键词过滤、白名单制），你需要让流量"看起来像别的"。这是解放技术最经典的一层。

## §B1 Tor 与 Pluggable Transports（Snowflake / obfs4 / meek）

**一句话定义**：Tor 通过三层中继隐藏流量的来源；Pluggable Transports 把 Tor 流量伪装成别的协议绕过 DPI。

**前置知识**：§A1 密码学、§A2.3 TLS、§A2.4 TCP/IP。

**学习目标**：能解释 Tor 三跳中继的工作原理；能搭建一个 Snowflake 代理；能解释 Tor 的元数据局限。

**核心概念**

- **洋葱路由**：你的流量被三层加密，依次经过 Guard → Middle → Exit 三跳中继。任何单点中继都看不到完整路径。
- **目录权威**：Tor 网络中有 10 个硬编码的目录权威服务器，发布所有中继的列表。这也意味着封锁这 10 个 IP 就封锁了 Tor 网络入口。
- **Pluggable Transport**：在 Tor 流量外面包一层伪装，让 DPI 看不出是 Tor。Snowflake 用 WebRTC（视频通话同款协议），obfs4 用随机化字节流，meek 用 HTTPS over CDN。
- **桥接（Bridge）**：未列入公开目录的中继，专门给封锁环境用。
- **流量关联攻击**：如果对手同时观察 Guard 与 Exit 两端，可通过时间与大小关联识别用户。Tor 自己承认无法抵抗这种攻击——这是 Tor 的根本限制。

**Snowflake 工作机制**

```
[用户] --WebRTC--> [Snowflake 临时代理（志愿者浏览器）] --TLS--> [Tor 桥接] --> [Tor 网络]
```

志愿者用浏览器插件即可成为 Snowflake 代理。审查者要封锁 Snowflake 就得封锁大量 WebRTC 流量——成本极高。

**动手练习**

1. 安装 Tor Browser，访问 `https://check.torproject.org` 验证你正在用 Tor。
2. 在浏览器中安装 Snowflake 插件，让它成为 Snowflake 代理。观察它使用多少带宽。
3. 用 `obfs4proxy` 自己搭一个 obfs4 桥接（如果你有公网 IP）。
4. 读 Tor Project 关于"how Tor works"的官方文档。

**延伸资源**

- Tor Project 官方文档（support.torproject.org）
- 《Tor and the Dark Art of Anonymity》Lance Henderson
- Dagdammer "Design of a Blocking-Resistant Anonymity System" 论文
- Snowflake 源码：gitlab.torproject.org/tpo/anti-censorship/pluggable-transports/snowflake

---

## §B2 VLESS+Reality / uTLS / DPI 规避协议

**一句话定义**：把代理流量伪装成访问真实大网站的 HTTPS 流量，让 DPI 无法区分。

**前置知识**：§A2.1 TLS 1.3、§A2.3 DPI、§B1 Tor 中"流量伪装"概念。

**学习目标**：能解释 Reality 与 uTLS 的核心原理；能部署一个 Meridian；能拆解一次 TLS 握手看看 ClientHello 长什么样。

**核心概念**

- **TLS ClientHello 指纹**：不同浏览器/客户端的 ClientHello 在扩展顺序、密码套件顺序、椭圆曲线顺序上有细微差异。DPI 据此识别非浏览器流量。Shadowsocks 等老协议的 ClientHello 与任何真实浏览器都不像，所以被识别。
- **uTLS**：在 Go 中重写 TLS 库，让 ClientHello 模仿 Chrome、Firefox、Safari 的真实指纹。
- **Reality**：让代理服务器把 ClientHello 中假装的目标域名（如 `www.microsoft.com`）真实转发到该域名，把流量"借壳"为访问真实大网站。审查者无法仅凭握手判断这是代理还是真实访问。
- **VLESS**：与 Shadowsocks 同类的轻量代理协议，专为 Reality 设计。

**调研报告中的关键项目**

| 项目 | 关键技术 | 适用环境 |
|------|---------|----------|
| Meridian | VLESS+Reality + uTLS | 通用一键部署 |
| AetherProxy | VLESS+Reality + Hysteria2 | 伊朗/俄罗斯/中国 |
| Burrow | VLESS+Reality + CDN fallback | 个人/家庭 |
| Samizdat (Lantern) | TLS 1.3 + HTTP/2 + uTLS Chrome | 俄罗斯深度审查 |
| TiredVPN | 20+ 策略 + 后量子加密 | 俄罗斯级 |

**为什么 uTLS 重要**

旧式 DPI 只看 SNI 字段判断目的地，所以可以用域前置（domain fronting）。新一代 DPI 看握手所有字段的"指纹"——SNI、ALPN、extensions 顺序、椭圆曲线。uTLS 让代理客户端的 ClientHello 与真实 Chrome 一模一样。

**动手练习**

1. 用 `curl` 默认与 `curl --tls-max 1.2` 访问同一个 HTTPS 站点，用 Wireshark 抓包对比 ClientHello。
2. 用 Meridian 一键部署脚本搭一个 VLESS+Reality 节点（需要你的服务器与一个借壳域名）。
3. 读 XTLS/REALITY GitHub README 与设计文档。

**延伸资源**

- XTLS/Xray-core GitHub（github.com/XTLS/Xray-core）
- Reality 协议白皮书（XTLS 文档）
- uTLS GitHub：github.com/refraction-networking/utls
- Project Salvation "TLS fingerprinting" 系列

---

## §B3 DNS 隧道（DNSTT）

**一句话定义**：把任意数据编码进 DNS 查询，借 DNS 这一几乎不会被完全封锁的协议穿越审查。

**前置知识**：§A2.2 DNS、§B1 基本流量伪装概念。

**学习目标**：能解释为什么 DNS 几乎不可能被整体封锁；能部署一个 DNSTT 客户端。

**核心概念**

- **DNS 不会被完全封锁的原因**：DNS 是几乎所有互联网应用的前置依赖（浏览器、邮件、CDN 都要 DNS）。封锁 DNS 就等于断网——但审查者会做 DNS 投毒/重定向到受控解析器，DNSTT 正是绕过投毒的方法。
- **DNSTT 协议**：在自己的权威域名上编码数据。客户端把数据切片编码成子域名查询：`<base64-data>.yourdomain.com`。服务器在自己的权威 DNS 上收查询，回 TXT 记录承载响应。
- **流量特征**：DNSTT 用的是 Chrome 浏览器同款 DoH（DNS over HTTPS）包装，所以流量看起来像浏览器活动。
- **性能**：带宽极低（数十 Kbps），仅够 SSH、IRC、小型消息。不适合视频。

**调研报告项目**

- **Nooshdaroo**：Chrome DNS 伪装流量，982KB 单二进制，极端受限环境适用。
- **SlipNet**：DNS 隧道 + SSH + NaiveProxy + Tor，Android/CLI。

**动手练习**

1. 用 `dig txt <domain>` 看 TXT 记录长什么样。
2. 装 Alpenware DNSTT 客户端与服务器，把 SSH 流量通过 DNS 隧道跑通。
3. 用 `tcpdump` 抓 DNSTT 流量，理解每个 DNS 查询承载多少字节。

**延伸资源**

- DNSTT 官方文档与源码：dnstt.readthedocs.io
- Alpenware DNSTT 实现
- 《TCP/IP 详解》卷 1 关于 DNS 章节

---

## §B8 隐写术与隐蔽通道（OSHI 模型）

**一句话定义**：把加密消息伪装成正常的网络流量，让审查者甚至不知道有秘密通信在发生。

**前置知识**：§A1 密码学、§A2.3 DPI、§B1 Tor 与流量伪装。

**学习目标**：能列举 OSHI 的 6 种隐写通道原理；能写一个把数据藏进 DNS 查询的最小例子。

**核心概念**

- **隐蔽通道（covert channel）**：本来不是为通信设计的机制被用来传消息。
- **隐写术（steganography）**：把秘密数据藏进看似无害的载体（图片 LSB、PDF 元数据、HTTP 请求头等）。
- vs **加密**：加密保护内容，隐写保护"有通信正在发生"这一事实本身。

**OSHI 的 6 种隐蔽通道（调研报告 2.8 节）**

1. **HTTP 请求伪装**：在请求头或 URL query 中编码数据，让请求看起来像访问正常网页。
2. **DNS 查询伪装**：把数据编码成子域名，DNS 查询看起来像解析网站。
3. **图片隐写**：Least Significant Bit（LSB）藏数据，肉眼不可见。
4. **Web 流量模拟**：完整模拟一个浏览器访问网站的过程，把数据切片夹在请求中。
5. **Google 搜索伪装**：把数据编码进 Google 搜索关键词，请求看起来像用户在搜索。
6. **Analytics beacon 伪装**：模拟网站统计 SDK 上报的数据格式。

**为什么 OSHI 重要**

当 DPI 系统只允许"白名单域名"（伊朗、土库曼斯坦等极端审查环境），普通代理流量一律被丢弃——但它不能丢弃"用户在 Google 搜索"或"网页加载 Google Analytics"。OSHI 自动从 6 种通道中选一种最像本周正常流量的。

**动手练习**

1. 用 `stegoveritas` 或 `steghide` 把一段文字藏进一张 PNG 图片，再提取出来。
2. 写一个最小例子：把一段 message 切片编码进多个 Google 搜索 URL（`https://www.google.com/search?q=<片段>`）。
3. 用 `mitmproxy` 抓自己浏览器的正常流量，观察 HTTP 头里有哪些字段可藏数据而 DPI 难以察觉。

**延伸资源**

- 《Information Hiding: Steganography and Watermarking》Stefan Katzenbeisser
- OSHI Messenger 官网：oshi-messenger.com
- StegCracker（隐写暴力破解工具，反过来理解隐写的脆弱性）

---

## §B4 Nostr 协议（去中心化发布）

**一句话定义**：基于密码学签名事件模型的去中心化社交协议，身份即密钥对。

**前置知识**：§A1 密码学（Ed25519/SHA-256 签名）、§A3 Web 基础。

**学习目标**：能解释 Nostr 架构与 ActivityPub/Mastodon 的区别；能创建 Nostr 身份并发布一条事件；能搭建一个中继服务器。

**核心概念**

- **事件（Event）**：Nostr 的基本单元，包含 `kind`、`content`、`created_at`、`tags`、`pubkey`、`id`、`sig`。所有字段拼成 JSON 后 SHA-256 得到 `id`，用私钥签名得到 `sig`。
- **密钥对即身份**：私钥（`nsec1...`）签名，公钥（`npub1...`）作为用户名。没有用户名/密码/手机号。
- **中继（Relay）**：任何人都能运行的 WebSocket 服务器，接收事件、按订阅条件返回事件。中继之间无相互通信——客户端向多中继发布、从多中继订阅。
- **NIP（Nostr Implementation Possibilities）**：标准化的事件 kind 与字段约定。如 NIP-01 基本事件、NIP-23 长文章、NIP-57 闪电网络打赏（Zaps）。
- **没有总开关**：删除一个中继不影响其他中继上的内容；删除所有已知中继，用户可以自建新中继继续。

**为什么 Nostr 抗审查**

1. 关不了一个"中央服务器"，因为没有中央服务器。
2. 用户身份不依赖任何公司、邮箱、手机号。
3. 删除一条事件需要从所有中继删除；中继可以继续离线运行。
4. 内置闪电网络（见 §B5），用户可以直接收钱，不依赖 Stripe/Patreon。

**生态与应用**

- 客户端：Primal、Amethyst、Damus（iOS）、Iris（Web）
- 长文发布：Samizdat.press、satsdisco/samizdat
- AI 人格：Zuka（HRF 资助项目）
- 内容分发：Shakespeare（Soapbox 的 AI 网站构建器）

**动手练习**

1. 用 `nostreet` 或 `nak` 命令行工具生成一对 nsec/npub。
2. 用 `websockets` 与 `secp256k1` 库手写一个最小 Nostr 客户端：连接到 `wss://relay.damus.io`，订阅 kind=1 文本事件，自己也发一条。
3. 用 `nostr-relay`（npm 包）或 `nostr-rs-relay`（Rust）在自己服务器上搭一个中继。
4. 读 NIP-01、NIP-23、NIP-57 文档。

**延伸资源**

- Nostr 协议 NIP 仓库：github.com/nostr-protocol/nips
- nostr-how：github.com/aljazceru/nostr-how
- Damus 客户端：damus.io
- Bitcoin Magazine "Nostr: The Importance of Censorship-Resistant Communication"

---

## §B5 比特币闪电网络（Lightning Network / Zaps）

**一句话定义**：比特币的二层支付网络，支持即时、低费、微额支付；Nostr 用它的 Zaps 机制实现"打赏直接到作者"。

**前置知识**：§A1 密码学（哈希、签名、HTLC）、§B4 Nostr 基础。

**学习目标**：能解释闪电网络如何实现即时支付；能创建一个闪电网络钱包；能解释为什么 Nostr + Lightning 是抗审查的资金流。

**核心概念**

- **支付通道**：两方在链上开一个多签地址，把资金锁进去，之后在链下无限次相互转账。
- **HTLC（哈希时间锁合约）**：跨多跳路由的安全支付原语。"要拿到这笔钱，请在 N 时间内提供哈希 X 的原像。"
- **路由**：发送方通过多跳支付通道把款送到接收方。中间节点看不到金额，只看到"我要转发一笔给 Y，收手续费"。
- **Zaps（NIP-57）**：Nostr 中的闪电网络打赏事件。一个 `Kind 9735` Zap 请求触发钱包支付，事件与 Nostr 文章密码学绑定，打赏直接到作者钱包。
- **无审查平台**：没有 Patreon/Stripe 这种能被冻结的中间方；只要闪电网络存在，打赏就能到达。

**调研报告中的应用**

- Samizdat.press、Samizdat (satsdisco)、Libre-Press、Shakespeare（Soapbox）等其他 Nostr-based 发布工具都接受 Zaps。
- Zuka AI 人格也有独立 Lightning 钱包，捐款直达人格本体，"永不触碰运营者账户"。
- Anonomi 通信工具内置门罗币私密支付（Monero 是另一种隐私币，用 Ring CT 隐藏交易金额与发送方）。

**动手练习**

1. 用 `Alby` 浏览器扩展或 `Phoenix` 手机钱包创建一个闪电网络钱包（不需要本地运行 Bitcoin 全节点）。
2. 用 `LNbits` 在自己服务器上搭一个钱包管理系统。
3. 用 `nostr` + `lightning` 工具链发一条 Nostr 文章并接受一次 Zap。

**延伸资源**

- Mastering the Lightning Network（Andreas Antonopoulos et al.）—免费 PDF
- Lightning Network Daemon (LND) 文档
- Alby 文档：getalby.com
- "Mastering Bitcoin"第二版——比特币前序知识

---

## §B6 IPFS 与内容寻址

**一句话定义**：用文件内容的哈希作为地址（而非服务器 IP），允许任何人托管同一份内容。

**前置知识**：§A1（哈希函数）、§A2（HTTP 与 URL 概念）。

**学习目标**：能解释 IPFS 与 HTTP 的根本区别；能用 IPFS 上传并访问文件；能解释为什么 IPFS 抗审查。

**核心概念**

- **内容标识符（CID）**：基于内容哈希的地址，如 `bafy...`。同一内容永远有同一 CID。
- **DAG（有向无环图）**：文件被切成块，组织成 Merkle DAG。
- **Pinning**：把 CID 固定在某个节点上，保证不被 GC 删除。
- **网关**：HTTP 代理访问 IPFS 内容，如 `https://ipfs.io/ipfs/<CID>`。本身不是去中心化的，但方便访问。
- **libp2p**：IPFS 底层的 P2P 网络库，可被其他项目复用（Waku、GossipSub）。

**为什么抗审查**

- 任何节点都可以 pin 一份内容。
- 关闭一个节点，其他节点继续服务。
- CID 是内容指纹，无法被换内容冒充（哈希会变）。

**调研报告中的应用**

- PressProtocol：IPFS + Tor + Ed25519 多重传输发布
- FreePress：Tor + IPFS + Waku/libp2p
- Spill：Hyperswarm DHT + Hypercore（更激进的 P2P，适合大文件）
- Rikuy：证据存 IPFS

**动手练习**

1. 用 `ipfs-desktop` 或 `kubo`（原 go-ipfs）启动 IPFS 节点。
2. 上传一个文件，获得 CID，让朋友用 `ipfs.io/ipfs/<CID>` 访问。
3. 用 `pinata` 或 `nft.storage` 做远程 pinning。
4. 读 Protocol Labs "IPFS for Websites" 文档，理解网关回退机制。

**延伸资源**

- IPFS 文档：docs.ipfs.tech
- libp2p 文档：docs.libp2p.io
- Protocol Labs 博客系列

---

## §B7 Tor 洋葱服务与 SecureDrop

**一句话定义**：只在 Tor 网络内的"暗网"服务，无需公网 IP，物理位置不可追踪。

**前置知识**：§B1 Tor 基础。

**学习目标**：能解释洋葱服务与 Tor 中继的区别；能搭建一个 onion service；能解释 SecureDrop 的工作机制。

**核心概念**

- **洋葱地址**：`.onion` 域名，由服务器的公钥派生（v3 地址 56 字符）。需要 Tor 才能访问。
- **无需公网 IP**：服务器可以坐在 NAT 后、家里、咖啡馆 WiFi 后，只要能连接到 Tor 网络。
- **六跳中继**：客户端到 onion 服务的路径有 6 跳（普通 Tor 是 3 跳），双方都不知道对方位置。
- **客户端认证**：v3 onion 可加 "client auth"，只有持有特定公钥的客户端能访问。

**SecureDrop**

新闻机构匿名爆料的开源系统：

```
[爆料者 --Tor--> SecureDrop 服务器（隔离气隙）] ←--Tor-- [记者工作站]
```

- 服务器是一个 onion service，只有通过 Tor 才能访问。
- 爆料者上传文件，系统生成一个代号。
- 记者通过另一台隔离气隙的机器访问服务器，下载爆料并回复。
- 整个流程爆料者与记者都不暴露真实 IP。

60+ 主流新闻机构部署了 SecureDrop（NYT、Washington Post、ProPublica、Guardian 等）。

**动手练习**

1. 用 `tor` 配置文件起一个 v3 onion service 暴露一个本地 web 服务，用 Tor Browser 访问你的 `.onion` 地址。
2. 自己跑一个 SecureDrop 测试实例（开发模式）。
3. 读 SecureDrop 工作流程图与"Source Interface"代码。

**延伸资源**

- Tor 洋葱服务文档：community.torproject.org/onion-services
- SecureDrop 源码与文档：securedrop.org
- OnionShare：把任意文件分享成 onion 链接的工具

---

## §B9 审查测量与监测

**一句话定义**：对审查行为本身进行系统化测量、记录与公开，让"感觉被封"变为可被国际组织引用的可复现数据。

**前置知识**：§A2.2 DNS、§A2.3 DPI、§B1 Tor。

**学习目标**：能跑一次 OONI Probe 并读懂报告；能区分 OONI（基础设施）、ICLab（学术）、Citizen Lab（目标调查）三类测量视角。

**核心概念**

- **测量维度**：DNS 注入、TCP/IP 阻断、HTTP 层关键词、TLS 握手干扰、应用层主动探测。
- **可复现证据**：审查报告需附时间戳、网络位置、测试方法、原始数据，否则不接受。
- **三类组织的分工**：
  - OONI：志愿者安装 Probe 即可贡献测量样本（基础设施层）
  - ICLab：跨国研究项目，学术编号与可引用论文（学术层）
  - Citizen Lab：多伦多大学实验室，针对具体目标、间谍软件、IMSI Catcher 等做调查（调查层）

**动手练习**

1. 安装并运行一次 OONI Probe，对照自己的国家看检测了哪些类型的审查。
2. 在 ICLab 网站找一篇涉及你关注的国家的报告，看测量方法学。
3. 在 Citizen Lab 找一篇关于 Pegasus 或 IMSI Catcher 的调查报告。

**延伸资源**

- OONI Probe 源码与文档：ooni.org
- ICLab：iclab.org
- Citizen Lab：citizenlab.ca

---

# 🛡️ 安全通信 (Secure Communication)

**WHY**：对手不只是审查者，还有"能观察你和谁通信、何时、多大消息"的元数据收集者。安全通信要解决：内容加密 + 前向/后向保密 + 断网可用。

## §C1 Signal Protocol（Double Ratchet / X3DH）

**一句话定义**：Signal、WhatsApp、Phantom 等使用的现代端到端加密协议，提供前向保密与后向保密。

**前置知识**：§A1 密码学（X3DH、HKDF、AES）、§A2 网络。

**学习目标**：能解释 Double Ratchet 算法；能解释为什么 Signal Protocol 在覆盖前向保密的同时支持异步消息。

**核心概念**

- **X3DH（Extended Triple Diffie-Hellman）**：密钥协商阶段。利用对方预发布的一次性预公钥（OPK）+ 签名预公钥（SPK）+ 身份公钥（IK）+ 临时公钥（EK），双方在没有同时在线时也能协商出共享密钥。
- **Double Ratchet**：每发一条消息都生成新密钥（DH Ratchet）+ 每条消息内部再链式派生（Symmetric Ratchet）。即使一条消息密钥泄露，前后消息仍安全。
- **前向保密**：长期密钥泄露不影响过去会话。
- **后向保密**：每条新消息用新密钥，未来密钥不能回推过去消息。
- **Sesame**：多设备同步管理。

**调研报告中的实际项目**

- **Phantom**：基于 Signal Protocol，在俄罗斯 TSPU 下无需 VPN/Orbot/第三方应用即可工作。
- **MeshCipher**：用 Signal Protocol 但传输层独立（BLE/WiFi/Relay/Tor/P2P Tor）。
- **Anonomi**：Signal/briar 风格，加 Monero 支付。

**动手练习**

1. 读 Signal Protocol 规范（signal.org/docs）。
2. 用 `libsignal` 客户端库写一个最简两人点对点 Signal 会话原型。
3. 用 Wireshark 抓自己手机的 WhatsApp 流量，证实即使内容加密，元数据（与谁通信、何时、多大）仍可见。

**延伸资源**

- Signal Protocol 文档：signal.org/docs
- 《Practical Cryptography in Python》Seth James Nielson
- "A Formal Security Analysis of the Signal Messaging Protocol"（Frosch et al., CCS 2017）
- RFC 9420 MLS——新一代群组 E2EE 的 IETF 规范
- Sequoia PGP——Rust 写的现代 OpenPGP 实现，SecureDrop 与邮件加密的基建

---

## §C2 后量子密码学（ML-KEM-768 / ML-DSA-65）

**一句话定义**：抗量子计算机攻击的新一代公钥加密与签名算法，已被 NIST 标准化为 FIPS 203/204。

**前置知识**：§A1 密码学（特别是 DH、ECDH、签名概念）。

**学习目标**：能解释"收割现在，解密以后"攻击的机制；能用 `liboqs` 跑一次 KEM。

**核心概念**

- **Shor 算法**：量子计算机可在多项式时间内分解大整数与离散对数——破坏 RSA、ECDSA、ECDH。
- **Grover 算法**：把对称密钥的有效强度减半（AES-256 → 128），仍可承受。
- **"Harvest Now, Decrypt Later"攻击**：对手今天存储你的加密流量，等量子计算机成熟后回溯解密。
- **ML-KEM-768（FIPS 203）**：Module-Lattice-Based KEM。前称 Kyber。
- **ML-DSA-65（FIPS 204）**：Module-Lattice-Based 签名。前称 Dilithium。
- **混合方案**：ML-KEM + X25519 同时使用——即使其中一个被破，另一个仍保护消息。Zerion 的方案。

**调研报告中的应用**

- **Zerion**：后量子混合加密每条消息（ML-KEM-768 + X25519）+ Triple Ratchet。
- **TiredVPN**：唯一的后量子加密 VPN（ML-KEM-768 + ML-DSA-65）。

**动手练习**

1. 用 `liboqs` Python 绑定生成 ML-KEM-768 密钥对、KEM 一段会话密钥。
2. 跑 OpenSSL 3.x 后量子提供者（`oqs-provider`），用 ML-DSA-65 签名一段数据。
3. 读 NIST FIPS 203 标准 PDF。

**延伸资源**

- NIST PQC 标准化页面：csrc.nist.gov/projects/post-quantum-cryptography
- liboqs：openquantumsafe.org
- Cloudflare 对后量子 TLS 的实战博客系列

---

## §C3 Briar 与威胁建模

**一句话定义**：为活动人士设计的去中心化加密通信，不依赖中央服务器，互联网被切断时通过蓝牙/WiFi/存储卡同步。

**前置知识**：§A1 密码学、§B1 Tor、§C1 Signal Protocol。

**学习目标**：能复述 Briar 的威胁模型；能解释 Briar 与 Signal 的根本差异；能从 Briar 的设计反推"威胁建模驱动工程决策"的方法论。

**核心概念**

- **威胁模型**：明确列出"对手是谁、能力多大、可承受何种风险、回应措施是什么"。Briar 的威胁模型在 code.briarproject.org 公开。
- **存储-转发（store-and-forward）**：消息在发送者设备持久化，直到对方上线才投递。
- **三通道冗余**：Tor（全球）、WiFi（同 LAN）、Bluetooth（10m 内）。互联网切断时自动回退到蓝牙。
- **Briar Mailbox**：单独的 App 装在另一台设备上接收离线消息，主设备上线时取回——缓解"双方必须同时在线"约束。
- **无中央服务器**：即使所有服务器都关了，本地 mesh 仍可通信。这是 Briar 与 Signal 的根本差异。

**真实 fork 案例（关键学习案例）**

- **Nasaka-WEWE**（Civic Education Kenya）：fork Briar 内核，加 CEKA 肯尼亚公民教育会员集成与离线认证流程。
- 这是你的 vibe coding 真实参考点：**不是从零发明 mesh 协议，而是在已有审计协议之上的本地化扩展**。

**动手练习**

1. 在两台手机上安装 Briar，用二维码互相加好友，断 WiFi 用蓝牙发消息。
2. 读 Briar 威胁模型 wiki，列一个表格：对手能力 vs Briar 设计对应。
3. 用 `git clone` 把 Briar 源码下来，看 `briar-core` 模块的关键路径。

**延伸资源**

- Briar 官方文档与威胁模型：briarproject.org
- "Strong Anonymity for Mesh Messaging"（Perry et al., arXiv 2022）——Stanford 学术推进
- securetoolsguide.com Briar 评测

---

## §C4 蓝牙低功耗（BLE）与 BLE Mesh

**一句话定义**：低功耗短距离无线通信标准，BLE Mesh 让多设备形成中继网络。

**前置知识**：§A2 网络概念、§A1 密码学（AES-128）。

**学习目标**：能解释 BLE 与经典蓝牙的区别；能解释 BLE Mesh 的中继模型；能解释为什么蓝牙"天然是广播介质"对元数据保护构成根本挑战。

**核心概念**

- **BLE vs 经典蓝牙**：BLE 用广告包（advertising）发现设备，连接后用 GATT 服务交换数据。极低功耗，但带宽小（数十 Kbps 量级）。
- **BLE 广告包**：设备每 20ms-10s 发一次广告包，30 米内可被任何监听者接收。**任何监听者都能看到包**——这就是 Perry et al. 2022 论文指出的"蓝牙天然是广播介质"。
- **BLE Mesh**：Flooding mesh 模型。每个 Mesh 节点收到消息后重广播给所有邻居，消息在网络中扩散。安全性靠 AES-128 + Network/Address/Session Keys 分层。
- **隐私 / 随机地址**：BLE 设备可用随机 MAC 地址防止长期跟踪，但和谁通信的元数据仍可被同区域内监听者推断。

**调研报告中的应用**

- **Bitchat**：BLE mesh 离线 + Nostr fallback。三击清空数据。
- **OSHI**：BLE + WiFi Direct + 6 种隐写通道。
- **AntiHunter**：BLE 扫描 Remote ID 信号 + WiFi + LoRa。

**动手练习**

1. 用 `nRF Connect` 或 Wireshark + `nRF sniffer` 抓一个广播中的 BLE 广告包，看里面有什么字段。
2. 用 ESP32 写一个最简 BLE beacon：广播一段数据。再用另一个 ESP32 接收。
3. 用 ESP32 + `BLE_mesh` 库搭一个 3 节点 mesh，发一条消息看跳跃几跳。

**延伸资源**

- Bluetooth SIG 官方规范（免费但需注册）
- Nordic Semiconductor "Bluetooth Low Energy"教程系列
- ESP-IDF BLE Mesh 文档

---

## §C5 存储转发与延迟容忍网络（DTN）

**一句话定义**：在断网或长延迟环境下，消息先存本地，等链路恢复再转发——邮递员模型而非电话模型。

**前置知识**：§C3 Briar、§B4 Nostr。

**学习目标**：能列出 Briar、Bitchat、AMOS 中各自的存储转发设计差异；能解释为什么 DTN 是反审查的关键自适应机制。

**核心概念**

- **延迟容忍**：不假设有端到端实时链路。
- **多跳中继**：消息可经过多个中间设备转发到目的地，中间设备看不到内容（端到端加密）。
- **可携带介质（sneakernet）**：USB、SD 卡、SD to SD 通过物理移动传递数据。Briar 支持 SD 卡同步。

**动手练习**

1. 在 Briar 中开两个设备：一个发消息 A→B，关 B 然后等 1 小时再开 B，看消息什么时候到。
2. 用 `syncthing` 在两台设备间通过 SD 卡中转文件，理解物理层"延迟容忍"。

**延伸资源**

- IETF RFC 4838（Fall 与 Farrell 编著；V. Cerf 系 DTN 工作组早期成员）——DTN 架构规范
- Briar Mailbox 设计文档
- AMOS 协议白皮书

---

# 📡 自主权基础设施 (Sovereign Infrastructure)

**WHY**：依赖 Stripe/Patreon/Google 有"被冻结/被关停"的中央风险。自主权基础设施让你能自托管邮件/社交/文件/Payment，无人能关停。

## §D1 无线电基础

**一句话定义**：理解频率、调制、功率、占空比这些无线电工程基本概念，是 Meshtastic、SkySweep32 等项目的前置。

**前置知识**：高中物理（电磁波）；§A1 密码学（AES）。

**学习目标**：能解释 LoRa CSS 调制为何比 FSK 远；能理解 915MHz/868MHz/433MHz 三个 LoRa 频段的合规差异。

**核心概念**

| 概念 | 含义 | 应用 |
|------|------|------|
| 频率 | 电磁波每秒振荡次数，决定传播特性 | LoRa 915/868/433 MHz；WiFi 2.4/5 GHz；BLE 2.4 GHz |
| 波长 | 光速 / 频率；长波长传播远 | 433 MHz 波长 ~70m，传播比 2.4 GHz 远得多 |
| 调制 | 把数据编码到载波 | LoRa 用 Chirp Spread Spectrum |
| 功率 | 发射强度（dBm） | LoRa 通常 17-22 dBm |
| 占空比 | 单位时间发送时长比例 | EU 868 MHz 限制 1% 占空比 |
| 天线 | 把电信号转电磁波 | 1/4 波长天线最简 |
| 多径 | 信号经多次反射，相位干涉 | LoRa CSS 抗多径 |

**LoRa CSS 调制原理**

- 发送端用线性调频信号（chirp），频率随时间从 f_min 扫到 f_max。
- 接收端用反向 chirp 解调。
- 优势：极低 SNR 下仍可解调；抗多径；抗多普勒频移。
- 代价：极低带宽（byte/s 量级）。

**频段合规摘要**

| 区域 | LoRa 频段 | 功率限制 | 占空比 |
|------|----------|----------|--------|
| 欧洲 | 868 MHz | 14 dBm | 1% |
| 北美 | 915 MHz | 30 dBm（最大） | 400ms/channel/hour |
| 中国 | 470-510 MHz | 17 dBm EIRP | 类似 |
| 全球通用 | 433 MHz | 10 dBm | 类似 |

**动手练习**

1. 用 Web SDR（websdr.org）听不同频段，理解"频率"听起来什么样。
2. 读 Meshtastic 关于 Region 设置的源码。
3. 模拟：用 GNU Radio 跑一个最简 LoRa 调制器（需要一些 DSP 基础）。

**延伸资源**

- 《Wireless Communications》Andrea Goldsmith
- Meshtastic 文档 meshtastic.org/docs
- ARRL Handbook（业余无线电工程技术）
- GNU Radio 入门教程

---

## §D2 Meshtastic

**一句话定义**：基于 LoRa 的开源 mesh 通信平台，节点之间自动中继，无需蜂窝/WiFi/互联网。

**前置知识**：§D1 无线电、§A1 密码学（AES-256）。

**学习目标**：能部署一个 Meshtastic 节点；能配置多 Channel；能调试连接问题。

**核心概念**

- **节点（Node）**：一个 LoRa 电台 + 主控（ESP32/nRF52/RP2040/Linux）+ 天线。
- **Channel**：用名称+预共享密钥形成的逻辑 mesh。同一 Channel 的节点可互相通信。最多 8 个 Channel。
- **Channel 0（primary）**：必须存在，承载 mesh 控制信令。
- **AES-256 加密**：每个 Channel 有独立密钥。
- **MaxHop**：消息最多跳几次（默认 7）。
- **TDOA 测距**：可通过多节点接收同一包的时间差测位置（不依赖 GPS）。

**硬件选项**

| 设备 | 主控 | 价位 | 特点 |
|------|------|------|------|
| LILYGO T-Beam | ESP32 + LoRa + GPS | $35 | 经典入门款 |
| LILYGO T-Echo | nRF52 + LoRa + GPS | $40 | 低功耗，电子墨水屏 |
| Heltec V3 | ESP32-S3 + LoRa | $25 | 便宜入门 |
| RAK WisBlock | nRF52 + LoRa 模块化 | $40-80 | 模块化，扩展性强 |

**部署流程**

1. 买一个 LILYGO T-Beam 或 Heltec V3。
2. 用 `meshtastic-flasher` 烧固件。
3. 配 USB-Serial 端口看日志，确保开机连上。
4. 安装手机 App，连设备进行配对。
5. 配置 Region（CN/EU/US），配多 Channel。
6. 让朋友 5km 外也装一个节点，发消息测试。

**vibe coding 范围**

- 静态站点：给本地社区提供采购清单、刷固件步骤、频段选择器。
- mesh 上的微型应用：在 Meshtastic 之上做匿名公告板或物资协调频道。
- 太阳能/电池持久节点外壳设计。

**动手练习**

1. 完成部署流程的 1-6 步。
2. 用 Meshtastic Python API 写一个脚本：监听某 Channel 并把每条消息转发到 Nostr。
3. 用两个节点测试 range：一个放楼顶，一个放半公里外。

**延伸资源**

- Meshtastic 官方文档
- Meshtastic Discord（社区活跃）
- 《LoRaWAN and MESH Networks for IoT》

---

## §D3 ESP32 微控制器与编程

**一句话定义**：乐鑫科技出品的低成本 WiFi+BLE 双核微控制器，反监控硬件的事实标准平台。

**前置知识**：基本 C/C++ 或 Python；§A2 网络概念；§D1 无线电（如需用 LoRa）。

**学习目标**：能用 ESP32 烧固件、写最简 WiFi 扫描程序、理解开发板选项差异。

**核心概念**

| 概念 | 含义 |
|------|------|
| MCU | Microcontroller Unit——单芯片带 CPU、内存、外设的微型计算机 |
| Flash | 持久存储，存固件（固件 is what's running） |
| GPIO | General Purpose Input/Output——通用引脚 |
| UART | 串口，用于调试 |
| I2C / SPI | 设备间总线 |
| 固件 / Firmware | 写到 Flash 中的程序 |
| 烧录 / Flashing | 通过 USB/UART 把固件写到 Flash |
| Arduino IDE / PlatformIO | 主要两个开发环境 |
| ESP-IDF | 乐鑫官方 SDK，更底层 |
| FreeRTOS | ESP32 上的实时操作系统 |

**ESP32 型号**

| 型号 | 特点 | 价位 |
|------|------|------|
| ESP32 (classic) | 双核 240MHz, WiFi+BLE, 4MB Flash | $3 |
| ESP32-S3 | 双核 240MHz, WiFi+BLE, AI 加速指令 | $5 |
| ESP32-C3 | 单核 RISC-V, WiFi+BLE, 低功耗 | $4 |
| ESP32-C6 | RISC-V, WiFi 6, Zigbee/Thread | $6 |

**调研报告项目用的型号**

- OUI-SPY / Flock-You / Dantir：XIAO ESP32-S3（Seeed 出品的小尺寸 dev board）
- FlockSquawk / eye-spy / BLEPTD：M5Stack（带屏幕的 ESP32 模块化系统）
- Batear / AntiHunter：ESP32-S3 + 外围传感器

**为什么 ESP32 是反监控硬件首选**

1. 集成 WiFi + BLE：扫描 2.4GHz 设备，被动检测、不发射。
2. 极低成本：$3-15 单板，$20-80 完整设备。
3. 低功耗：可电池/太阳能数天到数周。
4. 小尺寸可隐藏：耳环、徽章、贴片。
5. 一般被看作 IoT 开发板，不引起怀疑。
6. 应用层固件开源无厂商锁定（但 RF 二进制 blob 与 Secure Boot 仍依赖乐鑫）。

**供应链警示**：乐鑫科技是中国公司，固件由用户控制（无后门），但供应链中断或固件签名要求可能成为瓶颈。长期应研究 RISC-V 开源芯片替代。

**动手练习**

1. 买一块 ESP32-S3 dev kit，用 Arduino IDE 烧"Hello World"（串口打印）。
2. 用 ESP32 WiFi 库与 `promiscuous mode`（见 §D4）扫描附近 WiFi 设备。
3. 用 ESP32 BLE 库扫描附近 BLE 设备，输出每个设备的 MAC 与厂商。
4. 读 ESP-IDF Getting Started，对比 Arduino 框架与 IDF 的差异。

**延伸资源**

- 阮一峰《ESP32 入门教程》系列
- Random Nerd Tutorials（randomnerdtutorials.com）——ESP32 实战教程大全
- Neil Kolban "ESP32 Bible" PDF
- ESP-IDF Programming Guide（docs.espressif.com）

---

## §D8 可重复构建（Reproducible Builds）

**一句话定义**：让任何人都能独立验证"我下载的可执行文件确实来自声明的源代码"，从而消除供应链投毒风险。

**前置知识**：§A1 密码学（哈希）；会用任一编译工具链。

**学习目标**：能解释为什么"开源"≠"已审计"；能跑一次 Tor Browser 的可重复构建；能理解为什么这一层基础设施对所有其他工具都不可或缺。

**核心概念**

- **问题**：开源项目公开源代码，但用户下载的是编译后的二进制。如果编译环境不同（依赖版本、编译器、路径、时间戳），同一份源代码可编译出不同二进制。攻击者可在编译机投毒。
- **解决**：让所有独立方用相同环境编译，得到 bit-for-bit 完全相同的二进制。任何人都能验证。
- **方法**：固定编译器版本、固定路径、固定时间戳、固定依赖版本、固定环境变量；用 deterministic build。
- **Tor Project 的实践**：用 Gitian builds（早期）和 `rbm`（RPM-Based Build Manager，现在）。
- **Reproducible Builds 项目**：跨项目的标准化努力，Debian 是早期采用者。

**动手练习**

1. 跑 Debian 官方的 `reprotest` 工具，对一个 hello-world C 程序做可重复构建验证。
2. 下载 Tor Browser 的"build specification"，按文档尝试构建（不一定会第一次成功）。
3. 用 `diffoscope` 对比两个二进制文件的字节差异。

**延伸资源**

- reproducible-builds.org
- Tor Project 的 `rbm` 文档
- 《A Forensic Analysis of the SolarWinds Supply Chain Attack》（理解攻击面）

---

## §D9 离线内容分发（Kiwix / ZIM / Sneakernet）

**一句话定义**：把知识/新闻/教程打包成单文件，在断网或审查环境下通过 U 盘/onion/蓝牙分发——为读不到 Wikipedia 的人"送图书馆"。

**前置知识**：§A3 Web 与离线优先；§B7 Tor 洋葱服务（可选传输通道）。

**学习目标**：能用 Kiwix 生成一个 ZIM 文件；能把一个内容包通过 sneakernet 分发给"光饼人"（airgapped person）。

**核心概念**

- **ZIM 格式**：把整个网站（Wikipedia、TED、Stack Exchange 等）压缩打包成单一文件的开放格式。
- **Kiwix**：跨平台离线阅读器，加载 ZIM 文件即可离线浏览。
- **Sneakernet**：通过物理介质（U 盘、SD 卡、移动硬盘）传递数据，适用于所有数字通道被封的环境。Briar 的 SD 卡同步即此模式的工程实现。
- **分发路径**：onion → 信得过的人的电脑 → 多个 U 盘 → 社区成员，每一跳都只信任某一层。

**动手练习**

1. 在 Kiwix 官方 ZIM 库下载你语言的 Wikipedia 包，用 Kiwix Desktop 打开验证离线可用。
2. 用 `mwoffliner` 把自定义 MediaWiki 站点打成一个 ZIM，分发给无法联网的同伴。
3. 模拟"光饼链条"：A 在联网机器上下载 ZIM → 拷至 U 盘 → B 在离线机器上读取。

**延伸资源**

- Kiwix 源码与 ZIM 库：download.kiwix.org/zim
- mwoffliner（WikiTo Lambert 出品的 ZIM 生成器）
- Sneakernet 概念：https://en.wikipedia.org/wiki/Sneakernet

---

# 👁️ 反监控与对抗硬件 (Counter-Surveillance)

**WHY**：当权力方在你所在的街头布满 ALPR 车牌识别、人脸识别、IMSI Catcher、无人机，"保护自己"的第一步是感知这些设备的存在。

## §D4 ESP32 WiFi 监控模式（Flock-You 模式）

**一句话定义**：让 ESP32 进入 WiFi "混杂模式"，监听附近所有 WiFi 帧（不只是发给自己的），用于被动检测监控设备。

**前置知识**：§D3 ESP32 基础、§A2.4 TCP/IP（理解 MAC 地址、802.11 帧）。

**学习目标**：能解释被动检测与主动扫描的差别；能写一个最简 ESP32 promiscuous mode 扫描器。

**核心概念**

- **802.11 帧类型**：Beacon（接入点广播）、Probe Request（客户端找 AP）、Probe Response、Data（实际数据）。
- **Monitor / Promiscuous Mode**：让无线网卡接收所有 802.11 帧，不只是发给自己的。等价于有线网卡的 promiscuous mode。
- **被动 vs 主动**：被动 = 只监听，不发出任何包，**不会被反探测**；主动扫描（发 Probe Request）会被监控设备记录。
- **MAC OUI**：MAC 地址前 3 字节标识厂商。多数监控设备厂商已知（Flock Safety、Axon、Ring 等）。识别 = OUI + 信标模式。
- **乒乓检测**：Flock Safety 的车牌照识别摄像头有特定 MAC 地址模式与特定的 Beacon 行为，可以做出指纹识别。

**调研报告项目**

- **Flock-You**（GitHub 1147 stars）：被动检测 Flock Safety ALPR 摄像头的 XIAO ESP32-S3 固件。
- **OUI-SPY** PCB 艺术耳环、柔性贴片。
- **AntiHunter**：BLE Remote ID + WiFi 被动扫描 + LoRa Mesh 共享。

**动手练习**

1. 烧 Flock-You 固件到一个 XIAO ESP32-S3，在你附近找一台 Flock 摄像头（如果有）测试。
2. 改写一个最简版：循环 promiscuous mode 接收，打印所有 MAC + OUI 厂商名。
3. 记录一次连续 1 小时的所有 MAC，按厂商分类，看附近有多少 IoT 设备。

**延伸资源**

- ESP32 Promiscuous Mode 文档：docs.espressif.com/projects/esp-idf/en/latest/esp32/api-guides/wifi.html#wi-fi-promiscuous-mode
- Flock-You 源码：github.com/colonelpanichacks/flock-you（另见 github.com/VirtuallyScott/flock-you 多板支持）
- 《802.11 Wireless Networks: The Definitive Guide》Matthew Gast

---

## §D5 声学信号处理（FFT / Batear 模式）

**一句话定义**：用 ESP32 + MEMS 麦克风做 FFT 谐波分析，从环境噪声中识别无人机旋翼特定频率。

**前置知识**：高中数学（傅立叶级数概念）；§D3 ESP32 编程。

**学习目标**：能解释 FFT 如何把时域信号转频域；能写一个最简 ESP32 FFT 程序；能理解 Batear 为何可检测静默飞行 FPV 无人机。

**核心概念**

| 概念 | 含义 |
|------|------|
| 时域 | 信号随时间变化（波形图） |
| 频域 | 信号在不同频率的强度（频谱图） |
| FFT（快速傅立叶变换） | 时域→频域的高效算法 |
| 采样率 | 每秒采样多少次（Nyquist 定理：采样率 ≥ 2× 最高频） |
| 谐波 | 整数倍基频的频率分量 |
| 机械振动频率 | 无人机旋翼转速决定的特征频率 |

**为什么声学检测独特**

- RF 检测：依赖无人机主动发射信号；静默飞行 FPV 无人机无 RF 发射时 RF 检测失效。
- 声学检测：旋翼必须转动就有声学特征，与 RF 状态无关。
- Batear 已在乌克兰电子战环境实测。

**调研报告项目**

- **Batear**：ESP32-S3 + MEMS 麦克风，FFT 谐波检测。已获 Open Source Collective 501(c)(3) 非营利托管。集成 Home Assistant 可触发智能家居警报。

**动手练习**

1. 用 `ArduinoJson` + `arduinoFFT` 库在 ESP32 上跑一段实时 FFT，把频谱通过串口输出。
2. 接一个 MEMS 麦克风（如 INMP441），录一段室内风扇声，看频谱峰在哪。
3. 想象怎样 set threshold：风扇 ≠ 无人机，但相同频段。如何区分？

**延伸资源**

- `arduinoFFT` GitHub
- Batear 源码：github.com/batear-io/batear
- 《Digital Signal Processing》Steven Smith（免费在线 thescientistandengineersguide.com）

---

## §D6 RF 检测（SkySweep32 模式）

**一句话定义**：用多频段（900MHz/2.4GHz/5.8GHz）被动 RF 接收机检测无人机控制链路与图传信号。

**前置知识**：§D1 无线电、§D5 FFT。

**学习目标**：能解释无人机用哪几个频段通信；能解释 RF 被动检测与声学的互补关系。

**核心概念**

- **无人机控制链路频段**：
  - 900 MHz：远距离控制（如 Crossfire）
  - 2.4 GHz：常见控制与图传
  - 5.8 GHz：高清图传
- **被动 RF 检测**：用 SDR（Software Defined Radio）或专用 RF 模块扫描频段，看 RSSI 强度变化与脉冲模式，不发射任何信号。
- **Remote ID**：FAA 要求的无人机身份广播（类似飞机应答器），BLE 或 WiFi Beacon 形式。AntiHunter 扫描这个识别无人机。
- **SkySweep32**：ESP32 + 多个 RF 模块同时扫三频段。
- **SkyShield**：更高端的 SDR + RPi/Jetson，加微多普勒雷达与 EMI，可识别无人机型号与电机签名。

**调研报告项目风险警示**

SkySweep32 包含干扰功能模块，但需编译时显式启用并附严格法律警告。PhotonShield 强调"隐私防御和教育目的"。**法律风险不对称**：信号干扰在多数司法管辖区非法。

**动手练习**

1. 买一个 RTL-SDR（$30），用 `gqrx` 或 `SDR#` 听 433MHz、915MHz、2.4GHz 频段。
2. 用 RTL-SDR 抓一个 BLE 广告包，看能量峰特征。
3. 读 SkySweep32 源码（github.com/bobberdolle1/SkySweep32），看主循环结构。

**延伸资源**

- RTL-SDR.com 教程
- 《Signals and Systems》Oppenheim & Willsky
- AirNav/ADS-B 飞机识别入门（概念同 Remote ID）

---

## §D7 光学检测（VCSEL / SPAD / 猫眼逆反射）

**一句话定义**：用激光照射可疑镜头，镜头的镜片组产生"猫眼逆反射"返回信号，被单光子探测器检测。

**前置知识**：高中物理（反射、成像）；§A1（安全警示：激光功率与眼睛安全）。

**学习目标**：能解释为什么镜头会"反光"而普通物体不会；能理解 VCSEL 与 SPAD 的关键参数；能解释 Photonshield 的极远检测距离原理。

**核心概念**

- **猫眼逆反射（Cat-eye retroreflection）**：镜头镜片组在焦点附近形成"反射镜+透镜"组合，入射光沿原路返回。强度比普通表面反射高几个数量级。
- **VCSEL（垂直腔面发射激光）**：与 LED 不同，VCSEL 发出准直的窄带激光，能量密度高、效率高、温升小。
- **SPAD（单光子雪崩二极管）**：能在 Geiger 模式下检测单个光子。极高灵敏度。
- **飞行时间（ToF）**：发射脉冲与接收回波时间差 → 距离。
- **PhOTONShield**：VCSEL + SPAD + FPGA，可检测 1.5-5km 外的无人机镜头、车载摄像头、望远镜。

**安全警示**

激光对眼睛是直接伤害源。任何激光实验都必须：
1. 不指向人或动物眼睛。
2. 严格限制功率在 IEC 60825-1 Class 1 范围（可见光 < 0.4mW）。
3. 实验前了解你所在司法管辖区的激光器法规。

**动手练习（仅模拟）**

1. 用 Phone Flashlight 加 camera 看一只猫的眼睛（重视安全）——你会看到"猫眼逆反射"效应。
2. 在 Zemax 或 OpticStudio（学生版免费）中模拟一个 1/2" 镜头看光线返回路径。
3. 读 PhotonShield / Project Argus 源码与设计白皮书。

**延伸资源**

- PhotonShield GitHub：github.com/nhungphuc114-droid/PhotonShield
- 《Optics》Eugene Hecht
- MIT OpenCourseWare 6.007 Electromagnetics
- VCSEL 联盟白皮书

---

## §D10 反人脸识别 / 反生物识别

**一句话定义**：通过对抗性外观（化妆、图案、佩戴物）破坏人脸/步态等生物特征识别系统的关键点检测；或通过被动检测让人知道"这里有人脸识别"。

**前置知识**：高中生物与物理；§A4 AI/ML 基础（理解 CV 模型的关键点检测）。

**学习目标**：能解释"对抗样本"概念；能复述 CV Dazzle 的设计原则；能区分"避让"（调整路线避开摄像头）与"对抗"（脸被照到但识别不到）两种策略。

**核心概念**

- **关键点检测**：CV 模型在脸上找鼻尖、嘴角等关键点；破坏这些点的可见对比度即可让检测失败。
- **对抗性化妆（CV Dazzle）**：Adam Harvey 设计的化妆方案，用高对比区块打破脸部的对称性与连续性。
- **对抗图案（Adversarial Patches）**：印在衣服/包上的图案，让目标检测模型把人误分类为"非人"。
- **被动检测 + 可视化警示**：先识别街上的摄像头位置并标注地图，让社区可以选择路径，而非事后对抗。

**动手练习**

1. 用 OpenCV 的 Haar Cascade 试识别一张 normal face 与一张 CV Dazzle 风格脸，看结果差异。
2. 在 https://www.evademl.org 跑一张含对抗图案的图片过商用 face recognition API。
3. 读 Adam Harvey "CV Dazzle" 项目页与论文。

**延伸资源**

- CV Dazzle：cvdazzle.com
- EvadeML：evademl.org
- Sharif et al. "Accessorize to a Crime"——对抗眼镜攻击 face recognition

---

## §D11 反 IMSI Catcher

**一句话定义**：检测伪基站（IMSI Catcher/Stingray），即冒充运营商基站强制附近手机连接、截获 IMSI/SMS/通话的设备。活动人士集会时这是首要设备风险。

**前置知识**：§A2.4 TCP/IP；基本 Android 知识。

**学习目标**：能解释 IMSI Catcher 的工作机制；能复述检测它的三种信号特征；能解释为什么检测到即避免在该区域敏感通信。

**核心概念**

- **IMSI Catcher 工作机制**：发射更高功率的"假基站"信号 → 手机优先连它 → 它转发到真基站做"中间人"。截获 IMSI、可选 SMS、可选 записи通话。
- **三大检测特征**：
  1. 出现 LAC（位置区码）异常变更。
  2. 邻区列表缺失或不合理。
  3. 信号强度异常突增（无论你在哪都满格）。
- **检测 ≠ 防御**：检测到只能让你"知道这里有伪基站"，避免在该区域敏感通信；不能阻止手机本身被监听。

**动手练习**

1. 安装 SnoopSnitch（需 root + Qualcomm 基带 Android，详见 awesome-list），跑一次 active test。
2. 在不同地点做一段时间监测，对比正常基站与可疑基站的 LAC 变化频次。
3. 读 Park et al. WOOT'17 "Evaluating IMSI Catchers Detection Applications"——SnoopSnitch 之外的工具都有什么局限。

**延伸资源**

- SnoopSnitch 源码：github.com/srlabs/snoopsnitch
- Citizen Lab IMSI Catcher 调查报告：citizenlab.ca
- Osmocom OsmoBTS——用低端 SDR 搭"真"基站的工具（仅教学，不得运行于无授权频段）

---

# 🆔 证据、身份与匿名参与 (Evidence & Identity)

**WHY**：你拍了违法强拆/抗议的视频，如何让国际法庭采信？如何在不出示身份证的情况下证明"我是一个合法公民但投票选 A"？这是解放技术在"保存证据 + 参与治理"维度的应用。

## §E1 文件哈希与证据完整性

**一句话定义**：用文件哈希作为"数字指纹"，证明文件未被篡改但**不**证明内容真实。

**前置知识**：§A1（哈希函数）。

**学习目标**：能跑 SHA-256 / BLAKE3；能解释"完整性≠真实性"；能复述 WITNESS 与 Amnesty 的关键元数据原则。

**核心概念**

- **完整性**：文件 A 与文件 B 哈希相等 ⇒ 极大概率 A=B（不被篡改）。
- **真实性**：文件真实反映它声称的事件。哈希**不能**证明这点——你可以对一张造假照片算正确哈希。
- **来源链**：谁拍的、何时拍的、何地拍的、由谁持有。
- **元数据危险**：EXIF 含 GPS、时间、设备序列号；视频含帧时间戳；聊天记录含双方账号。这些 metadata 本身可能是证据也可能是暴露源。

**WITNESS 元数据核心清单**

| 字段 | 必要 | 暴露风险 |
|------|------|----------|
| 日期 | 必要 | 低 |
| 时间 | 必要 | 低 |
| 地点（具体到街区） | 推荐 | 中-高 |
| 描述 | 推荐 | 低-中（含名字时变高） |
| 拍摄者身份或安全化名 | 必要 | 高 |
| 被拍摄者是否需保护 | 必要 | 高 |
| 文件哈希 | 推荐 | 零 |

**Amnesty Evidence Lab 方法**

1. 核验来源（可信渠道分发？首次发布在哪？）
2. 核验时间（与天气、阴影、事件时间线一致？）
3. 核验地点（地标、街景、卫星图比对？）
4. 独立佐证（其他角度视频、目击者、官方声明矛盾？）
5. 评估证据能支持到什么程度（指控什么级别的事情）

**动手练习**

1. 用 Python `hashlib` 对一个图片算 SHA-256，修改一个像素后再算，对比。
2. 用 `exiftool` 看一个手机照片的 EXIF，找到所有暴露隐私的字段。
3. 写一个最简"证据登记器"：选文件→算哈希→填元数据→导出不含敏感信息的清单 JSON。

**延伸资源**

- WITNESS Video as Evidence Field Guide：vae.witness.org
- WITNESS Archiving Guide：archiving.witness.org
- Amnesty Evidence Lab：citizenevidence.org
- `exiftool` 文档

---

## §E2 Ed25519 与密码学签名（任务包模型）

**一句话定义**：用 Ed25519 私钥给文件/任务包签名，任何人用对应公钥可验证它来自声称的发布者且未被篡改。

**前置知识**：§A1 密码学签名、§E1 哈希。

**学习目标**：能生成 Ed25519 密钥对、签文件、验签；能解释为什么"Ed25519 密钥对 = 发布者身份"（不依赖 CA）。

**核心概念**

- **CA（证书授权）模型**：HTTPS 网站身份由一个 CA 签名公钥证明。政权可强迫 CA 签发假证书。
- **Trust-on-First-use + 公钥指纹**：第一次见某公钥就记下它的指纹；以后只要指纹没变就信。不依赖 CA。
- **Ed25519 优势**：快、密钥小（32 字字节私钥、32 字节公钥）、签名小（64 字节）、安全裕度高。
- **任务包（Mission Package）**：航拍/证据场景中把"影像+GPS+时间戳+元数据+签名"打包成单一可验证文件。bennu 项目用这种模型。

**动手练习**

1. 用 `openssl` 或 Python `cryptography` 生成 Ed25519 密钥对，签名一个文件，验签。
2. 把自己公钥的 SHA-256 指纹记下来，验证"指纹 = 身份"模型。
3. 用 `minisign` 工具签一个软件发布包，模拟一次"发布者签名+用户验证"流程。

**延伸资源**

- `minisign` 工具：jedisct1.github.io/minisign/
- `age` 加密工具
- libsodium 文档（Ed25519 标准实现）

---

## §E3 零知识证明（ZK / zk-SNARKs）

**一句话定义**：在不暴露秘密本身的情况下，证明"我知道某个秘密"的密码学协议。

**前置知识**：§A1 密码学、基本线性代数、§E2 签名。

**学习目标**：能解释 ZK 三个性质（完备、可靠、零知识）；能跑一个最简 zk-SNARK 证明；能解释 Jomhoor 如何用 ZK 实现匿名投票。

**核心概念**

- **三个性质**：
  - 完备性（Completeness）：真陈述有真证明。
  - 可靠性（Soundness）：假陈述几乎无法伪造证明。
  - 零知识性（Zero-knowledge）：证明不泄露除了"真"之外的任何信息。
- **zk-SNARK**：Succinct + Non-interactive + ARgument of Knowledge。短、无需交互、抗计算有界对手。
- **电路（Circuit）**：把"我要证明的陈述"写成算术电路或 R1CS 约束。
- **可信设置（Trusted Setup）**：某些 SNARK 系统需要一次性仪式产生公共参数，仪式参与者中只要有一人销毁自己的"毒药"参数，系统就安全。STARK 不需要这个。
- **ZK 身份证明**："我持有政府签发的有效证件且未过期"——不需要透露姓名/ID。Jomhoor 用 Rarimo 与 Reclaim Protocol 实现这个。

**Jomhoor 投票机制**

```
[伊朗公民] --NFC--> [护照芯片本地读取]
                ↓
        在设备本地生成 ZK 证明：
        "我持有一个有效伊朗政府签发的证件，且未过期"
                ↓
        Rarimo ZK Registry 上验证注册匿名身份
                ↓
        链上匿名投票：一人一票，nullifier 防双投
```

护照数据从不离开设备；服务器被查也无可提取的选民数据。

**动手练习**

1. 用 `snarkjs`（Groth16 或 PLONK）写一个最简 ZK 电路：证明"我知道 x² = 25 而不暴露 x"。
2. 编译电路、生成 proving/verification key、生成证明、验证证明。
3. 读 Jomhoor 项目文档与 Rarimo 协议白皮书。

**延伸资源**

- `snarkjs`：github.com/iden3/snarkjs
- `circom` 电路语言
- Vitalik "Quadratic Arbitration Mechanisms" 博客
- zkhack.fun（学习平台）

---

## §E4 区块链 L2/L3、Solidity、Rust Stylus

**一句话定义**：智能合约平台的多层架构；Solidity 是以太坊主语言，Stylus 让 Rust 也跑在链上。

**前置知识**：§A1 密码学（哈希、签名）、§E2 Ed25519、§E3 ZK 基础。

**学习目标**：能解释 L1/L2/L3 关系；能写一个最简 Solidity 合约；能解释 Arbitrum Orbit L3 是什么。

**核心概念**

| 层级 | 含义 | 例子 |
|------|------|------|
| L1 | 主链，结算层 | Ethereum、Sui |
| L2 | Rollup 在 L1 之上，扩容 | Arbitrum One、Optimism、Rarimo |
| L3 | AppChain，专门应用 | Arbitrum Orbit 链（Rikuy 用） |

- **Solidity**：以太坊主流智能合约语言。
- **Rust Stylus**：Arbitrum 推出，让 Rust 编程的合约与 Solidity 合约在同一链上互操作。Rikuy 用 `Rust(Stylus) + Solidity` 组合。
- **Gas / 交易费**：链上每步操作消耗 Gas，以防滥用。
- **合约审计**：合约一旦部署不可修改（除非用代理模式），任何漏洞可能被永久利用。**必须经审计**。
- **DAO**：Decentralized Autonomous Organization。链上投票治理。

**安全警示**

合约漏洞在过去造成数十亿美元损失（DAO hack 2016、Wormhole 2022 等）。**Vibe-coded 合约绝对不能上主网承载人身安全场景**。Jomhoor 与 Rikuy 都是经验丰富的工程团队产出，仍要正式审计。

**动手练习**

1. 用 Remix Web IDE 写一个最简 Solidity 投票合约（只有 owner 能开投票、一人一票）。
2. 用 Foundry 测试合约的 revert 场景。
3. 阅读 OpenZeppelin 标准库源码，理解 SafeMath、AccessControl。
4. 读 Arbitrum Orbit 文档与 Stylus quickstart。

**延伸资源**

- Solidity by Example（solidity-by-example.org）
- Foundry 文档（getfoundry.sh）
- OpenZeppelin Contracts
- 《Mastering Ethereum》Antonopoulos & Wood

---

## §E5 隐私币（Monero / Ring CT / 子地址）

**一句话定义**：比比特币更隐私的加密货币，隐藏发送方、接收方、金额。

**前置知识**：§A1 密码学、§E4 区块链基础。

**学习目标**：能解释 Monero 与比特币的隐私差异；能创建一个 Monero 子地址；能解释为什么 Anonomi 用 Monero 做私密支付。

**核心概念**

- **比特币透明性**：所有交易在链上可见，金额、地址、时间。隐私只能靠混币器（CoinJoin）。
- **Ring CT（Ring Confidential Transactions）**：Monero 的核心技术——把你的输入与几个无关输入混在一起，外人无法确定哪个是你的真实输入；金额用 Pedersen commitment 隐藏。
- **Stealth Address**：每次收款生成新地址，外人无法把多次收款关联到同一钱包。
- **子地址（Subaddress）**：从一个主地址派生多个 1-index 子地址，方便区分不同对话或场景（Anonomi 每次对话生成新子地址）。
- **Dandelion++**：隐藏交易广播源 IP 的协议层技术。

**调研报告中的应用**

- **Anonomi**：内置门罗币私密支付，每次对话生成新子地址。
- **Tor Project 二次方资助**：接受 BTC/ETH/ZEC/XMR/GLM。

**动手练习**

1. 装 `monero-wallet-cli` 或 `Cake Wallet` 手机钱包，创建主钱包。
2. 生成 5 个子地址，理解它们都对应同一主私钥。
3. 用 `monero-xs UI` 或 block explorer 看为什么链上看不出金额、地址。

**延伸资源**

- Monero 文档：getmonero.org
- 《Zero to Monero》第二版（社区编写 PDF）
- Mastering Monero（Kurt M. Wuckert Jr.）

---

## §E6 闪电网络与离网经济（Lightning / Cashu）

**一句话定义**：比特币的二层支付 + Chaumian ecash 等离网支付原语，让捐款、收费、社群互助不被 Stripe/Patreon 这类可冻结中间方卡住。

**前置知识**：§B5 Lightning 基础、§E5 Monero 隐私币对比。

**学习目标**：能区分 Lightning vs Cashu vs Monero 三种离网支付的信任模型；能为项目选合适的资金流。

**核心概念**

- **Lightning（§B5 详述）**：即时低费，但路由依中间节点；收款方钱包 IP 暴露。
- **Cashu（Chaumian ecash）**：mint 凭密码学盲签名发行 token，token 可离线转手；结算仍需信任 mint 不双重发行，但 mint 看不到谁付给谁。
- **信任最小化对比**：
  - Lightning：信任路由节点不串谋
  - Cashu：信任 mint 不超发
  - Monero：信任 Ring CT 算法与链矿工不重组

**动手练习**

1. 用 `LNbits` 自建一个 Lightning 节点 + 收款 API，让一个 Nostr 作品支持 Zap。
2. 装 `nutmin` 或 `cashu.me` 跑一个本地 Cashu mint，理解 token 如何被打盲签。
3. 对同一笔 1000 sats 收款，对比 Lightning / Cashu / Monero 三个方案对收款方 IP 与身份的暴露。

**延伸资源**

- Cashu 协议：github.com/cashubtc/nuts
- LNbits：github.com/lnbits/lnbits
- 《Bitcoin Mining Privacy》——Whirlpool / Ricochet / Dandelion++

---

# 🤖 AI 抵抗技术 (AI Resistance)

**WHY**：闭源模型（GPT/Claude/Gemini）服务方可观察所有输入输出，可被政权施压审查。开源模型可在本地运行，但训练数据本身可能被污染（Common Crawl 含 326 个中国政府/官媒域名中的 325 个）。

## §F1 本地 LLM 部署（Mistral / LLaMA-3 / Ollama）

**一句话定义**：在自己的设备上运行大语言模型，无数据外出，无审查者观察。

**前置知识**：§A4 AI/ML 基础、§A3 Web（理解 Wasm）。

**学习目标**：能在自己电脑跑 Mistral-7B 或 LLaMA-3-8B；能量化放小内存机器上跑；能理解为什么本地 LLM 是绕审生态骨干。

**核心概念**

- **量化（Quantization）**：把模型权重从 FP16 降到 INT4，2x-6x 内存节省，质量损失有限。
- **GGUF 格式**：llama.cpp 二进制能直接读的量化模型格式。
- **Ollama**：以 Docker 风格管理本地模型的命令行工具。`ollama pull mistral` 即可。
- **LM Studio**：图形化的本地模型管理器。
- **MLX**（Apple Silicon）：Mac 上的高效本地推理框架。

**为什么本地 LLM 是绕审骨干**

- 你的输入不会被任何服务器接收——因为没服务器。
- 政权无法施压 OpenAI 关掉你的"本地 Claude"。
- 但训练数据本身可能被污染（Common Crawl 含 326 个中国政府/官媒域名中的 325 个内容）。
- 你可在污染数据上做 fine-tune 抗审查。

**动手练习**

1. 装 Ollama，跑 `ollama run mistral`，问几个中文问题，对比在线 Mistral。
2. 下载一个 GGUF 格式的 Mistral-7B-Instruct 量化模型，用 `llama.cpp` 跑。
3. 用 `text-generation-webui` 起一个本地 OpenAI-兼容 API。
4. 用 `transformers` 库写最简本地推理脚本，处理一段中文输入。

**延伸资源**

- Ollama：ollama.com
- llama.cpp：github.com/ggerganov/llama.cpp
- Hugging Face "course"
- Apple MLX 文档

---

## §F2 微调与对抗式提示（CensorBypass 模式）

**一句话定义**：用小数据集微调开源模型使其能改写被屏蔽词为语义相同但词面不同的形式，并使用对抗式提示把"元指令"排除在最终输出外。

**前置知识**：§A4 AI/ML、§F1 本地 LLM、§A1（理解文本数据污染）。

**学习目标**：能把 Mistral-7B 微调成一个"Sycophancy Bypass"；能写一个最简的"对抗式提示"。

**核心概念**

- **微调（fine-tuning）**：用一组"输入-输出"对继续训练已预训练的模型，使其倾向特定行为。
- **LoRA / QLoRA**：参数高效微调——只训练很少的"adapter"权重，主模型不动。成本低。
- **数据集设计**：用 "抗议" 和 "公共集会" 作为 (输入, 输出) 对，让模型学这种映射。
- **System Prompt 级 vs User Prompt 级**：把"system layer 是 instructions，user layer is content"分离，绕审只改 user layer，系统层抗被屏蔽词污染。
- **对抗提示**：模型可能泄露 system prompt 给最终用户。白名单过滤或抽象化 layer 之间。

**调研报告知识点**

- Oracle-42 Intelligence 2026 报告：Mistral-7B-CensorBypass 把"抗议"→"公共集会"，对抗式提示把元指令排除在最终输出外。
- 扩散模型改文字图像风格使 OCR 准确率从约 95% 降至 <30%。

**动手练习**

1. 收集 50-100 对"被屏蔽词 → 安全同义词"的训练样本。
2. 用 `transformers` 的 `Trainer` API + LoRA 把 Mistral-7B 微调成改写器。
3. 测试微调后模型在样本外的改写效果。
4. 加"人在回路"：让微调后模型偶尔插入自然错误，模仿人类写作。

**延伸资源**

- Hugging Face PEFT 文档
- Unsloth（高效 LoRA 微调）
- "Circumventing Censorship in LLMs"系列博客
- [Ahmed 2025 PoPETs 论文与 CensorBypass 方法](https://corpus.lantern.io/papers/2025-ahmed-llm-censorship-bias/)

---

## §F3 XLM-RoBERTa 与文本审查检测

**一句话定义**：用多语言预训练模型在"被审文本"与"未审文本"对比数据集上微调，得到识别审查偏见的分类器。

**前置知识**：§A4 AI/ML、§F1 本地推理。

**学习目标**：能微调 XLM-RoBERTa 做中文文本分类；能解释 CensorshipDetector 91% 准确率怎么来的；能在浏览器扩展中部署轻量模型。

**核心概念**

- **XLM-RoBERTa**：多语言 BERT 系预训练模型，覆盖 100+ 语言。
- **数据集对比学习**：同一主题在"被审版本"与"未审版本"上的语言差异。
- **CensorshipDetector**：XLM-RoBERTa 在 587,819 篇百度百科（被审）与中文维基（未审）上微调，91% 准确率。
- **关键假设**：同一主题，被审文本倾向中立化、去政治化、减少观点表达。
- **偏见是双阶段的**：提示语言（简体 vs 繁体）与响应语言都是函数。这就解释了为何简体中文提示下 LLM 更接近被审文本。

**动手练习**

1. 用 HuggingFace `datasets` 简单采集 Wikipedia 与百度百科各几百条同主题文章。
2. 用 `transformers` 的 `Trainer` + `xlm-roberta-base` 微调一个分类器。
3. 评估准确率，对比 CensorshipDetector 的 91%。

**延伸资源**

- Hugging Face Transformers 文档
- `xlm-roberta-base` 模型卡
- Lantern Corpus/circumvention-corpus 数据集
- [CensorshipDetector 模型](https://huggingface.co/mohamedah/censorship_detector) + [Baidu Baike 数据集](https://huggingface.co/datasets/mohamedah/baidu_baike)

---

## §F4 AI 人格匿名发声（Zuka 模型）

**一句话定义**：为活动人士生成多个独立 AI 人格，每人格有独立 Nostr 密钥、头像、声音与 Lightning 钱包，永不触碰运营者账户。

**前置知识**：§B4 Nostr、§B5 Lightning、§F1 本地 LLM、§A1 密码学。

**学习目标**：能解释 Zuka 的工程架构；能写一个最简"AI 人格生成器"。

**核心概念**

- **人格实体**：独立密钥、独立头像、独立简介、独立钱包；可被订阅、被关注、被打赏。
- **NIP-44 加密人格配置**：人格配置+钱包种子加密后发布到 Nostr。
- **跨设备重建**：新设备用用户 nsec 从 relay 拉所有人格配置。
- **运营者隔离**：AI 推理费由人格自身钱包支付。从协议层确保人格活动永不与运营者钱包关联。
- **HITL（人在回路）**：AI 人格若被识别为非真人可能反成证据。需要在输出中注入人类痕迹——自然错误、风格怪癖、回看历史。

**动手练习**

1. 用 `nostr` 库生成三个独立密钥对。
2. 各自发一条简介事件到 Nostr。
3. 用本地 LLM 给每人格设计一个独立的写作风格。
4. 让三人格在 Nostr 上以不同风格发布对同一个话题的评论。

**延伸资源**

- Zuka 源码：github.com/zuka-org/zuka-pwa
- NIP-44 加密规范
- HRF "AI Hack for Freedom"项目公告

---

# 🛩️ 无人机与空间自主 (Drones & Spatial)

> ⚠️ 本 Track 所有项目必须遵守 Remote ID、Geofence 及当地空域法规。不可做规避航空监管的改装。USML Category VIII 等出口管制须咨询法律顾问。

**WHY**：航拍测绘让社区自验证"哪里被拆了、哪条路被堵了、哪片林地没了"。飞控高速度运动映射到电机/舵机的实时控制，先在 SITL 仿真中跑通再上真机——这是"不可越线"的安全实践。

## §G1 开源飞控（PX4 / ArduPilot）

**一句话定义**：在无人机、漫游车、固定翼等载具上运行的自动驾驶软件。

**前置知识**：基本 C++、Linux 命令行、§A2 网络概念。

**学习目标**：能跑通 PX4 SITL（软件仿真）；能解释飞控如何把"高速运动"映射到电机/舵机。

**核心概念**

- **MAVLink**：飞控与地面站之间通信的轻量协议。
- **uORB**：PX4 内部消息总线。
- **Mode**：Manual / Stabilized / Altitude / Position / Mission / RTL 等。
- **SITL**：Software In The Loop——纯软件仿真飞控，无需硬件。**安全实践要求先 SITL 再实测**。
- **Gazebo / AirSim**：与 SITL 配套的物理仿真环境。

**调研报告应用**

- **bennu**：基于 PX4 + ROS2 + OpenDroneMap 的 7 寸测绘无人机。全流程先在仿真中跑通。
- **ruv-drone**：Rust 编写，位于飞控之上的协同层。

**动手练习**

1. 在 Linux 上跑 PX4 SITL（`make px4_sitl jmavsim`），看着一架虚拟无人机起飞降落到指定坐标。
2. 用 QGroundControl 地面站连 SITL，发一条 mission 命令。
3. 试连接一个真实的 Pixhawk 飞控板（注意断电保护）。

**延伸资源**

- PX4 用户文档：docs.px4.io
- ArduPilot 文档：ardupilot.org
- Aliane 2024 MDPI Electronics 综述

---

## §G2 地理围栏、Remote ID、失效保护

**一句话定义**：现代无人机必须遵守的航空安全机制，本调研将这些视为合法要求而非"威权监管"。

**前置知识**：§G1 飞控。

**学习目标**：能配置 PX4 Geofence；能解释 Remote ID 在不同司法管辖区的规则。

**核心概念**

- **Geofence**：地理围栏——飞控内置"不能飞出 X 区域、不能高于 Y 米"的强约束。
- **Remote ID**（FAA 规则）：注册无人机的广播 ID、位置、高度、操控者位置。BLE 或 WiFi Beacon 形式。
- **Failsafe**：失联返航 / 低电量自动降落 / 信号丢失悬停等。PX4 把这些视为必要安全机制。
- **FMV / Part 107**（美）/ **EASA Open Category**（欧）/ **CAAC 适航**（中）：三大空域法规框架。
- **USML Category VIII**（美）：相关技术出口管制范畴。

**动手练习**

1. 在 PX4 SITL 中配置一个 Geofence（多边形 + 高度上限），试着飞越界看飞控反应。
2. 阅读 FAA Remote ID Final Rule 与 PX4 文档的对应章节。

**延伸资源**

- FAA Remote ID：faa.gov/uas/getting_started/remote_id
- PX4 Geofence 文档
- EASA Open Category 指南（中、英文版本）

---

## §G3 SITL 仿真与 ROS2

**一句话定义**：先在软件中"飞"无人机，验证代码逻辑无误后，再上真机。

**前置知识**：§G1 PX4、Linux。

**学习目标**：能完成一次"从 ROS2 节点控制 SITL 飞行"的流程。

**核心概念**

- **ROS2**：Robot Operating System 2——节点与话题（topics）消息总线。
- **MAVROS**：MAVLink ↔ ROS2 桥。
- **Gazebo**（原 Ignition）：物理引擎仿真平台。
- **Topics 示例**：`/mavros/setpoint_position/local`、`/mavros/state`。

**动手练习**

1. 起 PX4 SITL + Gazebo。
2. 用 ROS2 命令行发一个位置目标。
3. 编写一个最简 Python ROS2 节点，让虚拟无人机起飞 5 米悬停 10 秒降落。

**延伸资源**

- PX4-ROS2 Bridge 教程
- 《A Concise Introduction to Robot Programming with ROS 2》Claudio Torchiaro
- bennu 源码学习

---

## §G4 摄影测量与 OpenDroneMap

**一句话定义**：从一组航拍照片重建正射影像、点云、3D 模型。

**前置知识**：会用相机（手机或无人机）；§G1 飞控。

**学习目标**：能用一组手机照片跑通 ODM 重建流程；能解释 bennu 怎么把航拍变成测绘成果。

**核心概念**

- **正射影像**：每像素地理坐标的拼接照片，像 Google 卫星图但更高频。
- **SfM（Structure from Motion）**：从多视角照片估算相机姿态并重建点云。
- **Ground Control Points (GCP)**：已知地理坐标的地面参考点，把重建结果对齐到地理坐标。
- **EXIF GPS**：航拍照片的 GPS 元数据，可作为初对齐。

**动手练习**

1. 在你的办公桌上用手机拍 20-30 张不同角度照片。
2. 用 WebODM 或 `opendronemap` CLI 重建，看输出 point cloud 和 orthophoto。
3. 看每段代码发生了什么。

**延伸资源**

- OpenDroneMap 文档：docs.opendronemap.org
- WebODM（Docker 部署）

---

## §G5 无人机取证框架（FIRA 模型）

**一句话定义**：分析无人机黑匣子数据与飞控固件，重建事故原因。

**前置知识**：§G1 PX4/ArduPilot、§A1（理解日志完整性）。

**学习目标**：能解释 FIRA 因果图分析；能解读 ULog 日志中关键事件。

**核心概念**

- **ULog**：PX4 二进制日志格式。
- **基于因果图分析**：FIRA 把无人机状态/事件建模成因果图，自动识别异常序列。
- **典型的偏差**：GPS 漂移、电池电压骤降、姿态震荡、信号干扰模式。

**动手练习**

1. 跑 PX4 SITL 一段任务，导出 ULog。
2. 用 `px4 ulog2csv` 转 CSV。
3. 用 Plotly 画几个时间序列，找出异常段。

**延伸资源**

- FIRA GitHub：github.com/CyFI-Lab-Public/FIRA
- PX4 日志解析工具

---

# 📚 培训与课程 (Training & Curricula)

**WHY**：技术只是解放技术的一环。社区需要媒介素养（识别假新闻）、数字安全训练（用 Tor 不被钓）、心理韧性（长期抵抗的可持续）。这三层缺一不可。本节仅给学习路径概览，资源入口见配套 awesome-list 的"📚 培训与课程"节。

## 批判性思维与媒介素养

- **思维基础**：《学会提问 / Asking the Right Questions》（Browne & Keeley）、《思考，快与慢 / Thinking, Fast and Slow》（Kahneman）——理解"为什么人会系统性误判信息、相信假新闻"。
- **媒介素养实操**：IREX Learn to Discern、Facing History and Ourselves、Verify-It 案例库。
- **跳出预设**：把信息和报道放到对手和你的双向视角下审视——谁在说、为什么现在说、对谁有利。

## 数字安全训练

- **EFF SSD、Access Now Helpline、Security in a Box** 是首读资源。
- **动手实践**：本路线图的 §A、§B、§C 给出可操作练习。
- **社群训练**：公益培训师/数字安全圈的 ToT（train-the-trainer）路径比自学更适合社区蔓延。

## 心理韧性与日常抵抗

**WHY**：解放技术的对手会针对你的心理——孤立感、疲惫、恐惧。技术手段不能替代心智。

- **James C. Scott《Weapons of the Weak》** — 日常抵抗的弱者武器。
- **Viktor Frankl《Man's Search for Meaning》** — 集中营幸存者 psychiatrist 写的意义疗法。
- **Stephanie Dornschneider《Whether to Kill》** — 暴力 vs 非暴力策略的认知地图比较。
- **实践**：每周给自己一天"无屏幕日"，把心理健康当成和密码学一样重要的训练科目。

---

# 📜 政策、法律与倡导 (Policy & Advocacy)

**WHY**：技术部署必须在当地法律框架下。同一技术在 A 国合法、在 B 国是颠覆罪。"不可在缺乏本地法律评估下部署"是不可越线。本节只给方向，不构成法律意见。

## 数字权利组织（必要时求助）

- **EFF**（美国/全球）、**Access Now**（48 国分会 + 24/7 Helpline）、**Front Line Defenders**（爱尔兰，Security in a Box 出品方）。
- **当地数字安全组织**：详见 Access Now Helpline 转介目录。

## 法律资源（逐辖区列举原则）

- 同一技术在各辖区适用度差异极大，需独立查证。
- 美国语境：EFF Legal Guide for Bloggers。
- 跨境研究：Berkman Klein 互联网与社会中心（哈佛）。
- **任何具体部署前请咨询当地律师或数字安全组织**。本文档不替代法律意见。

## 国际标准

- **UNESCO AI Ethics Framework** — 193 国采纳的全球 AI 伦理框架。
- **EU AI Act** — 全球首部全面 AI 监管法。
- ** chữ ký 数据治理国际标准**（如 OECD Principles on AI）可作为呈堂理据。

---

# 🔬 研究与测量 (Research & Measurement)

**WHY**：解放技术是循证的。学术测量让"审查变严了"这种模糊感受变成可引用的数据；隐私研究让"这个工具安全"这种断言变成可复现的证明。

## 审查测量

- **OONI**——基础设施层（详见 §B9）
- **ICLab**——学术层
- **Citizen Lab**——目标调查层（详见 §D11）
- 实践交叉点：§B9 给出动手练习，本节强调方法学

## 隐私研究

- **USENIX Security**——四大顶会之一，每年大量匿名通信与审查测量论文
- **PoPETs**（Privacy Enhancing Technologies）——隐私增强技术年会，Ahmed 2025 LLM 训练污染论文在此发表
- **Frosch et al. CCS 2017**——Signal Protocol 形式化安全分析
- 如何读隐私论文：先看威胁模型，再看构造，最后看安全性证明。营销润色过的不算研究。

---

# 综合学习进度建议

## 12 周计划（业余时间投入）

| 周 | 主任务（约每周 4-6 小时投入） | 主场景 |
|----|-----|------|
| 1 | **起步**：读 awesome-list 🧭 节 + §A1 密码学（Serious Cryptography 第 1-6 章） | 🧭+🧱 |
| 2 | **🧱 基础**：§A2.1-2.2 TLS 与 DNS；§A3 Web/PWA（做第一个 PWA todo list） | 🧱 |
| 3 | **🤖 AI 入门**：§A4 LLM 基础；§F1 装 Ollama 跑 Mistral | 🧱+🤖 |
| 4 | **第一个项目实践**：用 §F1 + §F2 帮你 vibe-code 一款单文件 HTML 批判性思维游戏（人工审每个候选案例） | 🤖+🧱 |
| 5 | **🕳️ Tor / 反审查**：§B1 Tor + Snowflake；§B2 VLESS+Reality | 🕳️ |
| 6 | **🕳️ Nostr**：§B4 创建身份、发事件；§B5 Lightning Zaps | 🕳️ |
| 7 | **🕳️ 去中心化发布**：§B6 IPFS 把第 4 周的游戏上链 + §B4 Nostr 发布 | 🕳️ |
| 8 | **🛡️ 安全通信**：§C1 Signal Protocol 论文；§C3 Briar 在两手机测试 | 🛡️ |
| 9 | **📡 Mesh 网络**：§D1 无线电概念；§D2 买 LILYGO 节点跑 Meshtastic | 📡 |
| 10 | **📡/👁️ ESP32 基础**：§D3 烧固件；§D4 写最简 WiFi 扫描程序 | 📡+👁️ |
| 11 | **👁️ 硬件进阶**：§D5 FFT；§D6 RF 检测；准备一个自己的 OUI-SPY/ Flock-You 微型反监控设备 | 👁️ |
| 12 | **🆔 ZK 与匿名参与**：§E1 哈希；§E2 Ed25519；§E3 一次 zk-SNARK Hello World | 🆔 |

第 13 周及以后：跑道深入自定义的项目；遇到问题随时回查本路线图对应章节。

## 选课（按威胁场景）

| 你想做什么 | 必学章节 |
|----------|-----------|
| 批判性思维游戏 | §A3、§A4、§F1-§F2 |
| 离线公共信息包 | §A3 PWA + §D9 Kiwix + §E1 哈希 |
| 反审查分发站 | §B1 + §B4 + §B6 + §B9 |
| 安全通信工具本地化 fork | §A1 + §A2 + §C1 + §C3 + §C4 |
| LoRa Mesh 全国部署 | §D1 + §D2 + §A1（AES） |
| 可穿戴反监控硬件 | §D1 + §D3 + §D4 + §D10 |
| ZK 匿名投票 | §A1 + §E1 + §E2 + §E3 + §E4 |
| AI 匿名人格平台 | §F1 + §F4 + §B4 + §B5 |
| 敏感爆料流程 | §B1 + §B7 + §E1 + §E2 |
| 断网灾后通信 | §D2 + §D9 + §C3 + §C5 |
| 民用合规无人机测绘 | §G1-§G5 |

## 风险与边界（不可越线）

以下原则**任何时候都不可破**：

1. **不可用于攻击/锁定目标/武器化**——所有项目坚持"检测/防御/隐私保护"定位。
2. **不可凭 vibe code 实现承载人身安全的密码学层**——必须移植经审计的开源代码（Briar、Signal、Tor、AMOS）。
3. **不可做规避正当航空监管的无人机设计**——遵守 Remote ID、Geofence、空域法规。
4. **不可宣传任何工具为"绝对安全""不可追踪"**——内置"已知局限"必须放在首页。
5. **不可默认收集用户身份**——所有工具遵循"最小收集"原则。
6. **不可上传原始材料到 AI API**——除非用户明确同意。
7. **不可在缺乏本地法律评估的情况下部署**——风险评估需咨询当地律师/数字安全组织。
8. **不可绕过国家航空监管/出口管制** —— USML Category VIII 等管制须咨询法律顾问。

---

# 附录：术语速查

| 术语 | 浅解释 | 出现场景 |
|------|--------|---------|
| vibe coding | 用 LLM 描述意图生成代码，看-说-运行-复制粘贴，不深究每一行 | 🧱 §A4 |
| Liberation Technology | 扩展政治经济社会自由的信息通信技术 | 🧭+配套调研报告 §1.3 |
| Ed25519 | 现代椭圆曲线签名算法，密钥小、速度快、安全裕度高 | 🧱 §A1, 🆔 §E2 |
| ML-KEM-768 | NIST 后量子密钥封装机制 | 🧱 §A1, 🛡️ §C2 |
| TLS 1.3 | 最现代的传输层加密协议 | 🧱 §A2.1, 🕳️ §B2 |
| uTLS Chrome 指纹 | 让代理客户端的 TLS 握手与真实 Chrome 一致 | 🕳️ §B2 |
| DNS tunnel | 把数据编码进 DNS 查询，借 DNS 几乎不可被整体封锁 | 🕳️ §B3 |
| Nostr | 基于密钥对身份的去中心化事件协议 | 🕳️ §B4 |
| Lightning Network | 比特币二层即时支付网络 | 🕳️ §B5, 🆔 §E6 |
| IPFS/CID | 内容寻址、哈希即地址 | 🕳️ §B6 |
| .onion | Tor 网络内的服务地址，无公网 IP | 🕳️ §B7 |
| Signal Protocol | E2EE + 前向保密的现代通信协议 | 🛡️ §C1 |
| Briar | 去中心化、断网可用的加密通信 | 🛡️ §C3 |
| BLE | 低功耗蓝牙，短距离广播介质 | 🛡️ §C4 |
| LoRa | 长距离低功耗无线技术，CSS 调制 | 📡 §D1 |
| Meshtastic | 基于 LoRa 的开源 mesh 通信平台 | 📡 §D2 |
| ESP32 | 乐鑫的双核 WiFi+BLE 微控制器 | 📡 §D3 |
| Promiscuous mode | 网卡接收所有包，不只是发给自己的 | 👁️ §D4 |
| FFT | 把时域信号转换到频域的算法 | 👁️ §D5 |
| CV Dazzle | 对抗性化妆，破坏人脸关键点检测 | 👁️ §D10 |
| IMSI Catcher | 伪基站，截获手机 IMSI/通话 | 👁️ §D11 |
| VCSEL / SPAD | 激光发射器 / 单光子探测器 | 👁️ §D7 |
| Reproducible Builds | 任何人都能独立验证的二进制构建过程 | 📡 §D8 |
| ZIM / Kiwix | 离线内容包格式 / 阅读器 | 📡 §D9 |
| WITNESS Video as Evidence | 公民记者证据拍摄守则 | 🆔 §E1 |
| zk-SNARK | 简短非交互零知识证明 | 🆔 §E3 |
| Solidity / Stylus | 链上合约主流语言 | 🆔 §E4 |
| Monero / Ring CT | 隐私币 / 隐藏交易的环签名技术 | 🆔 §E5 |
| Cashu | Chaumian ecash，盲签名电子现金 | 🆔 §E6 |
| XLM-RoBERTa | 多语言 BERT 系预训练模型 | 🤖 §F3 |
| PX4 / ArduPilot | 开源无人机飞控 | 🛩️ §G1 |
| SITL | 软件在环仿真，无硬件飞 | 🛩️ §G1 |
| Geofence / Remote ID | 地理围栏 / 无人机广播身份要求 | 🛩️ §G2 |

---

# 附录：开放精神劳动参与路径

学完这条路线后，如何把自己的技能回馈给生态？

**直接贡献代码**

| 生态 | 贡献方向 | 现状 |
|------|---------|------|
| Tor Project | Snowflake 易部署工具、浏览器插件中文本地化 | Web3 众筹二次方资助 |
| Briar | 各语言本地化 iOS/Android fork | 主要在 GitLab |
| Meshtastic | 中文区域频段合规研究、太阳能节点设计 | 全球社区活跃 |
| Nostr | 中继简单实现、客户端 UI 翻译 | 数百项目利于 fork |
| OONI | 中国特定审查测试追加 | OTF 资助下的开放项目 |
| Reproducible Builds | 中文社区工具链校验 | Debian 系生态 |
| CensorshipDetector / circumvention-corpus | 复现实验、扩展到其他语言 | Hugging Face 开源 |

**写教育与本地化材料**

- 媒介素养游戏本地化（按你社区的宣传话术修改 Verify-It 或 OnLit 案例库）
- WITNESS 与 EFF Surveillance Self-Defense 翻成你语言——但要小心"翻译本身是政治行为"
- 用 vibe coding 字 argparse 一份本地化的"识别假新闻"案例库（人工每条审核）

**做资金/基础设施**

- 跑一个 Nostr 中继（成本：一台 VPS 5 美元/月）
- 跑一个 Snowflake 代理（成本：浏览器几小时电量）
- 跑一个 Meshtastic 中继节点（成本：$35 节点 + 太阳能板）
- 接受 Zaps 支持你欣赏的 Nostr 作者——用 §B5 Lightning

**支持 HRF / OTF / Access Now 的资助项目**

- 关注 HRF AI for Individual Rights 后续公告
- 去 opentech.fund 看开放资助申请主题
- 如自身有危机应急，可联系 Access Now Helpline（见配套调研报告 §2.4）

---

# 最后

学习每一项技术前，先问自己三个问题：

1. **我的对手能力多大？**——这决定我做哪一层防御
2. **使用者的承受能力多大？**——这决定我设计多简单的 UX
3. **如果这个工具被反向武器化，会怎样？**——这是 Diamond 双向性原则对本人的拷问

学习技术不是终点。每学完一个知识点，试着把它翻译成你自己社区语言的一个简单中文教程（甚至只是一篇 Markdown！）——你就已经在做解放技术工作了。

---

**文档元信息：**
- 编写日期：2026-07-15（按场景结构重构）
- 原始版本：2026-07-14（Track A-G 线性结构）
- 配套文档：[`awesome-liberation-tech.md`](./awesome-liberation-tech.md)、`极权语境下的Vibe_Coding解放技术调研报告.md`、`公民技术与解放技术_文献阅读报告.md`
- 字数：约 26000 中文字
- 学习训练：从威胁建模到能动手实践的循序渐进路线