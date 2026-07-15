# Awesome Liberation Technology 解放技术精选资源

> 一份精选的解放技术（Liberation Technology）资源清单：用信息通信技术扩展政治、经济与社会自由，对抗审查、监控与信息压制。
>

---

## 目录

- [什么是解放技术](#什么是解放技术)
- [🧭 起步与威胁建模](#-起步与威胁建模-getting-started--threat-modeling)
- [🧱 基础知识地基](#-基础知识地基-foundations)
- [🕳️ 突破审查与匿名访问](#️-突破审查与匿名访问-circumvention)
- [🛡️ 安全通信](#-安全通信-secure-communication)
- [📡 自主权基础设施](#-自主权基础设施-sovereign-infrastructure)
- [👁️ 反监控与对抗硬件](#️-反监控与对抗硬件-counter-surveillance)
- [🆔 证据、身份与匿名参与](#-证据身份与匿名参与-evidence--identity)
- [🤖 AI 抵抗技术](#-ai-抵抗技术-ai-resistance)
- [🛩️ 无人机与空间自主](#️-无人机与空间自主-drones--spatial)
- [📚 心智培训](#-心智培训)
- [📜 政策、法律与倡导](#-政策法律与倡导-policy--advocacy)
- [如何使用本清单](#如何使用本清单)
- [使用红线](#使用红线)

---

## 什么是解放技术

解放技术（Liberation Technology）一词由 Larry Diamond（2010）系统提出，指**那些能扩展公民政治、经济与社会自由的信息通信技术**。它不等于"隐私技术"——后者聚焦个人数据保护；也不等于"反审查工具"——反审查只是它的一个子集。解放技术关注的是：在权力不对称的语境下，技术如何帮助弱势一方获取信息、安全通信、组织行动、保存证据、并对抗监控与压制。

本清单以"威胁模型 × 资源类型"二维编排。解放技术的真实使用场景是"我要在 X 威胁下做 Y 事"，而非按工具类型堆砌。每个子项都说明**为什么需要学它**。

---

## 🧭 起步与威胁建模 (Getting Started & Threat Modeling)

**WHY**：任何工具都不是"绝对安全"的。威胁建模（Threat Modeling）是解放技术的第一步——先明确"对手是谁、能力多大、我能承受什么风险"，再选技术。没有威胁建模，工具选择等于盲选。

- **[EFF Surveillance Self-Defense (SSD)](https://ssd.eff.org)** — 电子前沿基金会监控自守指南，多语言。最贴近活动人士场景的威胁建模入门。
  - 仓库/官网：https://ssd.eff.org · 路线图第六节引用
- **[Tactical Tech Holistic Security](https://tacticaltech.org)** / **[Security in a Box](https://securityinabox.org)** — Front Line Defenders 出品的整体安全手册，覆盖数字/物理/心理三层。
  - 仓库/官网：https://securityinabox.org · 路线图配套
- **[Access Now Digital Security Helpline](https://www.accessnow.org/help/)** — 全球 24/7 数字安全应急响应。危机发生时先联系他们，比自行 Google 更可靠。
  - 仓库/官网：https://www.accessnow.org/help/

---

## 🧱 基础知识地基 (Foundations)

**WHY**：所有后续的高级工具（Tor、Signal、Meshtastic、ZK 投票）都建立在这一层之上。不懂 TLS 握手就无法理解 VLESS+Reality；不懂 Ed25519 就无法理解 Nostr 身份。这是"先打地基、再起高楼"的一层。对应路线图 Track A。

### 密码学 (Cryptography) — AES / ECDH / Ed25519 / PQC

**WHY**：机密性、完整性、真实性与不可抵赖性是所有安全通信的数学根基。不理解"加密保护内容、不保护元数据"，就会误以为用了 Signal 就万事大吉。

- **[Serious Cryptography](https://nostarch.com/seriouscrypto)** — Jean-Philippe Aumasson 著，业界公认最佳密码学入门书。从 AES 到后量子都有覆盖。 · 路线图 §A1
- **[CryptoHack.io](https://cryptohack.org)** — 互动式密码学练习平台，边做题边学，比只读书记得牢。
- **[age 加密工具](https://github.com/FiloSottile/age)** — modern alternative to GPG 的极简文件加密工具。学完原理后第一时间上手实践。

### 网络与协议 (Networking) — TCP/IP / TLS / DNS / DPI

**WHY**：审查设备在网络层工作。不懂 DPI 如何做模式匹配、不懂 TLS 握手各字段含义，就理解不了任何反审查工具"为什么这么设计"。

- **[Wireshark](https://www.wireshark.org)** — 网络抓包分析事实标准。配合路线图 §A2 抓一次 HTTPS 全过程，胜读十本书。
- **[OONI Probe](https://github.com/ooni/probe)** — Open Observatory of Network Interference，测量全球网络审查。别人的审查数据比自身体感更系统。 · 路线图 §A2
- **[Cloudflare TLS 博客系列](https://blog.cloudflare.com/tag/tls/)** — TLS 与 DPI 实战讲解，业界最透明的运维侧技术博客。

### Web 与离线优先 (Offline-first Web)

**WHY**：离线工具比在线工具更可靠，因为它们不依赖审查者可关闭的网络。单文件 HTML 可经蓝牙/U 盘/onion 传播——这是规避审查的关键设计模式。

- **[MDN Web Docs](https://developer.mozilla.org)** — HTML/CSS/JS/PWA/Service Worker 权威参考。
- **[web.dev Learn PWA](https://web.dev/learn/pwa)** — Google 出品的 PWA 系列教程，Service Worker 离线缓存核心。
- **[Google Workbox](https://github.com/GoogleChrome/workbox)** — Service Worker 工具集，离线优先应用的工程化工具。

### AI/ML 基础

**WHY**：闭源模型服务方可观察所有输入输出，可被审核者施压；开源模型可在本地运行。理解训练/微调/推理的差异，才能理解为什么本地 LLM 是绕审生态骨干。

- **[Hugging Face Course](https://huggingface.co/learn)** — Transformer 和 LLM 的系统入门免费课程。 
- **[Karpathy "Let's build GPT from scratch"](https://www.youtube.com/watch?v=kCc8F8EbTuo)** — 从零构建 GPT 的 YouTube 视频，理解 Transformer 内部。
- **[llama.cpp](https://github.com/ggerganov/llama.cpp)** — 消费级硬件上跑 LLaMA/Mistral 的 C++ 推理引擎。

---

## 🕳️ 突破审查与匿名访问 (Circumvention)

**WHY**：当对手控制网络入口（封锁 IP、DNS 污染、关键词过滤、白名单制），你需要让流量"看起来像别的"。这是解放技术最经典的一层。

### Tor + Pluggable Transports (Snowflake / obfs4 / meek / WebTunnel)

**WHY**：Tor 是匿名访问的事实标准，但它本身的流量指纹会被 DPI 识别。Pluggable Transports 在 Tor 外面套伪装——Snowflake 用 WebRTC（视频通话同款协议），封锁它就得封锁大量正常 WebRTC 业务，成本极高。

- **[Tor Project](https://www.torproject.org)** — 洋葱路由匿名网络，三跳中继隐藏流量来源。
- **[Snowflake](https://gitlab.torproject.org/tpo/anti-censorship/pluggable-transports/snowflake)** — 用 WebRTC 伪装 Tor 流量的 PT，浏览器插件即可当代理，志愿者门槛极低。
- **[obfs4proxy](https://gitlab.torproject.org/tpo/anti-censorship/pluggable-transports/obfs4proxy)** — 把 Tor 流量随机化为不可识别字节流的 PT 实现。

### 代理协议 (VLESS+Reality / uTLS / Shadowsocks / Hysteria2)

**WHY**：新一代 DPI 不只看 SNI 字段，还看握手的全部指纹（扩展顺序、椭圆曲线、ALPN）。Shadowsocks 等老协议的 ClientHello 与任何真实浏览器都不像，所以被识别。uTLS + Reality 让代理握手与真实 Chrome 一模一样。

- **[XTLS/Xray-core](https://github.com/XTLS/Xray-core)** — VLESS+Reality 协议参考实现，借壳真实大网站域名伪装 TLS 握手。
- **[refraction-networking/utls](https://github.com/refraction-networking/utls)** — uTLS 库，让 Go 客户端 ClientHello 模仿 Chrome/Firefox/Safari 真实指纹。 
- **[getmeridian/meridian](https://github.com/getmeridian/meridian)** — VLESS+Reality + uTLS 一键部署工具，含 SNI 本地合理性扫描。 

### DNS 隧道 (DNSTT)

**WHY**：DNS 是几乎所有互联网应用的前置依赖（浏览器、邮件、CDN 都要 DNS），封锁 DNS 就等于断网，所以 DNS 几乎不可能被整体封锁。把数据编码进 DNS 查询，就能穿越极端白名单制审查——虽带宽极低（数十 Kbps），但仅够 SSH、IRC、小型消息，在其它一切都被丢弃时是最后通道。

- **[DNSTT 官方文档](https://dnstt.readthedocs.io)** — 把数据编码进 DNS 查询穿越审查的协议规范与实现。
- **[SamNet-dev/dnstm-setup](https://github.com/SamNet-dev/dnstm-setup)** — DNSTT 一键部署脚本，含 SlipNet/NoizDNS/VayDNS 多变种与 Xray 代理链。

### 隐写与隐蔽通道 (OSHI 模型 6 通道)

**WHY**：当 DPI 系统只允许白名单域名，普通代理流量一律被丢弃——但它不能丢弃"用户在 Google 搜索"或"网页加载 Google Analytics"。隐写术保护的不是内容，而是"有通信正在发生"这一事实本身。

- **[StegCracker](https://github.com/RickdeJager/StegCracker)** — 隐写术暴力破解工具，反过来理解隐写的脆弱性。
- **[stegoveritas](https://github.com/bannsec/stegoveritas)** — 多载体隐写检测工具，理解 LSB 与图像隐写原理。

### 测量与监测 (OONI / ICLab / OpenNet)

**WHY**：你不能对抗你无法测量的东西。审查测量数据让"我感觉被封了"变为"以下是 2026-07 在某审查环境的 DNS 注入样本"，后者可被国际组织引用。

- **[OONI Probe](https://github.com/ooni/probe)** — Open Observatory of Network Interference，全球审查测量的基础设施。
- **[ICLab](https://iclab.org)** — ICLab 跨国审查测量研究项目，学术侧。
- **[Citizen Lab](https://citizenlab.ca)** — 多伦多大学数字权利与监控研究实验室，定目标和间谍软件调查权威。

### 去中心化发布与打赏 (Nostr / IPFS / SecureDrop / OnionShare)

**WHY**：在深度审查下"发布长文 + 让读者打到钱"是解放技术最经典的使用场景。Stripe/Patreon 可被冻结，传统媒体可被关停——你需要"没有总开关"的发布层。Nostr 用密钥对即身份 + 中继去中心化，IPFS 用内容哈希即地址，SecureDrop 让爆料者匿名，OnionShare 让任意文件变成 .onion 链接。

- **[nostr-protocol/nips](https://github.com/nostr-protocol/nips)** — Nostr 实现可能性（NIP）标准规范，密钥对即身份的去中心化事件协议。 · 路线图 §B4
- **[ipfs/kubo](https://github.com/ipfs/kubo)** — IPFS 协议的 Go 参考实现（原 go-ipfs），内容寻址抗审查存储。 · 路线图 §B6
- **[freedomofpress/securedrop](https://github.com/freedomofpress/securedrop)** — 新闻机构匿名爆料系统，60+ 主流媒体部署。 · 路线图 §B7
- **[onionshare/onionshare](https://github.com/onionshare/onionshare)** — 把任意文件分享成 .onion 链接的工具，无需公网 IP。 · 路线图 §B7
- **[Lightning Zaps (NIP-57)](https://github.com/nostr-protocol/nips/blob/master/57.md)** — Nostr 中的闪电网络打赏事件，打赏直达作者钱包无中间方。 · 路线图 §B5

---

## 🛡️ 安全通信 (Secure Communication)

**WHY**：对手不只是审查者，还有"能观察你和谁通信、何时、多大消息"的元数据收集者。安全通信要解决：内容加密 + 前向/后向保密 + 断网可用。

### 端到端加密协议 (Signal Protocol / MLS / PGP)

**WHY**：Signal 的 Double Ratchet 让"一条消息密钥泄露不影响前后消息"——这是对抗设备被扣押的关键。MLS 是新一代群组协议标准。PGP 虽老但仍是 SecureDrop 与邮件加密的基建。

- **[Signal Protocol 文档](https://signal.org/docs/)** — X3DH + Double Ratchet 规范，前向/后向保密的数学证明。
- **[libsignal](https://github.com/signalapp/libsignal)** — Signal Protocol 官方客户端库，动手实现两人会话的最简入口。
- **[RFC 9420 MLS](https://www.rfc-editor.org/rfc/rfc9420)** — Messaging Layer Security 群组协议标准，新一代群组 E2EE 的 IETF 规范。
- **[Sequoia PGP](https://sequoia-pgp.org)** — Rust 写的现代 OpenPGP 实现，替代老旧 GnuPG 命令行体验；SecureDrop 与邮件加密的基建仍靠 PGP。

### 后量子密码 (ML-KEM / ML-DSA)

**WHY**：对手今天存储你的加密流量，等量子计算机成熟后回溯解密——这就是"收割现在，解密以后"（Harvest Now, Decrypt Later）。ML-KEM-768 已被 NIST 标准化为 FIPS 203。

- **[open-quantum-safe/liboqs](https://github.com/open-quantum-safe/liboqs)** — ML-KEM-768 / ML-DSA-65 参考实现。
- **[NIST PQC 标准化页面](https://csrc.nist.gov/projects/post-quantum-cryptography)** — FIPS 203/204 标准 PDF，权威规范。

### 去中心化 mesh 通信 (Briar / Bitchat / MeshCipher)

**WHY**：一次性发消息人最大的痛点。Signal 依赖中央服务器，服务器被关就停摆。Briar 在断网时通过蓝牙/WiFi/SD 卡继续通信——这是"互联网切断也能组织"的工程答案。

- **[Briar Project](https://code.briarproject.org)** — 去中心化加密通信，断网时蓝牙/WiFi/SD 卡同步，威胁模型公开。
- **[Briar Mailbox](https://code.briarproject.org/briar/briar-mailbox)** — 离线消息接收 App，缓解"双方必须同时在线"约束。
- **[bitchat](https://github.com/permissionlesstech/bitchat)** — BLE mesh 离线 + Nostr fallback，三击清空数据。
- **[MeshCipher](https://github.com/NickEvans4130/MeshCipher)** — Signal Protocol + 五传输层（relay/Tor relay/WiFi Direct/BLE mesh/P2P Tor），传输层独立于 Signal 的中央服务器。

### BLE Mesh 与短距

**WHY**：蓝牙天然是广播介质——任何 30 米内监听者都能看到包。理解这个根本局限，才能正确设计短距通信而非误以为"蓝牙很安全"。

- **[ESP-IDF BLE Mesh 文档](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-guides/esp-ble-mesh/)** — ESP32 上的 BLE Mesh 官方实现。
- **[Nordic Semiconductor BLE 教程](https://academy.nordicsemi.com)** — BLE 与 BLE Mesh 系统学习。

### 延迟容忍网络 (DTN / Sneakernet)

**WHY**：在断网或长延迟环境下，消息先存本地、等链路恢复再转发——邮递员模型而非电话模型。Briar 支持 SD 卡同步，这是物理层"延迟容忍"。

- **[Briar Mailbox](https://code.briarproject.org/briar/briar-mailbox)** — 见上方去中心化 mesh 部分重复引用，此处强调其 DTN 属性。
- **[IETF RFC 4838 Delay-Tolerant Networking](https://datatracker.ietf.org/doc/html/rfc4838)** — DTN 架构规范，Vinton Cerf 主笔。

---

## 📡 自主权基础设施 (Sovereign Infrastructure)

**WHY**：依赖 Stripe/Patreon/Google 有"被冻结/被关停"的中央风险。自主权基础设施让你能自托管邮件/社交/文件/Payment，无人能关停。

### 自托管 (Self-hosted: email / file / social)

**WHY**：跑自己的 Nostr 中继（5 美元/月 VPS）或邮件服务器，等价于在信息层拥有"不可被关停的财产"。

- **[Mailu](https://github.com/Mailu/Mailu)** — 一键自托管邮件服务栈，挑战 Gmail 与身份锁。
- **[Nextcloud](https://github.com/nextcloud/server)** — 自托管文件同步/共享/日历，替代 Google Drive。
- **[scsibug/nostr-rs-relay](https://github.com/scsibug/nostr-rs-relay)** — Rust 写的 Nostr 中继服务器，自建中继入门首选。

### 无线电基础与 LoRa Mesh (Meshtastic)

**WHY**：蜂窝/WiFi/互联网都被关时，LoRa 用 915MHz/868MHz/433MHz 频段，CSS 调制让信号在极低 SNR 下仍可解调，覆盖数公里。Meshtastic 让节点之间自动中继，无需任何运营商。

- **[Meshtastic](https://github.com/meshtastic/firmware)** — 基于 LoRa 的开源 mesh 通信平台固件，自动中继无需互联网。
- **[Meshtastic 文档](https://meshtastic.org/docs)** — 部署、频段、Channel 配置、硬件选购指南。
- **[GNU Radio](https://www.gnuradio.org)** — 开源 SDR 框架，理解 LoRa CSS 调制与 DSP 原理。

### ESP32 硬件平台

**WHY**：ESP32 集成 WiFi+BLE，单价 3 美元，可电池/太阳能数天，开源固件无厂商锁定。它是反监控硬件的事实标准——被动扫描不发射，不会被反探测。

- **[ESP-IDF Programming Guide](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/)** — 乐鑫官方 SDK 文档。
- **[Random Nerd Tutorials](https://randomnerdtutorials.com)** — ESP32 实战教程大全，入门最快。
- **[ESP32 WiFi Promiscuous Mode](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-guides/wifi.html#wi-fi-promiscuous-mode)** — 监听所有 802.11 帧的混杂模式官方文档，被动检测核心。

### 离线内容分发 (Kiwix / Sneakernet / ZIM)

**WHY**：在断网/审查环境下，把整座 Wikipedia 装进一个 ZIM 文件（几 GB），通过 U 盘/onion/蓝牙分发。这是为读不到 Wikipedia 的人"送图书馆"的工程。

- **[Kiwix](https://github.com/kiwix/kiwix-js)** — 离线阅读器，读取 ZIM 格式打包的 Wikipedia/TED/Stack Exchange 等。
- **[Kiwix 下载库](https://download.kiwix.org/zim/)** — 官方 ZIM 内容库，按语言/主题选下载。
- **[斯诺登特 Sneakernet 概念](https://en.wikipedia.org/wiki/Sneakernet)** — 物理介质传递数据的传统模型，Briar SD 卡同步即此模式。

---

## 👁️ 反监控与对抗硬件 (Counter-Surveillance)

**WHY**：当权力方在你所在的街头布满 ALPR 车牌识别、人脸识别、IMSI Catcher、无人机，"保护自己"的第一步是感知这些设备的存在。

### ALPR / 车牌摄像头检测 (Flock-You / OUI-SPY)

**WHY**：Flock Safety 等公司在全美数万街角部署了车牌照识别网络，数据流向警察部门。Flock-You 让你用 ESP32-S3 被动检测这台摄像头的存在，不发射任何信号。

- **[Flock-You](https://github.com/colonelpanichacks/flock-you)** — 被动检测 Flock Safety ALPR 车牌识别摄像头的 ESP32-S3 固件（Promiscuous WiFi Edition，XIAO ESP32-S3）。另见 [VirtuallyScott/flock-you](https://github.com/VirtuallyScott/flock-you)（多板支持、含 iOS app 与 Raven 枪声检测）。
- **[Random Nerd Tutorials ESP32 BLE](https://randomnerdtutorials.com/projects-esp32/esp32-ble-scan/)** — OUI-SPY PCB 艺术耳环原理同 BLE 扫描。

### 声学无人机检测 (Batear)

**WHY**：FPV 静默飞行无人机不发射 RF 时，RF 检测失效。但旋翼必须转动就有声学特征。Batear 用 ESP32 + MEMS 麦克风做 FFT 谐波分析，已在乌克兰电子战环境实测。

- **[Batear](https://github.com/batear-io/batear)** — ESP32-S3 + MEMS 麦克风 FFT 谐波检测静默无人机，获 Open Source Collective 非营利托管。
- **[arduinoFFT](https://github.com/kosme/arduinoFFT)** — FFT 库，ESP32 上实时频谱分析核心依赖。

### RF 无人机检测 (SkySweep32)

**WHY**：无人机控制链路在 900MHz/2.4GHz/5.8GHz 三个频段。被动 RF 接收机扫描这些频段，看 RSSI 强度变化与脉冲模式，不发射任何信号——与主动雷达不同。

- **[SkySweep32](https://github.com/bobberdolle1/SkySweep32)** — ESP32 + 多 RF 模块扫三频段（干扰模块默认未启用，编译时显式开启附法律警告）。 
- **[RTL-SDR.com 教程](https://www.rtl-sdr.com)** — 30 美元 SDR 入门，理解 RF 频谱分析的最便宜路径。

### 光学检测 (PhotonShield)

**WHY**：镜头镜片组在焦点附近形成"猫眼逆反射"——入射光沿原路返回，强度比普通表面反射高几个数量级。VCSEL + SPAD 可检测 1.5-5km 外的镜头。

- **[PhotonShield](https://github.com/nhungphuc114-droid/PhotonShield)** — VCSEL + SPAD + FPGA 检测远距无人机/车载摄像头镜头（激光实验需遵守 IEC 60825-1 Class 1 功率限制）。

### 反人脸识别 / 反生物识别

**WHY**：街头人脸识别系统是大规模监控的核心基建。反人脸识别既包括佩戴物（对抗样本图案、CV Dazzle 化妆），也包括检测摄像头的存在。

- **[CV Dazzle](https://cvdazzle.com)** — Adam Harvey 设计的计算机视觉迷惑妆容，破坏人脸检测算法的关键点。
- **[Adversarial Print Attacks 研究](https://www.evademl.org)** — 对抗样本图案系列研究，对抗商用 face recognition API。

### 反 IMSI Catcher

**WHY**：IMSI Catcher（伪基站）冒充运营商基站，强制附近手机连接并截获 IMSI、SMS、通话。活动人士集会时这是首要设备风险。检测它的存在即可避免在该区域敏感通信。

- **[SnoopSnitch](https://github.com/srlabs/snoopsnitch)** — Android 应用，检测假基站/IMSI Catcher 与补丁缺口（需 root + 仅支持 Qualcomm 基带 Android）。
- **[Cell Spy Catcher 研究综述（Citizen Lab）](https://citizenlab.ca)** — 多伦多大学对所有可见 IMSI Catcher 部署的调查报告。

---

## 🆔 证据、身份与匿名参与 (Evidence & Identity)

**WHY**：你拍了违法强拆/抗议的视频，如何让国际法庭采信？如何在不出示身份证的情况下证明"我是一个合法公民但投票选 A"？这是解放技术在"保存证据 + 参与治理"维度的应用。

### 证据完整性 (WITNESS / Amnesty Evidence Lab / exiftool)

**WHY**：文件哈希能证"未被篡改"，但不能证"内容真实"。来源链（谁拍、何时、何地）才是真实性的核心。而 EXIF 元数据本身就是证据也可能是暴露源——你拍照的 GPS 可能害到画面中的人。

- **[WITNESS Video as Evidence](https://vae.witness.org)** — 公民记者证据拍摄守则与元数据原则清单。 
- **[Amnesty Evidence Lab](https://citizenevidence.org)** — 证据核验方法论与工具，来源/时间/地点/佐证四步核验。
- **[exiftool](https://exiftool.org)** — 查看/编辑图片视频 EXIF 元数据，发现暴露隐私的字段。

### 密码学签名 (minisign / age / libsodium / bennu 任务包)

**WHY**：HTTPS 网站身份由 CA 签名证明，但政权可强迫 CA 签发假证书。"Trust-on-First-Use + 公钥指纹"模型不依赖 CA。Ed25519 密钥对 = 发布者身份——这就是 Nostr、SecureDrop、bennu 任务包的共同根基。

- **[minisign](https://github.com/jedisct1/minisign)** — 极简文件签名工具，"公钥指纹 = 身份"模型实践。
- **[libsodium](https://github.com/jedisct1/libsodium)** — Ed25519 标准实现库，现代密码学瑞士军刀。
- **[age 加密工具](https://github.com/FiloSottile/age)** — 重申（§A1 也提），证据提交前的端到端加密。

### 零知识证明 (snarkjs / circom / zkhack / Jomhoor)

**WHY**：在不暴露秘密本身的情况下证明"我知道某个秘密"——比如"我持有有效政府证件且未过期"而不透露姓名/ID。Jomhoor 用这个让伊朗公民在本地读护照芯片，链上注册匿名身份后一人一票投票，护照数据从不离开设备。

- **[iden3/snarkjs](https://github.com/iden3/snarkjs)** — Groth16/PLONK zk-SNARK JavaScript 实现，Hello World 最简入口。
- **[iden3/circom](https://github.com/iden3/circom)** — ZK 电路语言，把陈述写成算术约束。
- **[zkhack.fun](https://zkhack.fun)** — ZK 学习平台，互动题集。

### 链上身份与匿名投票 (Rarimo / Reclaim Protocol)

**WHY**：Rarimo 是 ZK 身份 Registry（部署在 ZK Rollup 层，向其他链同步根状态），用 ZK 验证链下身份后注册匿名链上身份。Reclaim Protocol 用 zkTLS 让你证明"我在某 API 上有 X 数据"却不暴露完整账户。两者合起来是"匿名参与治理"的工程栈。

- **[Rarimo](https://rarimo.org)** / **[GitHub: rarimo](https://github.com/rarimo)** / **[白皮书](https://docs.rarimo.com/files/Rarimo_whitepaper_v3.pdf)** — ZK 身份 Registry + 跨链社交协议，Jomhoor 投票底座。
- **[Jomhoor（Rarimo 生态应用）](https://docs.rarimo.com)** — 伊朗公民用 NFC 读护照本地生成 ZK 证明注册匿名身份后链上一人一票投票；护照数据不离开设备。详见 Rarimo 文档与配套调研报告。
- **[Reclaim Protocol](https://github.com/reclaimprotocol)** / **[SDK](https://github.com/reclaimprotocol/reclaim-js-sdk)** — zkTLS 证明协议，链下数据链上可信。

### 隐私币与离网经济 (Monero / Lightning / Cashu)

**WHY**：Patreon/Stripe 可被冻结。Monero 用 Ring CT 隐藏发送方/接收方/金额；Lightning 让 Nostr 作者直接收 Zaps 打赏直达钱包无中间方；Cashu 是 Chaumian ecash，连交易金额都不上链。Anonomi（路线图 §E5 描述项目，未定位公开仓库）让加密通信工具内置私密支付，每次对话生成新子地址。

- **[Monero Project](https://github.com/monero-project/monero)** — Ring CT + Stealth Address，链上看不出金额/地址。
- **[Lightning Network Daemon (LND)](https://github.com/lightningnetwork/lnd)** — 闪电网络参考实现，即时低费微额支付。
- **[Cashu (cashubt/nuts)](https://github.com/cashubtc/nuts)** — Chaumian ecash 协议规范，基于盲签名的离线电子现金，可在 Nostr 中流通。
- **[Alby](https://github.com/getAlby/nostr-wallet)** — 浏览器扩展闪电钱包，Nostr Zaps 打赏入门。

---

## 🤖 AI 抵抗技术 (AI Resistance)

**WHY**：闭源模型（GPT/Claude/Gemini）服务方可观察所有输入输出，可被政权施压审查。开源模型可在本地运行，但训练数据本身可能被污染（Common Crawl 含 326 个中国政府/官媒域名中的 325 个）。

### 本地 LLM 部署 (Ollama / llama.cpp / LM Studio / MLX)

**WHY**：你的输入不会被任何服务器接收——因为没服务器。权力方无法施压 OpenAI 关掉你的"本地 Claude"。量化（INT4）让 7B 模型在笔记本上跑。

- **[Ollama](https://github.com/ollama/ollama)** — Docker 风格本地模型管理器，`ollama run mistral` 即用。
- **[llama.cpp](https://github.com/ggerganov/llama.cpp)** — 消费级硬件上跑量化 LLM 的 C++ 推理引擎。
- **[Apple MLX](https://github.com/ml-explore/mlx)** — Apple Silicon 上的高效本地推理框架。
- **[LM Studio](https://lmstudio.ai)** — 图形化本地模型管理器，跨 Mac/Windows/Linux，适合不愿用命令行的用户。

### 反审查微调 (Mistral-7B-CensorBypass / Unsloth)

**WHY**：用一组"被屏蔽词 → 安全同义词"对微调开源模型，让它把"抗议"改写为"公共集会"，语义不变词面多样，绕过关键词匹配型审查。

- **[Hugging Face PEFT](https://github.com/huggingface/peft)** — 参数高效微调（LoRA/QLoRA），微调 Mistral-7B 绕审改写。
- **[Unsloth](https://github.com/unslothai/unsloth)** — 高效 LoRA 微调框架，速度比 PEFT 快数倍。
- **[Censorship Bias 论文与 CensorBypass 方法](https://corpus.lantern.io/papers/2025-ahmed-llm-censorship-bias/)** — Ahmed 2025 PoPETs 论文；Mistral-7B-CensorBypass 是其方法学示例，未单独发布模型权重，按论文 §4 复现。 

### 审查检测 (CensorshipDetector / XLM-RoBERTa)

**WHY**：同一主题在"被审版本"与"未审版本"上有语言差异。CensorshipDetector 在 587,819 篇百度百科 vs 中文维基上微调 XLM-RoBERTa，91% 准确率识别审查偏见（ legitim 数据见 [circumvention-corpus 记录](https://corpus.lantern.io/findings/2025-ahmed-llm-censorship-bias__censorship-detector-91pct-accuracy/)）。

- **[CensorshipDetector 模型](https://huggingface.co/mohamedah/censorship_detector)** — Ahmed 2025 论文配套发布的微调 XLM-RoBERTa 分类器（0-1 审查分），可直接下载推理。 · 路线图 §F3
- **[Baidu Baike 数据集](https://huggingface.co/datasets/mohamedah/baidu_baike)** — 同作者发布的 58 万百度百科文章数据集，用于复现微调。
- **[xlm-roberta-base](https://huggingface.co/FacebookAI/xlm-roberta-base)** — 100+ 语言的多语言 BERT 预训练模型，微调做审查检测的基础。 · 路线图 §F3
- **[Hugging Face Transformers](https://github.com/huggingface/transformers)** — `Trainer` API 微调 XLM-RoBERTa 做中文文本分类。 · 路线图 §F3

### AI 人格匿名发声 (Zuka)

**WHY**：为活动人士生成多个独立 AI 人格，每人格有独立 Nostr 密钥、头像、声音与 Lightning 钱包，永不触碰运营者账户。HITL（人在回路）需注入自然错误以防被识别为非真人。

- **[Zuka PWA](https://github.com/zuka-org/zuka-pwa)** — HRF 资助的 AI 人格匿名发声平台，NIP-44 加密人格配置。
- **bennu 任务包模型**（路线图 §E2 / §G1 提及，未定位公开仓库）— PX4 + ROS2 + OpenDroneMap 的 7 寸测绘无人机，把"影像+GPS+时间戳+元数据+ Ed25519 签名"打包成单一可验证文件；可作为"任务包 = 密码学签名证据单元"设计范式的参考。

---

## 🛩️ 无人机与空间自主 (Drones & Spatial)

**WHY**：航拍测绘让社区自验证"哪里被拆了、哪条路被堵了、哪片林地没了"。飞控高速度运动映射到电机/舵机的实时控制，先在 SITL 仿真中跑通再上真机——这是"不可越线"的安全实践。

### 开源飞控 (PX4 / ArduPilot)

- **[PX4-Autopilot](https://github.com/PX4/PX4-Autopilot)** — 开源飞控，支持 SITL 仿真先行。
- **[ArduPilot](https://github.com/ArduPilot/ardupilot)** — 另一主流开源飞控，文档丰富。
- **[QGroundControl](https://github.com/mavlink/qgroundcontrol)** — 跨平台地面站，连 SITL 或真实飞控板。

### 仿真 (Gazebo / AirSim / SITL)

**WHY**：先在软件中"飞"无人机，验证代码逻辑无误后再上真机——这是不可越线的安全实践。bennu 全流程先在仿真中跑通。

- **[PX4 SITL + Gazebo 文档](https://docs.px4.io/main/en/sim_gazebo_gz/)** — 纯软件"飞"无人机，验证逻辑后再上真机。
- **[microsoft/AirSim](https://github.com/microsoft/AirSim)** — 微软出品的物理仿真平台，PX4 社区维护接入（注意已 archive）。

### 摄影测量 (OpenDroneMap)

**WHY**：从一组航拍照片重建正射影像/点云/3D 模型。bennu 把航拍变成测绘成果就是靠它。

- **[OpenDroneMap](https://github.com/OpenDroneMap/ODM)** — 从航拍照片重建正射影像/点云/3D 模型，bennu 测绘栈核心。

### 无人机取证 (FIRA)

**WHY**：分析无人机黑匣子数据与飞控固件，重建事故原因——这是从"无人机坏了"到"知道为什么坏"的工程步骤。

- **[FIRA](https://github.com/CyFI-Lab-Public/FIRA)** — 无人机黑匣子因果图分析框架，解读 ULog 日志。

---

## 📚 心智培训

**WHY**：技术只是解放技术的一环。社区需要批判性思维、媒介素养和心理韧性。这三层缺一不可。

### 批判性思维与媒介素养

- **[《学会提问》Asking the Right Questions](https://www.goodreads.com/book/show/240692.Asking_the_Right_Questions)** — M. Neil Browne & Stuart M. Keeley 著，批判性思维最经典入门教材。"海绵式思维 vs 淘金式思维"区分直接对应"被动接受宣传 vs 主动筛信息"，是解放技术受众对信息提问的能力底座。
- **[《思考，快与慢》Thinking, Fast and Slow](https://www.goodreads.com/book/show/11468377-thinking-fast-and-slow)** — Daniel Kahneman 著（诺贝尔经济学奖得主），系统 1 vs 系统 2 与认知偏见的奠基之作，理解"为什么人会系统性误判信息、相信假新闻"的心理学根源；与 IREX 媒介素养实操形成"心理根源 → 行为识别"闭环。
- **[IREX Learn to Discern](https://www.irex.org/learn-to-discern)** — 媒介素养教育课程，识别信息操纵与假新闻。
- **[Facing History and Ourselves](https://www.facinghistory.org)** — 从历史暴力学偏见与公民勇气的教育框架。

### 心理韧性与日常抵抗

**WHY**：解放技术的对手会针对你的心理——孤立感、疲惫、恐惧。James Scott 研究"日常抵抗"的弱者武器；Dornschneider 研究暴力 vs 非暴力策略下的时间复利；Frankl 的意义疗法提供逆境意义建构。

- **James C. Scott《Weapons of the Weak》** — 弱者的武器：日常形式的抵抗。
- **Viktor Frankl《Man's Search for Meaning》** — 集中营幸存者 psychiatrist 写的意义疗法。
- **E. Dornschneider "Violent and Nonviolent Struggle"** — 学术比较暴力与非暴力策略的长期效果。

---

## 📜 政策、法律与倡导 (Policy & Advocacy)

**WHY**：技术部署必须在当地法律框架下。同一技术在 A 国合法、在 B 国是颠覆罪。"不可在缺乏本地法律评估下部署"是不可越线。

### 数字权利组织 (EFF / Access Now / Front Line Defenders)

- **[EFF](https://www.eff.org)** — 电子前沿基金会，美国数字权利诉讼与倡导。
- **[Access Now](https://www.accessnow.org)** — 全球数字权利组织，48 国分会，与 EFF 互补覆盖全球南方。
- **[Front Line Defenders](https://www.frontlinedefenders.org)** — 爱尔兰国际人权卫士保护组织，Security in a Box 出品方。

### 法律资源 (逐辖区列举, 不构成法律意见)

**WHY**：以下皆非法律意见。部署前请咨询当地律师或数字安全组织。Access Now Helpline 可协助转介。

- **[EFF Legal Guide for Bloggers](https://www.eff.org/issues/bloggers/legal)** — 美国语境博主法律指南（非美国辖区需另查）。
- **[ Berkman Klein 互联网与社会资源](https://cyber.harvard.edu)** — 哈佛互联网法学中心，跨境数字法律研究。
- **[当地数字安全组织目录（Access Now 维护）](https://www.accessnow.org/help/)** — 危机时联系接转的地区网络。

---

## 如何使用本清单

1. **先做威胁建模**：读 🧭 起步与威胁建模，问自己"对手是谁、能力多大、我能承受什么风险"。
2. **打基础**：按 🧱 基础知识地基 选 2-3 项做动手练习（路线图对应章节的"动手练习"小节）。
3. **按威胁选栈**：
   - "深度审查下发布长文" → 🕳️ Circumvention + 🆔 证据完整性
   - "监控硬件遍布的街头行动" → 👁️ 反监控 + 🛡️ 安全通信
   - "断网 + 断电的灾后" → 📡 自主权基础设施 + 🛡️ DTN
   - "匿名参与投票" → 🆔 ZK + 链上身份
4. **每个 Track 从前 2-3 个链接开始动手**，遇到具体名词回查[路线图附录的术语速查表](./liberation-tech-roadmap.md)。
5. **不要越线**：见[使用红线](#使用红线)。
6. 学完一个知识点，试着把它翻译成你自己社区语言的一篇简单中文教程——你就已经在做解放技术工作了。

---

## 使用红线

以下原则来自学习路线图第六节，任何收录与使用都不可越过：

1. **不可用于攻击/锁定目标/武器化**——所有工具坚持"检测/防御/隐私保护"定位。
2. **不可凭 vibe code 实现承载人身安全的密码学层**——必须移植经审计的开源代码。
3. **不可做规避正当航空监管的无人机设计**——遵守 Remote ID、Geofence、空域法规。
4. **不可宣传任何工具为"绝对安全""不可追踪"**——必须内置"已知局限"。
5. **不可默认收集用户身份**——遵循"最小收集"原则。
6. **不可上传原始材料到 AI API**——除非用户明确同意。
7. **不可在缺乏本地法律评估下部署**——需咨询当地律师/数字安全组织。
8. **不可绕过国家航空监管/出口管制**——USML Category VIII 等管制须咨询法律顾问。
