# 架构模型与连接生命周期

[English](../en/architecture-and-lifecycle.md) | **简体中文**

本文从零介绍 Pro Tools 原生本地控制协议——**`EuDOF`**（*EUCON Distributed Object Framework*，TCP）与 **`EUBM`**（*EUCON Batched Metering*，UDP）的**整体架构、通信链路与连接生命周期**。建议在查阅字节级的[完整线协议规范](wire-protocol.md)前先读完本文。

---

## 1. 双平面本地通信架构

只要在 Pro Tools 中勾选 **Enable EUCON**（*Setup → Peripherals → Ethernet Controllers*），Pro Tools 进程内部（`libEuCon2`）就会直接启动本地 EUCON 代理服务。它并不是单一的请求-响应连接，而是全部运行在 `127.0.0.1` 上的**两条 TCP 通道 + 一条可选 UDP 通道**：

```text
  独立客户端进程 (127.0.0.1)                      Pro Tools 进程 (127.0.0.1)
  ─────────────────────────                      ─────────────────────────────
  1. 出站 RPC 通道           ── TCP 请求 ─────►  _eucon_proxy._tcp :<pt_port>
                             ◄── TCP 回复 ─────  （发现、查询、写入控制）

  2. 入站回调通道            ◄── TCP 实时推送 ──  反向连入客户端广播的
     （经 Bonjour 注册）      ── 同步应答 ACK ─►  _eucon._tcp :<cb_port>
                                                 （数值表、实时事件、拓扑通知）

  3. UDP 电平接收端          ◄── UDP ~50 Hz ───  EUBM 校准音频电平数据报
     (127.0.0.1:<udp_port>)                      （主表 dBFS、压缩量 GR）
```

> **运行时库说明**：Pro Tools 的 `EuCon.bundle` 会动态加载 `/usr/local/lib/libEuCon2.dylib`，该库由 Avid 免费的 EuControl / EUCON Workstation 安装包提供（无需 Avid 硬件或付费授权）。勾选 *Enable EUCON* 后，`libEuCon2.dylib` 会在 Pro Tools 启动时拉起一次 `MC_Client.app`；而在运行期，完全不需要打开 `EuControl.app`，也可以关闭 `MC_Client.app`，Pro Tools 仍会直接广播 `_eucon_proxy._tcp` 并响应独立客户端。

---

## 2. 端到端连接生命周期

一个稳健的独立客户端通常经历六个阶段：

### 阶段 1 — 本地发现与回调服务注册
1. **发现 Pro Tools**：通过 Bonjour/mDNS 浏览 `_eucon_proxy._tcp.local.`，解析 Pro Tools 当前监听的动态回环 TCP 端口。
2. **暴露回调端口**：在 `127.0.0.1:<cb_port>` 启动本地 TCP 监听，并通过 Bonjour 注册 `_eucon._tcp.local.` 服务，在 TXT 记录中声明客户端节点标识和 `NET_ADDR=127.0.0.1:<cb_port>`。Pro Tools 会据此主动反向建立回调连接。

### 阶段 2 — 握手与数值表同步
1. 连上 Pro Tools 的 TCP 端口，查询其节点 ID（`0x0002`）与根处理器句柄（`0x0001`）。
2. 发送 `AttachToNode (0x000B)`。Pro Tools 会立即连入你的回调端口并下发：
   - 控制面信息查询（`0x0012`），需返回固定结构的 56 字节回复；
   - 17 张内置数值表（`0x0007`，包含精确的推子 dB、声像与自动化模式映射表）以及就绪同步帧（`0x004D`、`0x0072`、`0x0083`）——每一条都必须在回调连接上同步回复 ACK。

### 阶段 3 — 独立运行所需的两步激活
在**不运行 `EuControl`** 的环境下，客户端需额外完成两步轻量激活：

1. **协商 V2 电平表协议（`0x0013` 写入节点属性 `0x5E = 4`、`0x5F = 4`）**：
   - 无 `EuControl` 冷启动时，Pro Tools 默认停留在旧版电平模式，不会分配可用的 `EUBM` 槽位。
   - 显式设置 `SurfaceMeterAPIVersion (0x5E) = 4` 与 `ProcessorMeterAPIVersion (0x5F) = 4` 后，Pro Tools 会立即切换到 V2 映射（`0x008D`）并稳定输出校准后的 `EUBM` UDP 电平流。
2. **声明虚拟通道条可见性（`0x0014` + `0x006F 属性 0x0B = 1`）**：
   - Pro Tools 只会对“当前正显示在某个控制面通道条上”的轨道推送实时自动化推子位移（`0x0046`）。
   - 先用 `RemoteAssignSurfaces (0x0014)` 分配虚拟通道条，再用 `0x006F` 发送处理器属性 `0x0B = 1`，即可为**任意轨道**（包括未选中以及第 8 轨之外的轨道）解锁实时自动化回推。

### 阶段 4 — 保活与拓扑同步应答
- **客户端心跳（`0x0018`）**：若客户端长时间静默，Pro Tools 会在约 23–27 秒后停止推送回调。使用单调时钟每 `4.0 s` 发送一次携带客户端节点 ID 的保活帧，可保持回调长期活跃。
- **拓扑变更同步应答（`0x2C390D58:0x0004` 与 `0x967A2F2C:0x0015`）**：增删轨道或切换工程时 Pro Tools 会发来同步回调；及时分别回复 8 字节 `00000000 00000000`（`0x0004`）与 8 字节 `00000001 00000000`（`0x0015`），可避免节点被静默踢除或无限轮询卡顿。

### 阶段 5 — 运行期交互（查询、订阅与控制）
- **对象树模型**：Pro Tools 将工程组织为处理器树（根节点 → 轨道 → 通道条控件及 Inserts / Pan / Sends / Input / Output 等子功能块）。
- **句柄与连接世代**：所有对象都通过 `(node_id, handle_id, handle_gen, flags)` 寻址。句柄仅在当前连接世代及轨道生命周期内有效；定位轨道应以持久化的 **GUID** 为准，而不要依赖显示名称或序号。
- **控件绑定（`0x002F`）**：绑定控件时会同时返回其当前值（冷读），并订阅后续的实时变更事件（`0x0046` 或 `TSIL 0x0000`）。

### 阶段 6 — 干净退出
关闭 Socket 之前应依次完成：
1. 释放所有处于按下状态的硬件 **Touch**（`event_type = 1, val = 0`），避免自动化通道悬空锁死；
2. 对所有已注册虚拟通道条发送可见性关闭（`0x006F 属性 0x0B = 0`）；
3. 注销客户端的 Bonjour 回调广播。

---

## 3. 五条核心工程不变量

想要写出能在长会话中稳定运行的客户端，建议严格遵守以下五条规则：

1. **持久化流式分帧**：读取超时时切勿丢弃半帧缓冲；应跨任意 TCP 拆包粒度持续组装，并校验帧长边界（`16 B .. 16 MiB`）。
2. **严格的 RPC 配对与时代隔离**：同一 RPC Socket 必须串行化写入，并校验回包的 `(iface, meth)` 与请求匹配；一旦失配或超时，应立即将当前流标为失效并执行完整重连，避免字节流错位蔓延。
3. **硬件 Touch 成对包裹**：写自动化或多声道声像（特别是 5.1 / 7.1.2 声像器）时，写入前后必须包裹 Touch 按下（`event_type = 1, val = 1`）与释放（`val = 0`）。未包裹 Touch 时，Pro Tools 可能在 `0x002F` 上返回假回显，但实际界面与音频并未移动。
4. **路由超时禁止盲目重试**：Send 分配请求（`0x0057`）偶尔会在 Pro Tools 已实际生效后才返回超时；正确恢复方式是干净重连后回读 Send 列表确认，而不是重发步进命令。
5. **区分四个独立焦点层级**：工程信息、轨道选中、控台 Attention 与 Pro Tools 界面鼠标点击焦点是四套互相独立的机制，切勿混为一谈（详见[能力全景与实际边界](capabilities-and-boundaries.md)）。
