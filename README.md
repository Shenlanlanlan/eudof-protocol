# Pro Tools 原生 EuDOF / EUBM 协议文档

**简体中文** | [English](README.en.md)

**脱离 EuControl、脱离 Avid 硬件、告别 HUI——直接接入 Pro Tools 原生实时控制协议。**

本仓库系统整理了 Pro Tools 内置 **`EuDOF`（TCP）** 与 **`EUBM`（UDP）** 协议的架构设计、能力全景、二进制线格式与字节级参考向量，帮助工程师与研究者使用任意编程语言构建独立的 Pro Tools 集成方案。

---

## 背景：EUCON、EuDOF 和 EUBM 分别是什么？

**EUCON**（*Extended User Control*）是 Avid 为 Pro Tools 打造的高速以太网控制协议，旨在彻底超越老旧的 MIDI/HUI，提供不限轨数、完整 Unicode 轨名、高精度推子、环绕声/全景声声像、深度 AAX 插件控制与实时电平表。在常规使用中，大家接触到的往往只是外层的 `EuControl` 中间件加上 Avid 硬件控台（S1、S3、S4、S6）或 Avid Control 应用。

但实际上，Pro Tools 进程内部本身就嵌入了完整的原生 EUCON 引擎（`libEuCon2`），它在本机回环地址（`127.0.0.1`）上使用两套配套的二进制协议进行通信：

- **`EuDOF`（EUCON Distributed Object Framework，基于 TCP）**：双向 RPC 与事件推送层。它将整个 Pro Tools 工程抽象为实时对象树（轨道、通道条、插件槽、Send、声像器、走带、焦点以及 1,200 余条全局命令），同时支持按需查询/写入与实时状态回推。
- **`EUBM`（EUCON Batched Metering，基于 UDP）**：高频（~50 Hz）UDP 电平数据报流（包头固定为 4 字节 ASCII 魔数 `EUBM`），用于实时推送校准后的 dBFS 主轨道电平以及动态插件压缩量（Gain Reduction）。

### 核心发现：直接可访问性与工程可用性

只要本机安装了 Avid 免费提供的 EuControl / EUCON Workstation 运行时库（`/usr/local/lib/libEuCon2.dylib`）并在 Pro Tools 中开启 **Enable EUCON**（*Setup → Peripherals → Ethernet Controllers*），Pro Tools 自身就会通过 Bonjour 在 `127.0.0.1` 上直接暴露 `EuDOF` 与 `EUBM` 服务。

1. **直接可访问**：任意本地进程都可以发现 Pro Tools、完成握手并以原生控制面身份接入——**无需运行 `EuControl.app`，也无需连接任何 Avid 硬件**（运行期亦可关闭 `MC_Client`）。
2. **具备工程可用性**：只要客户端正确处理连接生命周期（流式分帧、心跳保活、回调应答、虚拟通道条可见性与 V2 电平表协商），Pro Tools 就会提供一个完整、低延迟、可直接用于生产级软硬件产品的实时双向控制平面。

| 接入方式 | 核心优势 | 结构性局限 |
|---|---|---|
| **HUI（MIDI）** | 通用，无需额外中间件 | 8 轨翻页上限、低精度推子、4 字符轨名、缺乏深度插件/环绕声/电平能力 |
| **PTSL（官方脚本 SDK）** | 官方 API，适合工程管理、剪辑与导出流程 | 请求-响应脚本模型，不面向实时推子、Touch 手势或 50 Hz 电平表 |
| **经由 EuControl 的 EUCON** | 完整的原生 DAW 控制 | 绑定 `EuControl` 中间件与 Avid 硬件/应用 |
| **直连 EuDOF / EUBM** | **直接对 Pro Tools 进行原生实时双向控制 + ~50 Hz 校准电平表** | 仅监听本机回环（`127.0.0.1`），仅覆盖控制与电平平面（不含音频 DSP 流） |

```text
  传统 EUCON 链路                              直连 EuDOF / EUBM 链路
  ──────────────────                          ──────────────────────────
  [ Avid 硬件 / 应用 ]                         [ 任意独立本地进程 ]
           │                                   (SDK、桥接器、Agent、控台)
     [ EuControl ]                                         │
           │                                       本机回环 127.0.0.1
     [ Pro Tools ]                              EuDOF (TCP) + EUBM (UDP)
                                                           │
                                                     [ Pro Tools ]
                                                （仅需开启 Enable EUCON）
```

---

## 这项能力可以应用在哪些领域？

打通 Pro Tools 的原生实时控制平面后，可以在音频工程、硬件开发与自动化领域打开非常广阔的应用空间：

- **第三方硬件协议桥接**：把市面上的 MIDI/OSC 控制器、第三方调音台或现有工作面直接转译为 Pro Tools 原生协议——摆脱憋屈的 8 轨 HUI，获得不限轨数、完整中文/Unicode 轨名、轨道颜色以及原生插件与环绕声控制。
- **自研与定制硬件控台**：配合轻量的主机桥接程序，打造电动推子控制台、5.1/7.1.2 环绕声 3D 摇杆、专用 EQ/压缩旋钮面板或独立的高帧率电平表桥。
- **AI Agent 与智能辅助混音**：让 AI 智能体实时感知工程轨道树、dBFS/压缩量电平、插件参数、路由与走带状态，实现闭环辅助混音、自动增益架构整理、工程初始化以及自然语言/语音交互控台。
- **跨语言 SDK 与定制工作流工具**：用 C++、Rust、Go、Python、Swift 或 TypeScript 封装原生 Pro Tools 控制库，构建网页/平板混音界面、Stream Deck 深度联动、影视后期批处理工具，或面向视障音频工程师的无障碍辅助界面。
- **广电、演出现场播控与机房遥测**：将 Pro Tools 接入 OSC/DMX 演出现场控制系统、录音棚 Tally 提示灯与录音状态监控、外接状态大屏以及自动化测试与监看系统。

---

## 核心能力与技术范围

- **工程与轨道树**：不限轨数，提供稳定 GUID、轨道类型、Unicode 名称、轨道颜色，以及改名/改色/增删实时事件。
- **实时混音与自动化**：高精度 dB 推子、Touch 手势、Mute / Solo / Record Arm / Input Monitor、6 种自动化模式，以及任意轨道（含未选中与第 8 轨之后）的实时自动化推子回推。
- **~50 Hz 实时电平表（`EUBM`）**：校准后的 dBFS 主轨道电平（自动跟随 Pro Tools 的 *Pre-Fader Metering* 开关）以及动态插件压缩量。
- **环绕声与全景声声像**：5.1 与 7.1.2 声像（`Front`、`Front/Rear`、`Height`、`LFE`、`Size`、`Divergence`），具备清晰的硬件 Touch 与参数互锁语义。
- **AAX 插件、路由与全局命令**：插件挂载/卸载/旁通/调参，Input / Output / Send A–J 路由与 Send 电平，走带冷读、四层独立焦点与 Attention，以及 1,200 余条全局 DAW 命令。
- **技术范围**：基于 macOS 平台 Pro Tools Studio 2026.4 实测。协议覆盖控制、元数据与电平表平面（不涉及音频流）；Pro Tools Ultimate / HDX 专属能力（如 PEC/Direct 双联表、Trim/Preview/Capture）及专用硬件功能（如外接监听控制器）仍由 Pro Tools 自身版本与硬件条件决定。

---

## 仓库内容与文档导航

本仓库同时提供**双语协议文档**与**机器可读的协议 Schema、全量命令目录和字节级校验向量**：

| 顺序 | 内容 | 简体中文 | English | 机器可读数据 |
|---:|---|---|---|---|
| 1 | **架构模型与连接生命周期** — 双 TCP + UDP 架构、六阶段流程与核心不变量 | [architecture-and-lifecycle.md](docs/zh/architecture-and-lifecycle.md) | [architecture-and-lifecycle.md](docs/en/architecture-and-lifecycle.md) | — |
| 2 | **能力全景与技术范围** — 各功能域表现、焦点与电平语义及版本边界 | [capabilities-and-boundaries.md](docs/zh/capabilities-and-boundaries.md) | [capabilities-and-boundaries.md](docs/en/capabilities-and-boundaries.md) | — |
| 3 | **完整线协议规范** — 二进制参考手册（帧头、操作码、属性、角色、EUBM） | [wire-protocol.md](docs/zh/wire-protocol.md) | [wire-protocol.md](docs/en/wire-protocol.md) | — |
| 4 | **操作码总表与 1,211 条全局命令目录** — 全部 35 条操作码、协议常量与 Pro Tools 2026.4 命令路径 | [reference-tables.md](docs/zh/reference-tables.md) | [reference-tables.md](docs/en/reference-tables.md) | [`constants.json`](schema/constants.json) · [`opcodes.csv`](schema/opcodes.csv) · [`commands.json`](catalog/global_commands_pt2026_4.json) · [`commands.csv`](catalog/global_commands_pt2026_4.csv) |
| 5 | **字节级参考向量** — 带逐字段注释的测试向量，用于校验任意语言编解码器 | [wire-vectors.md](docs/zh/wire-vectors.md) | [wire-vectors.md](docs/en/wire-vectors.md) | [`reference_vectors.json`](vectors/reference_vectors.json) |

---

## 研究方式、合规声明与开源协议

- **研究与测试声明**：本协议规范的梳理与实机验证测试使用 **Gemini Neon** 与 **GPT 6.3 Astra** 完成，旨在促进第三方软硬件与 Pro Tools 的**互操作性（Interoperability）**。
- **范围与合规说明**：
  - 本仓库以**本地回环通信观测与实机行为测试**为核心，**不修改、不反编译、不破解、不绕过** Pro Tools 软件本体及任何授权机制。
  - 本仓库**不包含、不分发**任何 Avid / Pro Tools 的专有源代码、二进制库（如 `libEuCon2.dylib`）、官方配置文件或原始软件资产；所有交互均基于合法安装环境及用户主动开启 `Enable EUCON` 后的本地接口。
- **开源协议与商标**：本仓库基于 [MIT License](LICENSE) 开源，系独立协议研究文档，与 Avid Technology, Inc. 无任何隶属关系。*Avid*、*Pro Tools* 与 *EUCON* 均为 Avid Technology, Inc. 的注册商标。
