以"威胁模型 × 资源类型"二维组织，而非简单的工具类型分类。解放技术的真实使用场景是"我要在 X 威胁下做 Y 事"——比如"在深度审查下发布长文"、"在监控硬件遍布的街头行动"、"在断网 + 断电的灾后"。

骨架建议如下
│
├─ 🧭 起步与威胁建模 (Getting Started & Threat Modeling)
│    ├─ 威胁建模框架 (EFF SSD, Tactical Tech Holistic Security, Access Now)
│    └─ 学习路径 (路线图 )
│
├─ 🧱 基础知识地基 (Foundations - 对应 Track A)
│    ├─ 密码学 (Cryptography) - AES/ECDH/Ed25519/PQC
│    ├─ 网络与协议 (Networking) - TCP/IP/TLS/DNS/DPI
│    ├─ Web 与离线优先 (Offline-first Web)
│    └─ AI/ML 基础
│
├─ 🕳️ 突破审查与匿名访问 (Circumvention - Track B)
│    ├─ Tor + Pluggable Transports (Snowflake/obfs4/meek/WebTunnel)
│    ├─ 代理协议 (VLESS+Reality/uTLS/Shadowsocks/Hysteria2)
│    ├─ DNS 隧道 (DNSTT)
│    ├─ 隐写与隐蔽通道 (OSHI 模型 6 通道)
│    └─ 测量与监测 (OONI, ICLab, OpenNet)
│
├─ 🛡️ 安全通信 (Secure Communication - Track C)
│    ├─ 端到端加密协议 (Signal Protocol, MLS, PGP)
│    ├─ 后量子密码 (ML-KEM/ML-DSA)
│    ├─ 去中心化 mesh 通信 (Briar, Bitchat, MeshCipher)
│    ├─ BLE Mesh 与短距
│    └─ 延迟容忍网络 (DTN/Sneakernet)
│
├─ 📡 自主权基础设施 (Sovereign Infrastructure - Track D 前半)
│    ├─ 自托管 (Self-hosted: email/file/social)
│    ├─ 无线电基础与 LoRa Mesh (Meshtastic)
│    ├─ ESP32 硬件平台
│    └─ 离线内容分发 (Kiwix/Sneakernet/ZIM)
│
├─ 👁️ 反监控与对抗硬件 (Counter-Surveillance - Track D 后半)
│    ├─ ALPR/车牌摄像头检测 (Flock-You, OUI-SPY)
│    ├─ 声学无人机检测 (Batear)
│    ├─ RF 无人机检测 (SkySweep32, SkyShield)
│    ├─ 光学检测 (PhotonShield, Project Argus)
│    ├─ 反人脸识别 / 反生物识别
│    └─ 反 IMSI Catcher (Tactix/cytw)
│
├─ 🆔 证据、身份与匿名参与 (Evidence & Identity - Track E)
│    ├─ 证据完整性 (WITNESS, Amnesty Evidence Lab, exiftool)
│    ├─ 密码学签名 (minisign, age, libsodium, bennu 任务包)
│    ├─ 零知识证明 (snarkjs, circom, zkhack, Jomhoor)
│    ├─ 链上身份与匿名投票 (Rarimo, Reclaim Protocol)
│    └─ 隐私币与离网经济 (Monero, Lightning, Cashu, Anonomi)
│
├─ 🤖 AI 抵抗技术 (AI Resistance - Track F)
│    ├─ 本地 LLM 部署 (Ollama, llama.cpp, LM Studio, MLX)
│    ├─ 反审查微调 (Mistral-7B-CensorBypass, Unsloth)
│    ├─ 审查检测 (CensorshipDetector, XLM-RoBERTa)
│    └─ AI 人格匿名发声 (Zuka)
│
├─ 🛩️ 无人机与空间自主 (Drones & Spatial - Track G)
│    ├─ 开源飞控 (PX4, ArduPilot)
│    ├─ 仿真 (Gazebo, AirSim, SITL)
│    ├─ 摄影测量 (OpenDroneMap)
│    └─ 无人机取证 (FIRA)
│
├─ 📚 培训与课程 (Training & Curricula)
│    ├─ 批判性思维与媒介素养 (IREX Learn to Discern, Facing History)
│    ├─ 数字安全训练 (EFF SSD, Access Now Helpline, Tactical Tech)
│    ├─ 心理韧性与日常抵抗 (Scott, Dornschneider, Frankl)
│
├─ 📜 政策、法律与倡导 (Policy & Advocacy)
│    ├─ 数字权利组织 (EFF, Access Now, Front Line Defenders)
│    ├─ 法律资源 (逐辖区列举, 不构成法律意见)
│    └─ 国际标准 (UNESCO AI Framework, EU AI Act)
│
└─ 🔬 研究与测量 (Research & Measurement)
     ├─ 审查测量 (OONI, ICLab, Citizen Lab)
     ├─ 隐私研究 (USENIX Security, PoPETs)

每一个子项需要补充说明为什么需要学习它