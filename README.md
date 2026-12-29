# `3090568928-hub` 的开源工具箱

**一眼看懂、拿来就用 · 离线优先 · 纯标准库零依赖 · 零隐私泄漏 · 双平台 CI 全绿**

![已公开仓库](https://img.shields.io/badge/已公开仓库-13-38bdf8.svg) ![待上架](https://img.shields.io/badge/待上架-14-34d399.svg) ![Python 3.12+](https://img.shields.io/badge/Python-3.12%2B-3776AB.svg) ![MIT 协议](https://img.shields.io/badge/License-MIT-blue.svg)

## 开源生态全景导航

```mermaid
flowchart LR
    HUB["3090568928-hub (开源工具总入口)"] --> C["商业摄影与电商工具链 (商拍/合规)"]
    HUB --> A["AI Agent 工程与诊断基建 (提效/省钱)"]
    HUB --> S["系统底层、网络与桌面精修 (代理/窗口)"]
    HUB --> Q["极速检索、存储与架构可视化 (搜索/体检)"]
```

## 四大工程准则

- **纯标准库优先**：能用 Python 3.12 自带库解决的绝不乱装依赖，下载即跑。
- **零隐私泄漏门禁**：每次发版自动过 5 种编码脱敏与排毒检查，只收录公开仓。
- **离线本地优先**：只读处理本地数据，不联网上报、不强制注册云账号。
- **双平台 CI 全绿**：Windows 与 Linux 双系统自动回归测试通过后才上架。

## 已公开仓库导航（共 13 个）

### 商业摄影与电商工具链（2 个）

| 工具名称（点中文直达） | 干嘛的（大白话说明） | 状态 / 协议 |
| :--- | :--- | :--- |
| [**电商图片批量压缩与规整**](https://github.com/3090568928-hub/MediaKit) (`MediaKit`) | 电商媒体批量规整、画质压缩与元数据清洗工具集（`v1.0.0` · Pillow） | [![CI](https://github.com/3090568928-hub/MediaKit/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/MediaKit/actions/workflows/ci.yml) ![MIT](https://img.shields.io/badge/License-MIT-blue.svg) |
| [**商拍换色与细节拼版套件**](https://github.com/3090568928-hub/PhotoSpecKit) (`PhotoSpecKit`) | 纯数学零模型商拍换色、细节拼版、色温拉齐与多平台导出套件（`v1.0.0` · numpy + Pillow） | [![CI](https://github.com/3090568928-hub/PhotoSpecKit/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/PhotoSpecKit/actions/workflows/ci.yml) ![MIT](https://img.shields.io/badge/License-MIT-blue.svg) |

### AI Agent 工程与诊断基建（3 个）

| 工具名称（点中文直达） | 干嘛的（大白话说明） | 状态 / 协议 |
| :--- | :--- | :--- |
| [**AI Token 消耗与缓存监测**](https://github.com/3090568928-hub/AITokenMonitor) (`AITokenMonitor`) | 多会话 AI Token 消耗与缓存命中率监测工具（`v1.0.0` · 纯标准库） | [![CI](https://github.com/3090568928-hub/AITokenMonitor/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/AITokenMonitor/actions/workflows/ci.yml) ![MIT](https://img.shields.io/badge/License-MIT-blue.svg) |
| [**高噪日志压缩与报错提取刀**](https://github.com/3090568928-hub/LogSurgeon) (`LogSurgeon`) | 高噪日志压缩、堆栈聚类与异常时间线手术刀（`v1.0.0` · 纯标准库） | [![CI](https://github.com/3090568928-hub/LogSurgeon/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/LogSurgeon/actions/workflows/ci.yml) ![MIT](https://img.shields.io/badge/License-MIT-blue.svg) |
| [**本地 LLM 缓存与省 Token 网关**](https://github.com/3090568928-hub/PromptCacheGW) (`PromptCacheGW`) | 本地 OpenAI/Anthropic 透明缓存、熵压缩与前缀断链诊断网关（`v1.0.0` · 纯标准库） | [![CI](https://github.com/3090568928-hub/PromptCacheGW/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/PromptCacheGW/actions/workflows/ci.yml) ![MIT](https://img.shields.io/badge/License-MIT-blue.svg) |

### 系统底层、网络与桌面精修（4 个）

| 工具名称（点中文直达） | 干嘛的（大白话说明） | 状态 / 协议 |
| :--- | :--- | :--- |
| [**手机扫码原图直投电脑**](https://github.com/3090568928-hub/LAN-Drop) (`LAN-Drop`) | 零依赖局域网点对点安全快传与哈希核验工具（`v1.0.0` · 纯标准库） | [![CI](https://github.com/3090568928-hub/LAN-Drop/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/LAN-Drop/actions/workflows/ci.yml) ![MIT](https://img.shields.io/badge/License-MIT-blue.svg) |
| [**多扬声器同步混音均衡器**](https://github.com/3090568928-hub/MultiSpeakerMixer) (`MultiSpeakerMixer`) | 本地多扬声器同步混音与音量均衡工具（`v1.0.1` · Pillow） | [![CI](https://github.com/3090568928-hub/MultiSpeakerMixer/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/MultiSpeakerMixer/actions/workflows/ci.yml) ![MIT](https://img.shields.io/badge/License-MIT-blue.svg) |
| [**Windows 四模式分应用代理**](https://github.com/3090568928-hub/PerAppProxy) (`PerAppProxy`) | Windows 四模式互斥分应用代理控制器与安全运维工具（`v2.4.1` · 纯标准库） | [![CI](https://github.com/3090568928-hub/PerAppProxy/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/PerAppProxy/actions/workflows/ci.yml) |
| [**跨桌面 UI 自动化与截图网格**](https://github.com/3090568928-hub/screenops) (`screenops`) | 跨桌面 UI 自动化、编号控件操控与截图网格工具（`v1.4.1` · 纯标准库） | [![CI](https://github.com/3090568928-hub/screenops/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/screenops/actions/workflows/ci.yml) ![MIT](https://img.shields.io/badge/License-MIT-blue.svg) |

### 极速检索、存储与架构可视化（4 个）

| 工具名称（点中文直达） | 干嘛的（大白话说明） | 状态 / 协议 |
| :--- | :--- | :--- |
| [**离线交互代码架构图谱器**](https://github.com/3090568928-hub/ArchifyLocal) (`ArchifyLocal`) | AST 拓扑解析、循环依赖检测与离线交互代码架构图谱（`v1.0.0` · 纯标准库） | [![CI](https://github.com/3090568928-hub/ArchifyLocal/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/ArchifyLocal/actions/workflows/ci.yml) ![MIT](https://img.shields.io/badge/License-MIT-blue.svg) |
| [**磁盘空间透视与重复文件猎手**](https://github.com/3090568928-hub/DiskLens) (`DiskLens`) | 交互式 SVG Squarified Treemap 与三段式 SHA-256 精确去重（`v1.0.0` · 纯标准库） | [![CI](https://github.com/3090568928-hub/DiskLens/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/DiskLens/actions/workflows/ci.yml) ![MIT](https://img.shields.io/badge/License-MIT-blue.svg) |
| [**毫秒级本地文件与内容猎手**](https://github.com/3090568928-hub/LocalFinder) (`LocalFinder`) | 毫秒级本地文件索引与极速内容定位猎手（`v1.0.2` · Pillow） | [![CI](https://github.com/3090568928-hub/LocalFinder/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/LocalFinder/actions/workflows/ci.yml) ![MIT](https://img.shields.io/badge/License-MIT-blue.svg) |
| [**原生 NVML 显存编排与防爆器**](https://github.com/3090568928-hub/VramOrchestrator) (`VramOrchestrator`) | 原生 NVML 140x 极速 GPU 显存采样与防爆 OOM 分阶段排程（`v1.0.0` · 纯标准库 (ctypes)） | [![CI](https://github.com/3090568928-hub/VramOrchestrator/actions/workflows/ci.yml/badge.svg)](https://github.com/3090568928-hub/VramOrchestrator/actions/workflows/ci.yml) ![MIT](https://img.shields.io/badge/License-MIT-blue.svg) |

## 即将上架 / Ready to Ship（共 14 个）

以下公开仓库已完成本地脱敏、单测与排毒门禁，待 GitHub 建仓冷却窗口结束后礼貌上架：

| 工具名称 | 干嘛的（大白话说明） | 赛道 / 依赖 |
| :--- | :--- | :--- |
| **多音箱零误差延时标定与房间驻波诊断仪** (`AcousticProbe`) | 多音箱零误差延时标定与房间驻波诊断仪 · 扫频反卷积、亚采样测距与桌面驻波 PEQ 均衡建议（`v1.0.0`） | 系统底层、网络与桌面精修 · numpy |
| **Agent 调用轨迹审计器** (`AgentInspect`) | Agent 工具调用轨迹审计、耗时热点与异常只读诊断（`v1.0.0`） | AI Agent 工程与诊断基建 · 纯标准库 |
| **20 件自用工程神兵总控台** (`AgentKit`) | 20 件自用工程神兵统一中枢、门禁验收与意图快查库（`v1.0.0`） | AI Agent 工程与诊断基建 · 纯标准库 |
| **本地 HTTP 安全红线压测与混沌测试仪** (`ChaosBench`) | 本地 HTTP 安全红线压测与混沌模糊测试仪 · 43 端口防误打围栏、P99 吞吐与 8 路畸形包抗崩溃（`v1.0.0`） | AI Agent 工程与诊断基建 · 纯标准库 |
| **跨平台书签去噪与双链知识库** (`ClipVault`) | 跨平台书签去噪、离线双链图谱与中英文 BM25 知识库（`v1.0.0`） | 极速检索、存储与架构可视化 · 纯标准库 |
| **表格与 JSON 语义对账体检工坊** (`DataForge`) | XLSX/CSV/JSON 语义主键对账、数据体检、去重与 Excel 防乱码互转（`v1.0.0`） | 商业摄影与电商工具链 · 纯标准库 |
| **商品图尺寸与合规体检器** (`EcomAudit`) | 多平台商品图尺寸、体积与视觉合规离线核验器（`v1.0.0`） | 商业摄影与电商工具链 · Pillow + numpy |
| **内容分块增量去重同步器** (`FastCDCSync`) | 纯标准库 FastCDC 内容分块去重与增量目录同步引擎（`v1.0.0`） | 极速检索、存储与架构可视化 · 纯标准库 |
| **离线中英混合语义检索与 Int8 量化引擎** (`HybridSearch`) | 纯 NumPy 离线中英混合检索引擎 · 256 维 Int8 量化压缩、BM25 与 RRF 融合毫秒召回（`v1.0.0`） | 极速检索、存储与架构可视化 · numpy |
| **本地网络延迟与端口哨兵** (`NetSentinel`) | 本地网络延迟、抖动与端口暴露面只读哨兵（`v1.0.0`） | 系统底层、网络与桌面精修 · 纯标准库 |
| **光学去摩尔纹与去紫边引擎** (`OpticalClean`) | 纯数学光学去摩尔纹与去紫边引擎 · 2D FFT 自适应陷波抑制针织摩尔纹、去色散与抗光晕放大（`v1.0.0`） | 商业摄影与电商工具链 · Pillow + numpy |
| **SQLite 只读碎片与慢查询体检仪** (`SQLiteDoctor`) | 强制只读 SQLite 碎片、WAL 膨胀、全表扫描与沙盒瘦身体检仪（`v1.0.0`） | 极速检索、存储与架构可视化 · 纯标准库 |
| **NTFS 原生日志与零拷贝毫秒搜盘引擎** (`USNRadar`) | Windows NTFS 原生日志与零拷贝 mmap 毫秒搜盘引擎 · 免管理员探活与 15 万文件亚毫秒索引（`v1.0.0`） | 极速检索、存储与架构可视化 · 纯标准库 (ctypes) |
| **Windows 原子多窗布局与切屏自愈** (`WinLayout`) | Win32 非置顶原子多窗快照、切屏自愈与四套智能平铺引擎（`v1.0.0`） | 系统底层、网络与桌面精修 · 纯标准库 (ctypes) |

<details>
<summary>English Overview</summary>

**3090568928-hub** — Offline-first, pure Python 3.12 stdlib, zero-leak engineering tools verified on both Windows and Linux CI.

#### Commercial Photography & E-Commerce (2)
- [MediaKit](https://github.com/3090568928-hub/MediaKit) (`v1.0.0`, Pillow): Batch e-commerce image resizing, compression & metadata sanitizer
- [PhotoSpecKit](https://github.com/3090568928-hub/PhotoSpecKit) (`v1.0.0`, numpy + Pillow): Model-free recolor, detail sheet, color-match & multi-platform export pack

#### AI Agent Engineering & Diagnostics (3)
- [AITokenMonitor](https://github.com/3090568928-hub/AITokenMonitor) (`v1.0.0`, Pure Stdlib): Local AI token usage & cache-hit rate monitor
- [LogSurgeon](https://github.com/3090568928-hub/LogSurgeon) (`v1.0.0`, Pure Stdlib): High-noise log deduplicator, stack clusterer & anomaly extractor
- [PromptCacheGW](https://github.com/3090568928-hub/PromptCacheGW) (`v1.0.0`, Pure Stdlib): Local LLM cache, tool-output compressor & prefix-break diagnostics

#### Systems, Networking & Desktop (4)
- [LAN-Drop](https://github.com/3090568928-hub/LAN-Drop) (`v1.0.0`, Pure Stdlib): Zero-dep LAN peer-to-peer file drop with checksum verification
- [MultiSpeakerMixer](https://github.com/3090568928-hub/MultiSpeakerMixer) (`v1.0.1`, Pillow): Local multi-speaker audio mixer & volume balancer
- [PerAppProxy](https://github.com/3090568928-hub/PerAppProxy) (`v2.4.1`, Pure Stdlib): Four-mode mutually exclusive Windows per-app proxy controller
- [screenops](https://github.com/3090568928-hub/screenops) (`v1.4.1`, Pure Stdlib): Cross-desktop UI automation & numbered screenshot grid toolkit

#### Search, Storage & Visualization (4)
- [ArchifyLocal](https://github.com/3090568928-hub/ArchifyLocal) (`v1.0.0`, Pure Stdlib): Offline AST topology, cycle detection & interactive SVG architecture
- [DiskLens](https://github.com/3090568928-hub/DiskLens) (`v1.0.0`, Pure Stdlib): Interactive SVG Treemap analyzer & 3-stage exact duplicate hunter
- [LocalFinder](https://github.com/3090568928-hub/LocalFinder) (`v1.0.2`, Pillow): Sub-second local file indexer & instant content finder
- [VramOrchestrator](https://github.com/3090568928-hub/VramOrchestrator) (`v1.0.0`, Pure Stdlib (ctypes)): Native NVML 140x GPU VRAM monitor & OOM-safe FFD scheduler

#### Ready to Ship (14)
- `AcousticProbe` (`v1.0.0`, numpy): Offline multi-speaker sub-sample delay calibration & room-mode analyzer
- `AgentInspect` (`v1.0.0`, Pure Stdlib): Read-only Agent tool trace auditor & hotspot inspector
- `AgentKit` (`v1.0.0`, Pure Stdlib): Unified hub of 20 zero-dep engineering gates, patchers & auditors
- `ChaosBench` (`v1.0.0`, Pure Stdlib): Local HTTP load & chaos fuzz tester with 43-port safety guardrails
- `ClipVault` (`v1.0.0`, Pure Stdlib): Cross-platform bookmark denoiser, backlink graph & CJK BM25 vault
- `DataForge` (`v1.0.0`, Pure Stdlib): Pure stdlib XLSX/CSV/JSON semantic diff, profiler & safe converter
- `EcomAudit` (`v1.0.0`, Pillow + numpy): Offline e-commerce image spec & compliance auditor
- `FastCDCSync` (`v1.0.0`, Pure Stdlib): Content-defined chunking deduplication & incremental sync
- `HybridSearch` (`v1.0.0`, numpy): Pure NumPy bilingual offline hybrid search with Int8 JL vectors & RRF
- `NetSentinel` (`v1.0.0`, Pure Stdlib): Read-only local network latency & port exposure sentinel
- `OpticalClean` (`v1.0.0`, Pillow + numpy): Mathematical moire & purple-fringe removal with 2D FFT notch filter
- `SQLiteDoctor` (`v1.0.0`, Pure Stdlib): Read-only SQLite fragmentation, WAL bloat & query-plan doctor
- `USNRadar` (`v1.0.0`, Pure Stdlib (ctypes)): Windows NTFS USN journal & zero-copy mmap sub-ms file radar
- `WinLayout` (`v1.0.0`, Pure Stdlib (ctypes)): Atomic non-topmost Win32 snapshots, display-switch heal & tiling

</details>
