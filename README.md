# 3090568928-hub

> 专注离线优先、低依赖的桌面效率工具、商业图像处理算法与 AI 工程基础设施。

---

### 商业图像与电商工作流

| 项目 | 简介 | 状态 |
| :--- | :--- | :---: |
| [**光学去摩尔纹与去紫边** · `OpticalClean`](https://github.com/3090568928-hub/OpticalClean) | 基于 2D FFT 自适应陷波的织物摩尔纹抑制、紫边消除与抗光晕放大 | [![CI](https://github.com/3090568928-hub/OpticalClean/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/OpticalClean/actions/workflows/ci.yml) |
| [**服装造型分类与参考图配对** · `ApparelMatcher`](https://github.com/3090568928-hub/ApparelMatcher) | 纯本地零显存六类服装造型识别、参考图干净度评分与离线交互画册导出 | [![CI](https://github.com/3090568928-hub/ApparelMatcher/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/ApparelMatcher/actions/workflows/ci.yml) |
| [**商拍纯数学修图套件** · `PhotoSpecKit`](https://github.com/3090568928-hub/PhotoSpecKit) | CIE Lab 纹理保真多色换色、200% 细节拼版、组图色温拉齐与多平台规格导出 | [![CI](https://github.com/3090568928-hub/PhotoSpecKit/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/PhotoSpecKit/actions/workflows/ci.yml) |
| [**离线商拍媒体批处理** · `MediaKit`](https://github.com/3090568928-hub/MediaKit) | 无损剥离 EXIF/GPS（保留 ICC 色彩配置）、长图自动切片、定体积压缩与视觉差异对比 | [![CI](https://github.com/3090568928-hub/MediaKit/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/MediaKit/actions/workflows/ci.yml) |
| [**电商文案合规与视觉质检** · `EcomAudit`](https://github.com/3090568928-hub/EcomAudit) | 广告法规则审稿（含水洗标豁免）与六维主图质量客观评分 | [![CI](https://github.com/3090568928-hub/EcomAudit/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/EcomAudit/actions/workflows/ci.yml) |
| [**离线表格与数据对账** · `DataForge`](https://github.com/3090568928-hub/DataForge) | 零外部依赖读写 XLSX/CSV/JSON、主键语义比对、去重与防乱码导出 | [![CI](https://github.com/3090568928-hub/DataForge/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/DataForge/actions/workflows/ci.yml) |

### AI 工程与可观测性

| 项目 | 简介 | 状态 |
| :--- | :--- | :---: |
| [**工程协作命令行工具集** · `AgentKit`](https://github.com/3090568928-hub/AgentKit) | 20 项纯 Python 标准库工具：十项交付门禁、符号定位、原子回滚、接口鉴权矩阵与多编码脱敏 | [![CI](https://github.com/3090568928-hub/AgentKit/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/AgentKit/actions/workflows/ci.yml) |
| [**多引擎 AI 用量看板** · `AITokenMonitor`](https://github.com/3090568928-hub/AITokenMonitor) | 跨客户端 Token 消耗、Prompt 缓存命中率与配额重置倒计时离线统计 | [![CI](https://github.com/3090568928-hub/AITokenMonitor/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/AITokenMonitor/actions/workflows/ci.yml) |
| [**本地模型缓存与压缩网关** · `PromptCacheGW`](https://github.com/3090568928-hub/PromptCacheGW) | OpenAI / Anthropic 兼容回环缓存、高噪输出熵压缩与前缀断链诊断 | [![CI](https://github.com/3090568928-hub/PromptCacheGW/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/PromptCacheGW/actions/workflows/ci.yml) |
| [**多源日志诊断分析器** · `LogSurgeon`](https://github.com/3090568928-hub/LogSurgeon) | 跨文件时间轴对齐、异常堆栈折叠与突发根因聚类，输出离线 HTML 诊断报告 | [![CI](https://github.com/3090568928-hub/LogSurgeon/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/LogSurgeon/actions/workflows/ci.yml) |
| [**Agent 因果轨迹诊断器** · `AgentInspect`](https://github.com/3090568928-hub/AgentInspect) | 会话轨迹只读审计，定位重试死循环、缓存断崖、静默卡顿与上下文膨胀 | [![CI](https://github.com/3090568928-hub/AgentInspect/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/AgentInspect/actions/workflows/ci.yml) |
| [**本地服务红线压测与混沌测试** · `ChaosBench`](https://github.com/3090568928-hub/ChaosBench) | 内置 43 端口安全围栏的 Keep-Alive P99 压测与 8 路畸形协议模糊测试 | [![CI](https://github.com/3090568928-hub/ChaosBench/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/ChaosBench/actions/workflows/ci.yml) |

### 桌面系统、音频与网络

| 项目 | 简介 | 状态 |
| :--- | :--- | :---: |
| [**Windows 分应用代理控制台** · `PerAppProxy`](https://github.com/3090568928-hub/PerAppProxy) | 四模式互斥分流（分应用 / 全域 TUN / 游戏·保AI / 零驱动纯净）、双网卡自动容灾、分级自愈看门狗与 Web 控制台（v2.5.0） | [![CI](https://github.com/3090568928-hub/PerAppProxy/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/PerAppProxy/actions/workflows/ci.yml) |
| [**多音箱混音与 Fluent 音量条** · `MultiSpeakerMixer`](https://github.com/3090568928-hub/MultiSpeakerMixer) | 面向多路 USB 音箱的零延迟混音台、自定义百分比 LUT 标定与 Win11 抗锯齿浮窗 | [![CI](https://github.com/3090568928-hub/MultiSpeakerMixer/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/MultiSpeakerMixer/actions/workflows/ci.yml) |
| [**多音箱声学延时与驻波诊断** · `AcousticProbe`](https://github.com/3090568928-hub/AcousticProbe) | Farina 扫频反卷积、GCC-PHAT 亚采样延时测距与房间驻波均衡建议 | [![CI](https://github.com/3090568928-hub/AcousticProbe/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/AcousticProbe/actions/workflows/ci.yml) |
| [**局域网扫码原图直传** · `LAN-Drop`](https://github.com/3090568928-hub/LAN-Drop) | 手机与电脑免装客户端原图无损互传与双向剪贴板，内置纯标准库二维码编码 | [![CI](https://github.com/3090568928-hub/LAN-Drop/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/LAN-Drop/actions/workflows/ci.yml) |
| [**Windows 桌面自动化与控屏桥接** · `screenops`](https://github.com/3090568928-hub/screenops) | 零依赖坐标网格截屏与前景守卫批处理、后台低打扰输入 HTTP UIA 桥、隐私打码与无焦语音控屏套件（v1.5.0） | [![CI](https://github.com/3090568928-hub/screenops/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/screenops/actions/workflows/ci.yml) |
| [**GitHub 中文增强扩展** · `github-`](https://github.com/3090568928-hub/github-) | 零登录、零 API Key 的 Edge / Chrome 扩展，提供界面汉化与 README 双语对照 | [![CI](https://github.com/3090568928-hub/github-/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/github-/actions/workflows/ci.yml) |
| [**Windows 原子多窗布局引擎** · `WinLayout`](https://github.com/3090568928-hub/WinLayout) | 基于 `DeferWindowPos` 的非置顶窗口快照、切屏自愈与四种平铺布局 | [![CI](https://github.com/3090568928-hub/WinLayout/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/WinLayout/actions/workflows/ci.yml) |
| [**本机端口与持久化安全哨兵** · `NetSentinel`](https://github.com/3090568928-hub/NetSentinel) | 监听端口、异常外连、计划任务与自启动项只读基线比对与漂移审计 | [![CI](https://github.com/3090568928-hub/NetSentinel/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/NetSentinel/actions/workflows/ci.yml) |

### 极速检索、存储与架构分析

| 项目 | 简介 | 状态 |
| :--- | :--- | :---: |
| [**本地文档与以图搜图引擎** · `LocalFinder`](https://github.com/3090568928-hub/LocalFinder) | 离线全文检索（XLSX / DOCX / PPTX / Markdown）与感知哈希以图搜图控制台 | [![CI](https://github.com/3090568928-hub/LocalFinder/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/LocalFinder/actions/workflows/ci.yml) |
| [**离线中英混合检索引擎** · `HybridSearch`](https://github.com/3090568928-hub/HybridSearch) | 256 维 Int8 对称量化向量结合 BM25 与 RRF 倒数排名融合，纯 NumPy 毫秒召回 | [![CI](https://github.com/3090568928-hub/HybridSearch/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/HybridSearch/actions/workflows/ci.yml) |
| [**内容定义分块增量同步** · `FastCDCSync`](https://github.com/3090568928-hub/FastCDCSync) | 纯标准库 Gear64 FastCDC 与 HMAC-SHA256 签名恢复，头部插字节仍节省 98% 流量 | [![CI](https://github.com/3090568928-hub/FastCDCSync/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/FastCDCSync/actions/workflows/ci.yml) |
| [**显卡显存实时编排器** · `VramOrchestrator`](https://github.com/3090568928-hub/VramOrchestrator) | 原生 NVML 毫秒级显存遥测（比 `nvidia-smi` 快 140 倍）与防爆显存排程 | [![CI](https://github.com/3090568928-hub/VramOrchestrator/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/VramOrchestrator/actions/workflows/ci.yml) |
| [**SQLite 只读健康体检仪** · `SQLiteDoctor`](https://github.com/3090568928-hub/SQLiteDoctor) | 强制只读 B-Tree 碎片、WAL 膨胀、全表扫描诊断与沙盒 VACUUM 演练 | [![CI](https://github.com/3090568928-hub/SQLiteDoctor/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/SQLiteDoctor/actions/workflows/ci.yml) |
| [**磁盘空间透视与精确去重** · `DiskLens`](https://github.com/3090568928-hub/DiskLens) | 只读交互式矩形树图分析与三段式 SHA-256 零误判重复文件扫描 | [![CI](https://github.com/3090568928-hub/DiskLens/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/DiskLens/actions/workflows/ci.yml) |
| [**离线代码架构图谱器** · `ArchifyLocal`](https://github.com/3090568928-hub/ArchifyLocal) | AST 导入拓扑解析、Tarjan 循环依赖检测与交互式 SVG / Mermaid 导出 | [![CI](https://github.com/3090568928-hub/ArchifyLocal/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/ArchifyLocal/actions/workflows/ci.yml) |
| [**书签清洗与双链笔记库** · `ClipVault`](https://github.com/3090568928-hub/ClipVault) | 浏览器书签追踪参数剥离、去重、Markdown 双向链接图谱与中英全文检索 | [![CI](https://github.com/3090568928-hub/ClipVault/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/ClipVault/actions/workflows/ci.yml) |
| [**NTFS 日志与零拷贝搜盘引擎** · `USNRadar`](https://github.com/3090568928-hub/USNRadar) | 原生 USN Journal 探测与 `mmap` 三元组索引，15 万文件亚毫秒检索 | [![CI](https://github.com/3090568928-hub/USNRadar/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/USNRadar/actions/workflows/ci.yml) |

---

<sub>所有公开项目均以 MIT 协议开源 · 优先基于 Python 3.12 标准库零外部依赖构建 · 通过 Windows 与 Linux 双平台自动化测试。</sub>

<details>
<summary>English</summary>

Offline-first, minimal-dependency engineering utilities across commercial imaging, AI coding infrastructure, Windows desktop UX, and local search/storage systems. Every public repository is MIT-licensed, built primarily on the Python 3.12 standard library, and verified across Windows and Linux via GitHub Actions.

</details>
