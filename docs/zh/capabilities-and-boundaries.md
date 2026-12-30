# 能力全景与实际边界

[English](../en/capabilities-and-boundaries.md) | **简体中文**

本文系统梳理 Pro Tools 原生 `EuDOF` / `EUBM` 接口所开放的能力范围、独立运行时的实测表现、工程集成中必须注意的协议特性，以及受软件版本或专用硬件限制的实际边界。

> **实测基准**：基于 macOS 平台的 **Pro Tools Studio 2026.4** 验证，包含完全无 `EuControl`、无 `MC_Client`、无 Avid 硬件的多次独立冷重启测试。

---

## 1. 按功能域划分的能力总览

| 功能域 | 独立运行支持 | 核心能力 | 实际注意事项与边界 |
|---|---|---|---|
| **工程与轨道** | **完整支持** | 枚举完整轨道树（无 8 轨限制）；读取 GUID、轨道类型、Unicode 名称、轨色；实时改名/改色回调；区分隐藏与非活动轨 | 隐藏轨仍在枚举列表中；非活动轨会被移出，重新激活时句柄世代（`gen`）会递增。请始终以 GUID 而非轨道名做唯一标识。 |
| **推子与通道条** | **完整支持** | dB 推子冷读与写入（经数值表映射 `0..1023`）；50 Hz Touch 推子流；Mute、Solo、Record Arm、Input Monitor、Select；支持第 9 轨、第 25 轨及更远轨 | Mute / Solo / Select / Input Monitor 为脉冲翻转（Record Arm 则支持直接写 `0/1`）。选中指示灯支持经 `0x002F` 冷读（`role=8, prim=1`）。 |
| **自动化** | **核心完整** | 读写全部 6 种模式（Off / Read / Write / Touch / Latch / Touch-Latch）；Touch 写曲线；**任意未选中/超 8 轨的实时自动化推子回推** | 实时回推依赖先声明虚拟通道条可见性（`0x0014` + `0x006F w15=0x0B=1`）。Trim / Preview / Capture 属于 Pro Tools Ultimate 授权能力。 |
| **实时电平表（`EUBM`）** | **完整支持（主表 + GR）** | ~50 Hz UDP 校准主电平表（`p23=63`，dBFS）与动态插件压缩量表（`p23=73`，`legs[0]` dB） | 冷启动时需先协商 Meter API V4（`0x5E=4`, `0x5F=4`）。开关 *Options → Pre-Fader Metering* 时 `p23=63` 自动切换推子前/推子后。`p23=111` 为 Ultimate/HDX 专属 PEC/Direct 表（Studio 下不输出）。 |
| **环绕声与全景声声像** | **完整支持（5.1 / 7.1.2）** | 5.1 与 7.1.2 的 X/Y/Z 定位、前后解链、Center、LFE、Size、Divergence | 写入前后必须对 mode-5 真实轴句柄包裹硬件 Touch（`event_type=1`）。`Size > 0` 时 Pro Tools 会锁定三路 Divergence。Dolby Atmos 对象渲染器元数据需独立渲染器环境。 |
| **AAX 插入插件** | **核心支持** | 枚举 A–J 插槽插件；挂载与卸载；插槽 Bypass 切换；参数相对步进调节；请求开关插件窗口 | 插槽 Bypass 回调（`prim=8`）极性为 `1 = 启用/直通激活`、`0 = 旁通（Bypassed）`。窗口请求（`AttrShowPlugin=80`）不提供界面级回执。预设切换与跨页绝对值写入尚未完整映射。 |
| **路由与 Send** | **核心支持** | 按分类步进分配 Input、Output 与 Send A–J；Touch 包裹的 Send 电平控制；Send 列表回读 | Send 分配（`0x0057`）偶尔会在 Pro Tools 已生效后超时——必须干净重连后回读确认，不可盲目重试。EuDOF 不原生暴露新建底层 I/O 总线的接口。 |
| **走带与焦点** | **完整支持** | 冷读 `Play`、`Stop`、`Play/Stop` 走带灯；**四层焦点与 Attention 模型**（工程、轨道选中、控台 Attention、界面点击焦点） | 四个层级的区别详见下方第 2 节。 |
| **全局命令树** | **完整发现** | 枚举并绑定 1,200 余条 Pro Tools 菜单/走带/编辑命令（`Artist` 与 `S6` 身份下命令树完全一致） | 覆盖走带、编辑、自动化 Write Enable 通道与视图；具体写命令的副作用建议按需逐条验证。 |

---

## 2. 理解 Pro Tools 的四层独立焦点模型

集成 Pro Tools 时最容易踩的坑，是误以为只存在一个“当前焦点轨”。实际上 Pro Tools 维护了**四套完全独立的机制**：

1. **工程元数据（`0x2C390D58 : 0x000A`）**：只反映当前打开的工程名称与路径，不代表任何轨道焦点。
2. **轨道选中状态（单选与多选）**：体现在每条轨道 `role=8`（`Select`）的指示灯（`prim=1`）上，同时支持冷读（`0x002F`）与实时回调（`0x0046`），可准确反映多选状态。
3. **Attention 焦点轨（节点属性 `0x4D`）**：控台级独立聚焦，用于将某条轨道的插件/EQ/声像固定映射到控制面，**完全不影响用户的轨道选择状态**，支持独立写入、清空和冷读。
4. **Pro Tools 界面点击焦点（节点属性 `0x7F` + 处理器属性 `0x80`）**：记录用户在 Pro Tools 界面中最近点击的轨道及具体区域/槽位（如 Pan 窗口或插件槽按钮）。

---

## 3. `EUBM` 三类电平表角色辨析（`63` / `73` / `111`）

轨道处理器会暴露三个电平角色，工程中很容易混淆它们的用途：

- **`p23 = 63`（`meter_main`）**：轨道主电平表（dBFS）。**它同时承担 Pre-Fader 电平表功能**——在 Pro Tools 菜单切换 *Options → Pre-Fader Metering* 时，`p23 = 63` 的读数会立即在推子后与推子前之间切换。
- **`p23 = 73`（`meter_gr`）**：动态插件压缩量表（`legs[0]` 实时反映压缩量 dB，插件旁通后归零至 `0.0 dB`；格式字中的其余分量尚未逐一实证）。
- **`p23 = 111`（`meter_pec_direct`）**：**并非** Pre-Fader 表。经 `EuCon.bundle`（`updateBatchedPECDirMeters`）分析及实机对照证实，它是 Pro Tools Ultimate / HDX 影视后期专属的 **PEC/Direct 双联表**（第 16 位置位使通道数翻倍）。在 Pro Tools Studio 下，无论如何切换 Pre-Fader、Input Monitor 或 Record Arm，Pro Tools 都不会为该角色发送数据。

---

## 4. 技术范围与平台说明

- **控制与电平平面**：EuDOF 与 EUBM 负责 DAW 控制、状态元数据与电平读数，不涉及音频流本身（音频链路仍归属 CoreAudio / AAX / 导出）。
- **版本相关能力**：Pro Tools Ultimate / HDX 专属功能（如 PEC/Direct 双联表、Trim/Preview/Capture 自动化、Dolby Atmos 对象渲染器元数据）由当前运行的 Pro Tools 授权决定。
- **硬件生态专属功能**：EUCON 监听控制器（Talkback、Dim、Cut、音箱切换）、多工作站 KVM 焦点、Avid Control 平板页面、Surface Layouts / Soft Keys 与 Jog/Shuttle 飞梭依赖对应硬件或配套应用。
- **平台说明**：Bonjour 发现与回调注册以 macOS 为基准；底层的 TCP/UDP 二进制线协议本身与平台无关。
