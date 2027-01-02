# Pro Tools 原生 EuDOF（TCP）与 EUBM（UDP）完整协议规范

**简体中文** | [English](PROTOCOL.en.md) | [返回项目主页](README.md)

> **文档定位**：本文件是本仓库的**唯一完整技术主规范**，按「**架构与对象树 → 发现与基础编码 → 握手与同步回调 → 对象树枚举 → 实时控件与回调 → 动态子块（插件/路由/声像） → 独立运行与 EUBM 电平 → 工程铁律与边界 → 全量操作码与测试向量**」自底向上组织。任何开发者或 AI Agent 无需参考外部实现源码，仅凭本规范与 [`schema/`](schema/)、[`catalog/`](catalog/)、[`vectors/`](vectors/) 即可使用任意编程语言从零实现独立的 Pro Tools 控制客户端。
>
> **验证基准**：macOS + Pro Tools Studio 2026.4，运行期无 `EuControl.app`、无 `MC_Client`、无 Avid 硬件。

---

## 目录

1. [总体架构与 Pro Tools 对象树全景](#1-总体架构与-pro-tools-对象树全景)
2. [服务发现、传输层分帧与基础二进制编码](#2-服务发现传输层分帧与基础二进制编码)
3. [连接握手、数值表同步、保活与 7 类必答回调](#3-连接握手数值表同步保活与-7-类必答回调)
4. [对象树枚举：轨道、通道条控件与 1,211 条全局命令](#4-对象树枚举轨道通道条控件与-1211-条全局命令)
5. [控件绑定、冷读、退订与实时控制事件（0x002F / 0x0088 / 0x0046 / 回调）](#5-控件绑定冷读退订与实时控制事件0x002f--0x0088--0x0046--回调)
6. [动态子块：AAX 插件、I/O 与 Send 路由、5.1 / Atmos 3D 声像](#6-动态子块aax-插件io-与-send-路由51--atmos-3d-声像)
7. [独立运行激活、四层焦点与 EUBM UDP 实时电平](#7-独立运行激活四层焦点与-eubm-udp-实时电平)
8. [生产级客户端工程铁律与能力边界](#8-生产级客户端工程铁律与能力边界)
9. [全部 35 条操作码总表与 22 组参考测试向量](#9-全部-35-条操作码总表与-22-组参考测试向量)

---

## 1. 总体架构与 Pro Tools 对象树全景

### 1.1 双 TCP + 单固定 UDP 本地回环架构

只要本机安装了 Avid 免费提供的 EuControl / EUCON Workstation 运行时库（`/usr/local/lib/libEuCon2.dylib`）且在 Pro Tools 的 *Setup → Peripherals → Ethernet Controllers* 中勾选了 **Enable EUCON**，Pro Tools 进程自身即会在 `127.0.0.1` 暴露原生控制协议。运行期**无需启动 `EuControl.app`**，亦**无需保留 `MC_Client`** 或连接任何 Avid 硬件。

客户端与 Pro Tools 之间由 **3 条本地回环通道**组成：

```text
  独立客户端进程 (127.0.0.1)                        Pro Tools 进程 (127.0.0.1)
  ───────────────────────────                      ─────────────────────────────
  1. 出站 RPC 通道（客户端主动连入）
     ── TCP EuDOF 请求 ──────────────────────────► 监听端口 127.0.0.1:<pt_port>
     ◄── TCP EuDOF 回复 ────────────────────────── （动态端口，非 PTSL 的 31416）

  2. 入站回调通道（Pro Tools 反向连入）
     客户端监听 127.0.0.1:<cb_port>
     并通过 Bonjour 广播 _EuDOF-<Host>._tcp
     ◄── TCP 实时推送 + 同步回调请求 ───────────── Pro Tools 收到 0x000B 后主动连入
     ── 同步回调 ACK 回复 ───────────────────────► （17张数值表/推子/TSIL/拓扑/0x008D）

  3. 固定 UDP 电平接收端（可选，按需开启）
     客户端绑定固定 127.0.0.1:<udp_port>
     通过 0x0013(attr=0x62) 上报地址
     ◄── UDP ~50 Hz EUBM 数据报 ────────────────── 校准后 dBFS 主表与动态插件 GR 表
```

### 1.2 Pro Tools 协议对象树（寻址全景图）

Pro Tools 将整个工程抽象为一棵**句柄寻址的对象树**。理解这棵树后，所有控制操作都只是按路径解析句柄并读写控件：

```text
Pro Tools 节点 (pt_node_id，由 0x0001 获取)
 │
 └── 0x0002 GetRootObjects ──► 全部顶层根句柄（16B Handle 列表）
      │  通过 0x0021 GetPropertyBag 区分两类根节点：
      │
      ├── [A] 轨道根节点（含 prop 0x2C 轨道类型，或 prop 0x03 以 "{" 开头的 GUID）
      │    │  prop 0x03/0x1E = 轨道 GUID（稳定主键）
      │    │  prop 0x2C      = 轨道类型（Audio / Aux / Master / Folder 等）
      │    │  prop 0x2D      = 轨道颜色（uint32 ARGB）
      │    │
      │    ├── 0x0014 RemoteAssignSurfaces + 0x006F(w15=0x0B)
      │    │     └── 虚拟通道条注册：解锁未选中/远端轨实时自动化回推 & 获取 meter_id/gen
      │    │
      │    └── 0x0067 EnumerateChildren ──► 通道条直属控件列表 (name, handle, role, nt, p23)
      │         ├── nt=15, p23=1..5    : 轨名 / 输入路由 / 输出路由 / 轨号 / 声道格式（0x002F读文本）
      │         ├── role=0,  p23=6     : 音量推子（0..1023）& Mute（event_type=7）
      │         ├── role=7,  p23=9     : Solo
      │         ├── role=8,  p23=10    : Select（含选中 LED 冷读）
      │         ├── role=10, p23=100   : Record Arm（注意区分 role=9 RecordLED）
      │         ├── role=15, p23=7     : Input Monitor
      │         ├── role=19, p23=14    : Automation Mode（0..5；注意区分 role=18 AutoStatus）
      │         ├── p23=56             : 2D 声像器 XY（y*101+x，需配合模式 5 轴 Touch）
      │         └── p23=21 function_router ──► 0x0057 ResolveSubblock(mode) 动态子块：
      │              ├── mode=0 Inserts ──► slot[0..9]=已挂载插件，slot[10..19]=插件挂载菜单
      │              ├── mode=1 Input   ──► slot[0]=输入分配菜单（0x0041 内联选项列表）
      │              ├── mode=2 Dynamics / mode=3 EQ / mode=6 Groups / mode=8 HEAT
      │              ├── mode=4 Sends   ──► slot[0..9]=Send A–J 电平，slot[10..19]=Send 分配菜单
      │              ├── mode=5 Pan     ──► 全部 2D/5.1/7.1.2 声像轴（Front/F-R/Height/LFE/Size/Div）
      │              └── mode=7 Output  ──► slot[0]=输出分配菜单
      │                   └── 任意子块 ──► 0x002B(参数数) → 0x0041(批量绑定) → 0x0046(激活TSIL)
      │
      └── [B] 全局命令根节点（24 个顶层分类，如 Transport、Edit Menu、Automation 等）
           └── 递归 0x0067（文件夹 nt=0x0E）+ 0x002A（叶子控件）
                └── 1,211 条全局命令（0x0046 触发，部分状态命令可 0x002F 冷读开关灯）
```

### 1.3 六阶段标准连接生命周期

1. **发现与监听**：获取 Pro Tools 回环端口 `<pt_port>`；本地监听 `<cb_port>`；广播 Bonjour 服务 `_EuDOF-<Host>._tcp`。
2. **握手与同步**：连入 `<pt_port>` → `0x0001` 取 `pt_node_id` → `0x000B` 挂载 → 等待 Pro Tools 反向连入 `<cb_port>` → 同步应答 `0x0012`、17 张 `0x0007` 数值表及 `0x0072`/`0x0083`/`0x004D`。
3. **独立运行激活**：`0x0013` 写入 `0x5E=4` 与 `0x5F=4`（开启 V2 电平）；按需对目标轨 `0x0014` + `0x006F(w15=0x0B, w16=1)`（开启实时自动化回推）。
4. **保活与拓扑应答**：后台单调时钟每 `4.0 s` 发 `0x0018`；持续在回调通道应答 `0x0045`（4B）、`0x0004`（8B）、`0x0015`（8B）。
5. **运行期交互**：枚举轨道树、操作推子/按键/插件/路由/声像、固定 UDP 端口接收 `EUBM` 电平。
6. **干净退出**：释放所有按下的 Touch（`et=1, val=0`）→ 退订 `0x0087` → 关闭所有可见性 `0x006F(w15=0x0B, w16=0)` → 关闭 Socket → 终止 Bonjour 广播。

---

## 2. 服务发现、传输层分帧与基础二进制编码

### 2.1 精确 Bonjour 服务名与端口发现（macOS）

- **服务类型（关键）**：并非 `_eucon._tcp`，而是 **`_EuDOF-<AlphanumericLocalHostName>._tcp`**（域 `local.`）。
  - 计算方法：读取系统本地主机名（如 `scutil --get LocalHostName`），**删除所有非字母数字字符**（正则 `[^A-Za-z0-9]`），拼成 `_EuDOF-<CleanHost>._tcp`。例如主机名 `Studio-Mac-Mini` 对应 `_EuDOF-StudioMacMini._tcp`。
- **获取 Pro Tools TCP 端口**：
  - 方式一：浏览 `_EuDOF-<CleanHost>._tcp.local.` 解析 Pro Tools 的服务端口；
  - 方式二：查询 `Pro Tools` 进程在 `127.0.0.1` 上处于 `LISTEN` 状态的 TCP 端口，**排除 PTSL 固定端口 `31416`**，其余回环监听端口即为 EuDOF 端口。
- **获取 `Host_ID`（MAC 标识）**：从 `_EuDOF-<CleanHost>._tcp` 浏览输出中提取大写连字符分隔的 6 字节标识 `XX-XX-XX-XX-XX-XX`（格式示例：`AA-BB-CC-DD-EE-FF`）。
- **注册客户端回调服务**：
  1. 在 `127.0.0.1:<cb_port>` 监听 TCP（如随机端口 `59200..59850`）。
  2. 生成唯一客户端节点 ID `our_node_id`（32 位无符号整数，建议高位固定特征前缀 + 随机低 16 位；**每次重连必须轮换新的 `our_node_id`**）与整数 `node_num = 2000000 + (our_node_id & 0x7FFFF)`（**与官方共存必避坑**：Avid `EuControl` / `MC_Client` 使用 `pid * 10`（通常 `< 1,000,000`），第三方客户端应落在 `>= 2,000,000` 的独立高段，避免与 Avid S1/EuControl 抢占实例名）。
  3. 服务实例名：`svc_name = "EUCON_Node_Browser <Host_ID> <node_num>"`。
  4. **强烈推荐使用系统原生进程内 Bonjour API 注册**（macOS 系统库 `<dns_sd.h>` 的 `DNSServiceRegister()` + `DNSServiceBrowse()`，零外部子进程）；**切勿在生产环境 `fork/exec` 外部 `dns-sd -R` 子进程**——若客户端异常退出或被 `SIGKILL`，孤儿 `dns-sd` 会继续向 Pro Tools 广播已关闭的死端口，导致 Pro Tools 反复连回失败、**EUCON 指示灯持续闪红并阻塞后续新连接**！使用进程内 `DNSServiceRegister()` 后，哪怕进程强杀，内核也会在 `< 1 ms` 内关闭 `mDNSResponder` 套接字并瞬时撤销广播。TXT 记录必须包含全部 6 个键值：
     - `EuCon_BE_Ver=2`
     - `Host_ID=<Host_ID>`
     - `IP_Address=127.0.0.1`
     - `NET_ADDR=127.0.0.1:<cb_port>`
     - `ORB=<node_num>`
     - `RP=<cb_port + 1>`（仅作为 Bonjour 兼容元数据占位，**无需**在 `cb_port + 1` 上实际 `listen()`；Pro Tools 仅回连 `NET_ADDR` 中的 `<cb_port>`）
  5. 注册后等待约 `0.5 s` 让 mDNS 生效，再发起 `0x000B AttachToNode`。

### 2.2 20 字节大端 TCP 帧格式（`EuDOF`）

出站 RPC 通道与入站回调通道共享完全相同的帧头（全部大端 Network Byte Order，`!IIIIHH`）：

```text
偏移   长度   类型     字段         说明
──────────────────────────────────────────────────────────────────────────
0      4      uint32   frame_len    本 4 字节之后的剩余长度（合法区间：16 .. 16,777,216）
4      4      uint32   obj          目标对象常量（见 §2.3）
8      4      uint32   iface        接口 ID 常量（见 §2.3）
12     4      uint32   flags        出站请求/单向帧为 0x00000000；回复帧原样回显请求 flags
16     2      uint16   meth         方法操作码
18     2      uint16   kind         接口类型编号（见 §2.3）
20     N      bytes    payload      有效载荷，N = frame_len - 16
```

**流式分帧硬性要求**：
- TCP 字节流可能以任意长度拆包或粘包，必须维护持久化接收缓冲；遇到 `socket.timeout` **严禁清空已读半帧**。
- `frame_len < 16` 或 `frame_len > 16,777,216` 立即判为协议错误并断开；流关闭时若缓冲区仍有残留字节，抛出截断 EOF 错误。
- 同一出站 Socket 上所有写操作必须加锁串行化；RPC 必须校验回包 `(reply.iface, reply.meth) == (req.iface, req.meth)`；一旦超时或失配，立即将该连接标记为 `tainted` 并执行完整重连，绝不在错位流上继续发送下一条 RPC。

### 2.3 三大核心接口常量

| 接口角色 | 常量名 | `obj` | `iface` | `kind` | 职责 |
|---|---|---:|---:|---:|---|
| **Engine / Processor** | `ENGINE` | `0x00000010` | `0xC4BD3600` | `3` | 属性包、枚举子控件、绑定/解绑、实时事件 `0x0046`、子块 `0x0057`/`0x0041`、可见性 `0x006F`、电平订阅/映射 `0x0087`/`0x008D` |
| **Node / Lifecycle** | `NODE` | `0x000002CD` | `0x967A2F2C` | `2` | 握手 `0x0001`/`0x0002`/`0x000B`、节点属性写 `0x0013`、通道条分配 `0x0014`、拓扑轮询 `0x0015`、保活 `0x0018` |
| **Session / Attribute** | `ATTR` | `0x000004C2` | `0x2C390D58` | `1` | 节点字符串属性读 `0x0001`、节点整数属性读/同步 `0x0004`、工程 RIFF 元数据 `0x000A` |

### 2.4 六种基础二进制编码原语

协议载荷内部混用大端框架结构与局部小端记录体（例如 `0x0021` 属性包、`0x002F` 值记录、`TSIL 0x0000` 和 `EUBM` 包头均为小端），实现时务必严格区分字节序：

1. **`Handle`（16 字节，大端 `!IIII`）**：
   - `node_id (u32 BE) | handle_id (u32 BE) | handle_gen (u32 BE) | flags (u32 BE)`
   - 访问 Pro Tools 对象时 `node_id = pt_node_id`，`flags` 通常为 `0`；本地虚拟槽位句柄使用 `our_node_id`。
2. **`ASCII String`（大端长度前缀）**：
   - `byte_len (u32 BE) | ascii_bytes[byte_len]`（不含结尾 NUL）。
3. **`UTF-16BE String`（大端字节长度前缀）**：
   - `byte_len (u32 BE) | utf16be_bytes[byte_len]`（注意是**字节数**而非字符数，即 `char_count * 2`）。
4. **`UTF-16LE Marker String`（Pro Tools 界面标签，支持完整中文/Unicode）**：
   - 固定 9 字节前导魔数 `00 ff ff 00 00 00 00 00 00` + `nchars (u32 LE)` + `utf16le_bytes[nchars * 2]`（注意此处为**字符数**！）。
   - 广泛出现在 `0x002F`（轨名/路由名）和 `0x0041`（插件槽名/参数名）回复中。
5. **`\x00SEQ` 容器**：
   - 4 字节魔数 `00 53 45 51`（ASCII `"\x00SEQ"`）+ `count_or_byte_len (u32 BE)` + 紧随其后的元素或字节块。
   - 空序列固定为 8 字节：`00 53 45 51 00 00 00 00`。
6. **`PropertyBag`（`0x0021` 回复载荷，外大端 + 内小端 TLV）**：
   - `\x00SEQ` + `blob_len (u32 BE)` + `blob[blob_len]`；
   - `blob` 内部全为**小端**：`prop_count (u32 LE)`，随后重复 `prop_count` 项：
     - `ptype (u32 LE) | prop_key (u32 LE)`：
       - `ptype ∈ {1, 5}`（字符串）：`nchars (u32 LE)` + `utf16le_bytes[nchars * 2]`（去除尾部 `\x00`）
       - `ptype ∈ {3, 7}`（32 位无符号整数）：`val (u32 LE)`
       - `ptype == 4`（32 位浮点）：`val (f32 LE)`
       - **未知 `ptype` 兜底策略**：`PropertyBag` 条目头不含单条字节长度字段；若遇到上述 5 种之外的未知 `ptype`，切勿猜测跳过字节数，应**立即停止继续解析并返回已成功解码的全部属性**（所有核心轨道与根键 `0x03`/`0x1E`/`0x2C`/`0x2D` 均在上述已知类型中）。

---

## 3. 连接握手、数值表同步、保活与 7 类必答回调

### 3.1 出站握手精确顺序（`客户端 → Pro Tools`）

1. **步骤 1 — 获取 `pt_node_id`（`NODE : 0x0001` RPC）**
   - 请求载荷：4 字节 `00 00 00 00`（`pack("!I", 0)`）。
   - 回复载荷：前 4 字节大端 `uint32` 即为 `pt_node_id`（共 20 字节）。
2. **步骤 2 — 启动本地回调监听并广播 Bonjour `_EuDOF-<Host>._tcp`**（见 §2.1）。
3. **步骤 3 — 挂载客户端节点（`NODE : 0x000B` `AttachToNode` RPC）**
   - 请求载荷按顺序拼接 6 段：
     ```text
     pack_ascii(svc_name)           # 与 Bonjour 实例名完全一致
     pack_utf16be(surf_guid)        # 随机大写 UUID 字符串（36字符）
     pack_utf16be(surf_guid)        # 重复一遍相同 UUID
     pack("!I", our_node_id)        # 客户端 32 位节点 ID
     pack_ascii(surface_class)      # 控制面身份，如 "Artist" 或 "S6"（两者在独立回推与 EUBM 上表现一致，推荐默认 "Artist"）
     pack_ascii("Any")              # 目标宿主过滤（"Any"）
     ```
   - 行为：发送 `0x000B` 后，Pro Tools 立即通过 Bonjour 解析 `svc_name` 并反向 `connect()` 到 `127.0.0.1:<cb_port>`，在回调通道完成 `0x0012` 查询与 17 张数值表下发后，才会返回 `0x000B` 的回复帧（回复末尾倒数 `[-8:-4]` 亦含 `pt_node_id`）。
   - **验证条件**：必须确认本地回调监听 Socket 已 `accept()` 成功且收到连接，否则视为挂载失败并重试。

### 3.2 全部 7 类必须同步应答的入站回调（`Pro Tools → 客户端`）

回调线程收到以下帧后，必须在**同一回调 TCP 连接**上原样回显 `(obj, iface, flags, meth, kind)` 并立即发回规定字节数的回复载荷：

| 接口 (`iface`) | 方法 (`meth`) | `kind` | 触发时机与语义 | 必须回复的载荷（十六进制） | 漏答/答错后果 |
|---|---:|---:|---|---|---|
| `0x967A2F2C` | `0x0012` | `2` | 握手时 `RemoteGetSurfaceInfo` | **56 字节**：`20×00` + `4×(00534551 00000000)` + `4×00` | `0x000B` 握手卡死超时 |
| `0xC4BD3600` | `0x0007` | `3` | 握手时下发 17 张数值表 | **4 字节**：`00000000` | 握手卡死，无法获得 dB 映射表 |
| `0xC4BD3600` | `0x0072` / `0x0083` | `3` | 握手刻度与同步通知 | **4 字节**：`00000000` | 回调流阻塞 |
| `0xC4BD3600` | `0x004D` | `3` | 控制面冻结/就绪同步 | **8 字节**：`00000001 00000000` | 控台同步死锁 |
| `0xC4BD3600` | `0x0045` | `3` | 子块/路由重建同步（如 Send 分配，已观测 **196B 与 124B** 两种入站载荷） | **4 字节**：`00000000` | Pro Tools 主线程卡顿约 6 秒导致 `0x0057` 超时 |
| `0x2C390D58` | `0x0004` | `1` | 增删轨/切工程时的属性同步（如 `attr=0x77`） | **8 字节**：`00000000 00000000`（`value=0, status=0`） | 仅回 4B 会触发 `EuRPCPacketReader` 读不足错误并静默踢掉客户端节点 |
| `0x967A2F2C` | `0x0015` | `2` | 增删轨/切工程时的拓扑重建就绪轮询 | **8 字节**：`00000001 00000000`（`ready=1, status=0`） | 仅回 4B 会静默踢掉节点；回 `(0,0)` 会导致 PT 每 500 ms 无限轮询卡死 |

### 3.3 `0x0007` 数值表解析格式（含动态 GUID 识别）

Pro Tools 在握手期间连续推送约 17 条 `ENGINE : 0x0007` 回调帧，每条载荷结构如下（全部大端）：

```text
guid_bytes_len (u32 BE) | guid_utf16be[guid_bytes_len]
(可能含 0+ 字节填充/元数据，解析器须用 find(b"\x00SEQ", 4 + guid_bytes_len) 向前定位)
\x00SEQ | entry_count (u32 BE)
重复 entry_count 次：
  int_val   (u32 BE)     # 离散索引值
  float_val (f32 BE)     # 对应物理浮点值（如 dB）
  label_long   (UTF-16BE string)  # 如 "12.0 dB"、"-6.0 dB"、"Touch"
  label_med    (UTF-16BE string)
  label_short  (UTF-16BE string)
```

**极其关键的实战陷阱（切勿写死 GUID）**：
- **音量推子表（1,024 级，`0..1023`，`767 = 0.0 dB`，`1023 = +12.0 dB`）**：Pro Tools **每次重启都会为其生成全新的随机 GUID**！切勿硬编码某个 GUID，必须动态扫描已收到的 `0x0007` 数值表，匹配 **`len(entries) == 1024` 且末项 `label_long.strip() in ("12.0 dB", "+12.0 dB")`**，并记录该次运行的动态 `vol_guid`（用于 `0x002F` 推子冷读匹配）。
  - **冷读竞态注意**：新连接握手完成后，Pro Tools 可能在收到第一条推子 `0x002F` 绑定请求后才完成下发 1,024 级音量表；客户端批量冷读前 8 轨前应先确认 `vol_guid` 已就绪（必要时先对首轨做一次探测 `0x002F` 并短等 `<= 500 ms`），否则首页推子会因 GUID 尚未缓存而误判为 `-inf dB`。
- **自动化模式表**：Pro Tools 会同时下发 11 项和 12 项两张含 `{"off", "read", "touch", "latch"}` 的表；`role=19` 的 `0x002F` 绑定使用 **`len(entries) == 12`** 那张表（`0=Off, 1=Read, 2=Write, 3=Touch, 4=Latch, 5=Touch/Latch`，`6..11` 为对应 Trim 模式）。

### 3.4 客户端主动保活与心跳

- **客户端 → Pro Tools**：在出站通道使用单调时钟每 **`4.0 s`** 发送单向帧 `NODE : 0x0018`，载荷为 4 字节 `pack("!I", our_node_id)`。若长时间不发，Pro Tools 会在约 23–27 秒后切断回调通道。
- **Pro Tools → 客户端**：回调通道每隔约 6 秒会收到 `NODE : 0x0018` 心跳突发（无需回复，可用于监测回调存活）。

---

## 4. 对象树枚举：轨道、通道条控件与 1,211 条全局命令

### 4.1 顶层根对象枚举（`NODE : 0x0002` + `ENGINE : 0x0021`）

1. 发送 `NODE : 0x0002`（空载荷 `b""`）。
2. 回复中查找 `\x00SEQ`，读取 `count (u32 BE)`，紧随其后为 `count` 个 16 字节根句柄 `rh`。
3. 对每个根句柄 `rh` 发送 `ENGINE : 0x0021`（`GetPropertyBag`）：
   - 请求载荷：`rh (16B) + \x00SEQ(0) (8B) + pack("!I", 1) (4B)`（共 28 字节）。
   - 按 §2.4 `PropertyBag` 解码得到属性字典 `bag`：
     - **轨道根判定**：`bag` 包含 `0x2C`（非空轨道类型字符串）**或** `str(bag.get(0x03, "")).startswith("{")`。
       - `guid = bag.get(0x03) or bag.get(0x1E)`（轨道稳定主键）
       - `track_type = bag.get(0x2C)`（如 `"Audio"`, `"Aux"`, `"Master"`, `"BasicFolder"`）
       - `argb = bag.get(0x2D)`（`#RRGGBB = argb & 0xFFFFFF`）
     - **全局命令根判定**：其余根节点，`bag.get(0x03)` 为顶层菜单/命令类别名（共 24 个根分类）。
   - **轨道视觉排序（关键实测纠正）**：`NODE : 0x0002` 返回的是 Pro Tools **内部对象创建顺序**，并非 Mix/Edit 窗口中的可见轨道顺序！客户端应冷读每条轨道的 **`p23=4`（`track_number`）** 并按其数值稳定排序，才能与 Pro Tools 混音台从左到右的真实顺序一致。

### 4.2 枚举通道条子控件（`ENGINE : 0x0067`）与命令叶子（`ENGINE : 0x002A`）

- **`ENGINE : 0x0067`（`EnumerateChildren`）**：
  - 请求载荷：`parent_handle (16B) + \x00SEQ(0) (8B)`（24 字节）。
  - 回复载荷：`\x00SEQ + count (u32 BE)`，重复 `count` 项：
    ```text
    name_utf16be       # u32BE byte_len + UTF-16BE
    nid   (u32 BE)     # +0..4
    hid   (u32 BE)     # +4..8
    gen   (u32 BE)     # +8..12
    role  (u32 BE)     # +12..16  Pro Tools 通道条精确槽位角色（如 10=RecordArm, 19=AutoMode）
    pad   (i32 BE)     # +16..20
    nt    (u32 BE)     # +20..24  控件节点类型（如 2=推子, 7=旋钮, 13=枚举, 14=命令文件夹, 15=文本标签）
    p23   (u32 BE)     # +24..28  EUCON 功能编号（见 §4.3）
    tail  (12 bytes)   # +28..40  固定 12 字节不透明保留尾部（解析时直接跳过，每项句柄区总长固定 40 字节）
    ```
  - 构造子句柄：`pack("!IIII", nid, hid, gen, 0)`。
  - **读取轨道文本元数据**：当 `nt == 15` 且 `p23 ∈ {1, 2, 3, 4, 5}` 时，临时调用 `0x002F BindControl` 并解析回复中的 UTF-16LE 标签（见 §5.1），分别得到**轨名 (`1`)、输入路由 (`2`)、输出路由 (`3`)、轨号 (`4`)、声道格式 (`5`)**，读完立即 `0x0088` 解绑！
- **`ENGINE : 0x002A`（`EnumerateLeafControls`，用于全局命令树）**：
  - 请求载荷：`folder_handle (16B) + \x00SEQ(0) (8B)`。
  - 当某命令文件夹节点（`nt == 0x0E`）调用 `0x0067` 返回空时，改调 `0x002A`；其回复项结构与 `0x0067` 相同（`name_utf16be + 40B`，其中 `[0:16]` 为句柄、`[20:24]` 为 `nt`），唯一区别是每项 40B 之后若紧跟 4 字节 `\x00SEQ`，其后 4 字节 `blen (u32 BE)` 为**字节长度**（非条目数），需额外跳过 `8 + blen` 字节。
  - 递归深度上限 5 层，即可枚举全部 **1,211 条 Pro Tools 2026.4 全局命令**（完整目录见 [`catalog/global_commands_pt2026_4.json`](catalog/global_commands_pt2026_4.json)）。

### 4.3 `p23` 功能编号表与 `0x0067` 槽位 `role` 表

| `p23` | 角色名 | `p23` | 角色名 | `0x0067 role` | 精确通道条角色 |
|---:|---|---:|---|---:|---|
| `1` | `track_name` | `28` | `sends_block` | `0` | 推子 / Mute |
| `2` | `input_routing` | `39` | `inserts_bypass_category` | `7` | Solo |
| `3` | `output_routing` | `40` | `dynamics_bypass_category` | `8` | Select（含选中 LED） |
| `4` | `track_number` | `41` | `eq_bypass_category` | `9` | Record LED（仅指示灯） |
| `5` | `channel_format` | `56` | `panner_2d_xy`（`y*101+x`） | `10` | **Record Arm（写入用此项）** |
| `6` | `volume_fader` | `60` | `fader_active` | `15` | Input Monitor |
| `7` | `input_monitor` | `63` | `meter_main`（随 Pre-Fader 切换） | `18` | Auto Status（状态位） |
| `9` | `solo` | `73` | `meter_gr`（动态插件压缩量） | `19` | **Automation Mode（读写用此项）** |
| `10` | `select` | `80` | `meter_scale` | `35` | Inserts On/Bypass |
| `12` | `record_led` | `100` | `record_arm` | `36` | EQ On/Bypass |
| `14` | `automation_mode` | `111` | `meter_pec_direct`（Ultimate/HDX） | `37` | Dynamics On/Bypass |
| `21` | `function_router` | `27` | `inserts_block` | — | — |

---

## 5. 控件绑定、冷读、退订与实时控制事件（`0x002F` / `0x0088` / `0x0046` / 回调）

### 5.1 控件绑定（`ENGINE : 0x002F`）与退订（`ENGINE : 0x0088`）

- **`0x002F BindControl` 请求载荷（182 字节，适用于 2 字符槽位标签）**：
  ```text
  pt_handle  (16B)                       # 目标控件 16B 句柄
  our_h      (16B) = !IIII(our_node_id, slot, 1, 0)
  lbl        (UTF-16BE) = pack_utf16be(f"{slot:02d}"[-2:])   # 8B 任意 2 字符短标签（惯例取十进制末两位）
  our_h2     (16B) = !IIII(our_node_id, slot, 1, slot & 0xFF) # 第 4 词放 slot 低字节作为不透明子槽位标签
  meta       (20B) = !IIIII(0xFFFFFFFF, ntype, p23, 0xFFFFFFFF, 0xFFFFFFFF)
  flags_tail (106B)= b"01000" + (101 × 0x00)                  # 固定 106B 观测能力位块（ASCII "01000" + 101 字节零，原样发送即可）
  ```
- **`0x0088 UnbindControl` 单向请求载荷（32 字节）**：
  ```text
  pt_handle[:16] (16B) + pack("!IIII", our_node_id, slot, 1, 0) (16B)
  ```
  - **铁律**：所有一次性冷读（读推子、读自动化模式、读选中灯、读走带灯、读轨道文本标签）必须在 `finally` 中立即发送 `0x0088` 解绑！否则 Pro Tools 会在旧槽位上持续回推僵尸回调，长期运行还会导致本地槽位池耗尽或回卷撞轨。

### 5.2 `0x002F` 回复的 4 种精确解码（冷读真值）

1. **UTF-16LE 文本标签（轨名/路由/通道格式）**：
   - 在回复中定位 9 字节魔数 `00 ff ff 00 00 00 00 00 00`，紧随其后 `<I nchars`（`0 < nchars <= 256`）与 `nchars * 2` 字节 UTF-16LE 字符串（完整支持中文与单字符名）。
2. **推子实时位置冷读（`0..1023`）**：
   - 绑定 `volume_fader`（`nt=2, p23=6`）。在回复中查找动态 `vol_guid.encode("utf-16-le")`（72 字节），其紧邻前 12 字节为小端 `<HHII`：`(tag, fader_idx, ctrl_id, nchars)`。
   - 合法条件：`tag == 2`、`nchars == 36`、`0 <= fader_idx <= 1023`、`ctrl_id > 0`。通过动态音量表 `entries[fader_idx].float_val` 即得精确 dB。
3. **枚举与布尔全局命令冷读**：
   - **自动化模式（`role=19, nt=13, p23=14`）**：查找 12 项自动化表 GUID（UTF-16LE），前 12 字节 `<HHII` 解出 `idx ∈ 0..11`。
   - **8 路 Automation Write Enable 开关**：绑定命令句柄（`nt=cmd.node_type, p23=0`），从偏移 `>= 150` 起查找 `<I handle_id`，其前 2 字节 `<H` 为 `0` 或 `1`。
4. **严格走带指示灯 & 通道条选中灯（`Play`、`Stop`、`Play/Stop`、`Select role=8`）**：
   - 扫描全部 `\x00SEQ` + `size (u32 BE >= 84)` + `<HHII (tag, val, owner, chars)` + 72 字节 UTF-16LE UUID：
   - 走带灯要求：`tag == 2`、`owner == cmd.handle_id`、`chars == 36`、`val ∈ {0, 1}` 且 UUID 合法；若出现冲突值则必须判为 `None/unknown`。
   - 通道条选中灯（`role=8`）：结构相同，但 `owner` 为 LED 原语自身 ID 而非父控件 ID，仅当全部合法记录得出唯一一致布尔值时有效。

### 5.3 `ENGINE : 0x0046` 实时控制与事件帧（116 字节 = 29 × `uint32 BE`）

#### (A) 出站：写入控件值 / 触发按键 / Touch 手势（单向帧）
将 `w[0..28]` 初始化为 29 个 `0`，填充以下槽位并 `pack("!29I", *w)`：
- `w[0..2]` = `pt_nid, pt_hid, pt_gen`（目标控件句柄）
- `w[3]` = `our_node_id`
- `w[4]` = `component`（`1` = 绝对值/按键/Touch；`2` = 有符号相对旋钮增量 `delta`，步进菜单/枚举常用 `±1`，连续插件旋钮常用 `±5..±20` 并通过 `TSIL` 回读实际落点）
- `w[6]` = `event_type`：
  - `0`：绝对值写入（推子 `0..1023`、自动化模式 `0..5`、2D 声像 `y*101+x`、RecordArm `0/1`）、相对旋钮增量（配合 `comp=2`）、Solo/Select/全局命令脉冲（`val=1` 停 `20–30 ms` 后 `val=0`）
  - `1`：**硬件 Touch**（`val=1` 按下、`val=0` 松开；写推子、自动化、旋钮、声像必须成对包裹，写完后保持约 `15 ms` 再松开）
  - `2`：插件挂载/卸载菜单项确认脉冲（`val=1` 停 `40 ms` 后 `val=0`）
  - `7`：**Mute 切换脉冲**（作用于 `volume_fader` 句柄：`val=1` 停 `20 ms` 后 `val=0`）
  - `8`：Send 路由确认脉冲 / 插件插槽旁通脉冲（`val=1` 停 `50 ms` 后 `val=0`）
- `w[7]` = `value & 0xFFFFFFFF`（相对增量时为补码 `int32` 转 `uint32`）
- `w[18]` = 递增序号 `seq`

#### (B) 出站：设置表面属性（如激活子块初始洪泛、开关插件窗口）
- `w[0..2]` = 目标句柄 `nid, hid, gen`
- `w[3] = our_node_id`、`w[4] = 3`、`w[7] = 4`
- `w[9]` = 可选关联序号标签（填 `0` 或 `0x2B00 + (seq & 0xFF)` 均可正常工作）
- `w[10] = our_node_id`、`w[11] = 1`、`w[14] = 1`
- `w[15] = attr_id`：**`0x0C (12)`** = 激活子块初始参数值推送；**`80 (0x50)`** = `AttrShowPlugin` 打开/关闭插件窗
- `w[16] = value`（`1` 开 / `0` 关）、`w[17] = local_slot_or_base`、`w[18] = 1`

#### (C) 入站：实时推子与按键回调（`Pro Tools → 客户端`，116 字节）
解包 `w = unpack("!29I", pay)`：
- `w[1]` = 本地绑定槽位号 `local_slot`
- `w[4]` = `component`
- `w[6]` = `prim`（原语编号：**`prim == 0`** 为推子位置 `0..1023`；**`prim == 8`** 为插件插槽激活状态 `1=激活, 0=旁通`）
- `w[7]` = 当前值 `val`

### 5.4 其他三大入站实时推送回调

1. **旋钮/插件参数实时值推送（`ENGINE : 0x0000`，`TSIL` / `leanhean`）**：
   - 载荷中查找 ASCII 魔数 `b"leanhean"`，跳过 8 字节后得 `tail`；`tail[0:8]` 为 8 字节保留子头，`count = unpack("<I", tail[8:12])[0]`，从偏移 `p = 12` 开始循环 `count` 次（全小端，严格按下方 **`if / elif / else` 优先级**判断）：
     - 先读 20 字节头：`param_id, flag, val_u32, extra1, extra2 = unpack("<IIIII", tail[p:p+20])`
     - **优先级 1（归一化浮点，28B）**：若 `val_u32 == 0x0BADF00D` 且 `p + 28 <= len(tail)`，则 `float32_val = unpack("<f", tail[p+20:p+24])[0]`（`tail[p+24:p+28]` 为 4 字节保留/填充），`p += 28`。
     - **优先级 2（带显示文本，变长）**：否则若 `1 <= extra2 <= 6`，尝试连续读取 `extra2` 个 UTF-16LE 字符串（每个为 `<I nchars + nchars*2` 字节，且 `nchars <= 256`，例如 `extra2=3` 时依次为长/中/短显示文本 `"5.99 kHz"`, `"5.99 kHz"`, `"5.99"`），全部不越界则 `p` 推进到字符串结束处；若任一越界则回退为纯整数分支（`p += 20`）。
     - **优先级 3（纯整数，20B）**：其余情况值为 `val_u32`，`p += 20`。
   - **过滤提示**：`param_id ∈ {13, 561}` 为系统杂项事件，旋钮缓存通常忽略。
2. **轨道颜色变化回调（`ENGINE : 0x007D`，116 字节 = `!29I`）**：
   - `w[1]=slot`、`w[15]=attr`、`w[16]=argb`（`0xAARRGGBB`）、`w[17]=track_hid`。
3. **走带时钟回调（`ENGINE : 0x008C`，8 字节）**：
   - `tick = unpack("!Q", pay)[0]`（64 位大端单调走带 tick）。

---

## 6. 动态子块：AAX 插件、I/O 与 Send 路由、5.1 / Atmos 3D 声像

所有高级功能都挂载在轨道的 `function_router`（`p23=21`）之下，采用统一的「**`0x0057` 解析子块 → `0x002B` 查参数数 → `0x0041` 批量绑定 → `0x0046(w4=3,w15=0x0C)` 触发初始推送**」四步模式。

### 6.1 子块解析（`ENGINE : 0x0057`）与参数计数（`ENGINE : 0x002B`）

- **`0x0057 ResolveSubblock`（84 字节请求）**：
  ```text
  parent_handle (16B)
  pack("!III", mode_or_slot, 0, 0) (12B)    # 在 function_router 上为模式 0..8；在子块上为槽位/分类索引
  3 × \x00SEQ(0) (24B)
  pack("!II", 0, 0) (8B)
  3 × \x00SEQ(0) (24B)
  ```
  - **回复解析**：若 `len(rep) >= 20` 且 `rep[0] == 0x31 ('1')` 且 `unpack("!I", rep[5:9])[0] != 0`，则 **`rep[1:17]`** 即为目标子块的 16B 句柄。
  - **异步构建重试（关键）**：打开插件挂载菜单等动态列表时，Pro Tools 可能返回尾部错误字节 `rep[-1] == 0x42 (E_PENDING)`；客户端应等待约 `100–120 ms` 后重试（最多 10–12 次）。
- **`0x002B GetSubblockParamCount`**：
  - 请求载荷：`block_handle (16B) + \x00SEQ(0) (8B)`；
  - 回复中的纯数字 UTF-16BE 字符串个数即为该子块参数总数（如 FabFilter Pro-Q 3 为 277+）。

### 6.2 批量绑定参数块（`ENGINE : 0x0041`）

- **请求载荷（Capture-21 精确字节对齐）**：
  ```text
  pt_blk_h[:12] (12B) + pack("!I", our_node_id) (4B)
  our_h (16B) = !IIII(our_node_id, slot_base, 1, 8)
  pack_utf16be(base_path)         # 客户端自选唯一虚拟树路径，如 "2ED111B9-B4E6-41C1-8D87-984079537185/6849/10909"（6849/10909 与子项 /10910+i 仅为无特殊魔数的虚拟节点编号，保证同批唯一非空即可）
  \x00SEQ + pack("!I", num_slots)
  重复 i = 0 .. num_slots-1：
    pack_utf16be(f"{base_path}/{10910 + i}")
    pack("!IIIIIII", 0, 0, 7, 0, 0xFFFFFFFF, 0, our_node_id)
    pack("!II", slot_base + 1 + i, 1) + b"0000"
  20 × 0x00 + 2 × \x00SEQ(0) (36B)
  ```
- **回复解析**（见参考向量 `bind_param_block_0041_reply`）：
  1. 因不同插件/声像/路由子块的槽位外层前缀长度可变，最稳健的跨版本分块方式是从偏移 `16` 起扫描匹配 `pack("!I", pt_node_id)` 的位置，校验 `0 < hid < 0x10000000`、`1 <= gen <= 100000` 且偏移 `+12` 字节为 `'0'` 或 `'1'`，切分出每个槽位块 `chunk`。
  2. **提取 `tsil_id`**：在 `chunk` 的 UTF-16BE 字符串中匹配包含 `"ProTools "` 的持久化路径（用子串/正则 `ProTools [^\x00]*/(\d+)$`，避免较短路径的 UTF-16BE 长度前缀落入可打印 ASCII 区间时干扰 `startswith`），末尾数字即为对应 `CB 0x0000 (TSIL)` 的 `param_id`！
  3. **提取参数/槽位名**：从 `00 ff ff 00 00 00 00 00 00` 魔数解出 UTF-16LE 标签列表，首项即权威名称（如 `"a Dyn3 Comp/Lim"` 或 `"Band 1 Gain"`）；空插件槽仅为单字母 `"b"`；未激活插件名以 `"@"` 开头。
  4. **提取初始显示值**：第一个 `\x00\xff\xff` 魔数之前的非路径/非 UUID UTF-16BE 字符串即为当前参数值快照（如 `"5.99 kHz"`）。
  5. **提取 I/O 内联选项列表（用于 Input/Output/Send 枚举）**：在 `0x0041` 原始回复中定位 `00 11 00 00 00 00` + `cnt (u16 BE)` + `00 ff ff` + 9 字节零填充，随后 `cnt` 项，每项含 3 个 `u16BE nchars + 2B pad + UTF-16BE` 字符串及可选 `00000000` 间隔；首个列表为物理 I/O，第二个列表为 Bus 总线列表。
- **触发初始全量推送**：`0x0041` 之后发送 `0x0046` 表面属性 `Attr=0x0C (12), val=1, local_id=slot_base`（见 §5.3 B），Pro Tools 即通过 `TSIL 0x0000` 推送全量当前参数值。

### 6.3 四大子块完整操控序列

1. **AAX 插件挂载 / 替换 / 卸载**：
   - `0x0057(function_router, mode=0)` → `0x0041(20)` → `0x0057(rh_ins, 10 + slot_idx)`（`slot_idx=0..9` 对应 A–J，带 `0x42` 重试）→ `0x0041(16)` 获得顶层项（`top[0]` 为 `no insert`，收藏夹在顶层，插件分支为 `multichannel plugin` / `multi-mono plugin` / `plugin`）→ 逐级 `0x0057` + `0x0041` 进入分类找到目标插件句柄 → 发送 `0x0046(et=2, comp=1)` 确认脉冲（`1` 停 `40 ms` 后 `0`）。
   - **调参**：`0x0057(rh_ins, slot_idx)` → `0x002B` → `0x0041` → 激活 `0x0C` → 包裹 `et=1` Touch 发送 `0x0046(et=0, comp=2, val=delta)`，从 `TSIL` 缓存按 `tsil_id` 精确匹配新值。
   - **旁通**：临时绑定插槽句柄（`nt=7, p23=0`）→ 发送 `0x0046(et=8, comp=1)` `1→0` 脉冲 → 校验回调 `prim == 8`（`1=激活, 0=旁通`）→ `0x0088` 解绑。
   - **打开/关闭窗口**：临时绑定插槽句柄 → 发送 `0x0046` 表面属性 `Attr=80 (0x50), val=1/0` → `0x0088` 解绑。
2. **Input / Output / Send A–J 路由**：
   - `mode_map = {input: 1, output: 7, send: 4}`；`sub_slot = 10 + send_idx`（Send）或 `0`（Input/Output）。
   - `0x0057(fn_router, mode)` → `0x0041(20)` → `0x0057(rh_m, sub_slot)` → `0x0041(8)` + 激活 `0x0C` 找到分类句柄（如 `"Bus"`）→ 发送 `0x0046(et=0, comp=2, val=delta)` 步进 → 停 `120 ms` → 发送 `0x0046(et=8, comp=1)` `1→0` 确认（注意回调通道必须应答 `0x0045` 防卡死！）。
3. **5.1 / 7.1.2 环绕声与 Atmos 3D 声像**：
   - **单声道 2D XY（`p23=56`）— Y 轴反转实测纠偏**：`p23=56` 内部的 Y 轴与直觉**前后相反**（`0 = 前方 Front`，`100 = 后方 Rear`；X 轴 `0 = 左 Left`，`100 = 右 Right`）！若上层使用「`y_front=100` 为正前方、`0` 为正后方」的常规声场坐标，必须执行 **`pt_y = 100 - clamp(y_front, 0, 100)`**，编码公式为 `val = pt_y * 101 + clamp(x, 0, 100)`。**必须先打开模式 5（Pan）子块取得真实的 `Front` 与 `Front/Rear` 轴句柄并同时按下 `et=1` Touch**，再向 `p23=56` 写入 `val` 并释放 Touch！若未 Touch 模式 5 轴句柄，Pro Tools 虽会回显但声像器与音频不会实际移动。
   - **立体声环绕/Atmos 轨道（双声像球）**：`p23=56` 仅为单声道 2D 复合入口，直接写入立体声轨道会导致声像轴错乱！立体声环绕/Atmos 轨**必须直接写入模式 5 子块中的独立声道轴句柄**（`Left Front`、`Left Front/Rear`、`Right Front`、`Right Front/Rear`、`Left Height`、`Right Height`），且注意模式 5 的 `Front/Rear` 轴采用正向编码（`0 = Rear`，`100 = Front`，与 `p23=56` 恰好相反）。
   - **单轴写入（Height / LFE / Size / Divergence）**：向模式 5 对应参数句柄包裹 `et=1` Touch 写入 `et=0, comp=1`。**互锁规则**：当 `Size > 0` 时，Pro Tools 会禁用全部 3 个 `Divergence` 轴，客户端不可静默清零 `Size`。

---

## 7. 独立运行激活、四层焦点与 `EUBM` UDP 实时电平

### 7.1 虚拟通道条分配（`NODE : 0x0014`）与可见性开关（`ENGINE : 0x006F`）

- **`0x0014 RemoteAssignSurfaces` 请求载荷**（每次为一个功能 `fn` 如 `6=volume_fader`、`63=meter_main`、`73=meter_gr` 分配）：
  ```text
  ncd = pack("!8i", loc_slot, 0, loc_slot, 1, 0, 0, 0, 0)
      + pack_utf16be("")
      + b"\x00SEQ\x00\x00\x00\x00" + b"\x00SEQ\x00\x00\x00\x00" + b"\x00\x00\x00"

  payload = pack("!I", our_node_id)
          + b"\x00SEQ" + pack("!I", 1) + pack_utf16be(f"EuDOF/Strip/{track.handle_id}/{fn}")
          + pack("!i", signed32(our_node_id))
          + pack("!IIII", pt_node_id, track.handle_id, track.handle_gen, 0)
          + pack("!IIII", our_node_id, loc_proc_id, loc_proc_gen, 0)
          + b"\x00SEQ" + pack("!I", 1) + pack("!i", fn) + ncd
          + b"\x00SEQ\x00\x00\x00\x00" + pack("!I", 0)
  ```
- **`0x0014` 本地 ID 分配规则**：`loc_proc_id` 与每个功能的 `loc_slot` 从**同一套客户端不重叠本地槽位池**中永久分配（与临时 `0x002F` 冷读槽隔离），`loc_proc_gen` 固定取 `1`。同一轨道的多个功能（如 `6`/`63`/`73`）共享同一个 `loc_proc_id`，但各自拥有独立的 `loc_slot`。
- **`0x0014` 回复解析与失败判定**（见参考向量 `assign_surface_0014_reply`）：
  - 头部 `[0:12]` 为 12 字节响应头，`[12:44]` 回显 `pt_track_handle (16B) + our_proc_handle (16B)`；
  - 从偏移 `p = 44` 开始跳过回显的 UTF-16BE 路径字符串：`p += 4 + unpack("!I", rep[p:p+4])[0]`；
  - 若 `rep[p:p+4] == b"\x00SEQ"`，跳过可选附加字节块：`p += 8 + unpack("!I", rep[p+4:p+8])[0]`；
  - 若 `rep[p:p+4] == b"\x00SEQ"` 且 `count >= 1`：
    - `r_fn = unpack("!i", rep[p+8:p+12])[0]`
    - `(_, _, _, _, meter_id, meter_gen, _, _) = unpack("!8i", rep[p+12:p+44])`
  - **失败判定**：`len(rep) < 56`、缺失 `\x00SEQ`、`count == 0`，或请求电平功能（`63`/`73`）时解得 `meter_id <= 0`，均视为该功能未分配成功。
- **`ENGINE : 0x006F`（`RemoteViaNodeProcessorSend`，116 字节 = `!29I`）**：
  - `w[0..2] = pt_node_id, track.handle_id, track.handle_gen`
  - `w[3] = our_node_id`、`w[4] = 1`、`w[7] = 3`
  - `w[10] = our_node_id`、`w[11] = 1`、`w[14] = 1`
  - **`w[15] = 0x0B (11)`（`StripVisible`）**、**`w[16] = 1`（可见/开启回推）或 `0`（隐藏/停止回推）**
  - `w[17] = loc_proc_id`、`w[18] = loc_proc_gen`

### 7.2 节点与处理器属性读写（`0x0013` / `0x0001` / `0x0004` / `0x0018` / `0x001B`）

- **写节点整数属性（`NODE : 0x0013`，68 字节，如 `0x5E=4`, `0x5F=4`）**：
  ```text
  pack("!IIIII", 0x0A, 0x0A, 1, 0, 0)
  + b"\x00SEQ" + pack("!III", 2, 0, 0)
  + b"\x00SEQ" + pack("!III", 2, attr_id, int_value)
  + b"\x00SEQ\x00\x00\x00\x00" + b"\x00SEQ\x00\x00\x00\x00"
  ```
- **写节点字符串属性（`NODE : 0x0013`，如 `0x62` UDP 地址 `"127.0.0.1:<port>"` 或 `0x4D` Attention PID）**：
  ```text
  pack("!IIIII", 0x0A, 0x0A, 1, 0, 1)
  + b"\x00SEQ" + pack("!I", 2) + pack_utf16be("") + pack_utf16be(str_value)
  + b"\x00SEQ" + pack("!III", 2, attr_id, 0)
  + b"\x00SEQ\x00\x00\x00\x00" + b"\x00SEQ\x00\x00\x00\x00"
  ```
- **属性读取 RPC**：
  - 节点字符串属性：`ATTR : 0x0001`，请求 `pack("!I", attr_id)` → 回复为 `pack_utf16be(value)`。
  - 节点整数属性：`ATTR : 0x0004`，请求 `pack("!I", attr_id)` → 回复为 `pack("!I", value)`。
  - 工程元数据 RIFF：`ATTR : 0x000A`，请求 `\x00SEQ(0) + pack("!I", 1)` → 从回复中扫描连续可打印 UTF-16BE 字符串序列（形如连续 `(0x00, 0x20..0x7E)` 字节对，长度 `>= 2` 字符）；其中包含 `/` 或以 `.ptx` 结尾的字符串为工程完整路径，其余短名称（或 `.ptx` 路径去后缀 basename）即为当前工程名。
  - 处理器字符串属性：`ENGINE : 0x0018`，请求 `pt_handle (16B) + pack("!I", attr_id)`（`3=UID`, `4=PID`, `5=UserName`）。
  - 处理器整数属性：`ENGINE : 0x001B`，请求 `pt_handle (16B) + pack("!I", attr_id)` → 回复 `pack("!Ii", val, status)`。

**四层独立焦点模型**：
1. 工程元数据：`ATTR : 0x000A`（仅工程名与路径）。
2. 轨道选中（支持多选）：通道条 `role=8`（`0x002F` 冷读选中 LED）。
3. 控台 Attention 轨：节点字符串属性 **`0x4D (77)`**（写入轨道 PID `"ProTools <id>/{GUID}"` 或 `""`，不改变轨道选中状态）。
4. Pro Tools 界面最近点击聚焦：节点字符串属性 **`0x7F (127)`**（最近点击的轨道 PID）+ 处理器整数属性 **`0x80 (128)`**（区域位掩码，如 `0x01000000` 为声像/输出窗口区域；`0x71 (113)` 为最左侧 Bank 轨道 PID）。

**与官方 `EuControl` / Avid S1 共存实测（Pro Tools 2026.4）**：
- Pro Tools 内置 `libEuCon2` 原生支持多个 EUCON 控制面节点同时在线（官方 `EuControl.app` + `MC_Client` + 物理 Avid S1 + 第三方 EuDOF 客户端可零冲突并发运行）。
- **单向跟随 S1 翻页（读 `0x71`）**：轮询读取节点属性 `0x71`（`LeftmostBankTrack`）可实时准确跟踪 Avid S1 当前最左侧 Bank/Nudge 轨，第三方控台可据此实现 `S1 + 8` 无缝右拼。
- **共存防抢页（抑写 `0x71`）**：检测到本机存在 `EuControl` 运行时，第三方客户端默认应**抑制向 `0x71` 写入**，避免与 S1 互相抢页；实测 `EuControl` 也不会因第三方写 `0x71` 而反向驱动 S1 翻页。

### 7.3 `EUBM` UDP 电平完整协议（`0x0087` + `0x008D` + `MeterFormat` + 24B UDP）

#### (A) 订阅与退订（`ENGINE : 0x0087`，单向帧）
```text
payload = pack("!I", our_node_id)
        + b"\x00SEQ" + pack("!I", len(unsub_pairs)) + join(pack("!II", mid, mgen) for unsub_pairs)
        + b"\x00SEQ" + pack("!I", len(sub_pairs))   + join(pack("!II", mid, mgen) for sub_pairs)
```
- 启动电平流程：
  1. 连接初始化时发送 `0x0013` 设置 `0x5E=4`（`SurfaceMeterAPIVersion`）与 `0x5F=4`（`ProcessorMeterAPIVersion`）；
  2. 在本机绑定**一个固定的 UDP 端口** `127.0.0.1:<udp_port>`，通过 `0x0013` 写入 `0x62 = "127.0.0.1:<udp_port>"`；
  3. 对目标轨调用 `0x0014`（`fn=63` 主表 / `fn=73` GR 表）获得 `(meter_id, meter_gen)`，并开启对应处理器的 `0x006F(w15=0x0B, w16=1)`；
  4. 发送 `0x0087` 将 `(meter_id, meter_gen)` 加入订阅列表。

#### (B) 槽位映射回调（`ENGINE : 0x008D`，`RemoteVisibilityChangedV2`）
```text
\x00SEQ + rem_cnt (u32 BE) + rem_cnt × (!II meter_id, meter_gen)
\x00SEQ + add_cnt (u32 BE) + add_cnt × (
    meter_id  (u32 BE)
    meter_gen (u32 BE)
    vis_raw   (u32 BE)   # slot_index = vis_raw & 0xFFFF（若为 0xFFFFFFFF 必须拒收并驱逐旧映射！）
    fmt_raw   (u32 BE)   # 32 位 MeterFormat 位域
    \x00SEQ + seq_len (u32 BE) + ch_map (uint8[seq_len]，每声道 1 字节索引，seq_len 即字节数)
)
```
- **`MeterFormat` 32 位位域解码与 32 档 Bucket 查表**：
  ```text
  legs         = (fmt_raw >> 27) & 0x1F
  if (fmt_raw >> 16) & 1: legs *= 2           # 双联模式（如 PEC/Direct）通道翻倍
  leg_params   = popcount(fmt_raw & 0xFF)     # 每声道参数个数（float32）
  meter_params = popcount((fmt_raw >> 12) & 0x0F)
  total_params = meter_params + leg_params * legs
  bucket       = 最小索引 b，使 METER_BUCKET_SIZES[b] >= total_params
  ```
  - **32 档 `METER_BUCKET_SIZES` 完整常量数组**：
    `[4, 8, 13, 17, 21, 25, 29, 33, 37, 42, 46, 50, 54, 58, 62, 66, 70, 74, 78, 82, 86, 90, 94, 98, 102, 106, 110, 114, 118, 122, 126, 130]`
  - 槽位内浮点布局：前 `legs × leg_params` 个 `float32` 按声道依次排列（`legs[lg][0]` 为该声道主电平 dBFS 或 GR 衰减量 dB），其后为 `meter_params` 个表级参数。

#### (C) 24 字节小端 `EUBM` UDP 数据报（`<4sBBHIHHII`）
```text
偏移  长度  类型      字段         校验与说明
──────────────────────────────────────────────────────────────────────────
0     4     char[4]   magic        必须为 "EUBM"（0x45 0x55 0x42 0x4D）
4     1     uint8     version      必须为 1（拒绝 0 或 255 等未知版本）
5     1     uint8     bucket       必须满足 0 <= bucket < 32
6     2     uint16    reserved     0
8     4     uint32    node_id      Pro Tools 的 pt_node_id（过滤非本节点包）
12    2     uint16    first_slot   起始槽位（闭区间）
14    2     uint16    last_slot    结束槽位（count = last_slot - first_slot + 1）
16    4     uint32    seq          包序号
20    4     uint32    frame        电平帧号
24    M     bytes     body         count × slot_size 字节 float32 LE + 末尾 count 字节 updated 标志
```
- **严格校验与状态分类**：
  - `slot_size = (len(body) - count) // count`，必须满足 `(len(body) - count) % count == 0` 且 `slot_size > 0` 且 `slot_size % 4 == 0`。
  - **多段合并与单调去重**：同一 `bucket` 常分拆为多个 `[first_slot..last_slot]` 包发送；按 `(bucket, slot_index)` 合并，仅接受 `(frame, seq)` 严格大于上一帧的更新（忽略重复与乱序帧）。
  - **显式读数状态**：`invalid_nonfinite`（任一 float 为 `NaN/±Inf`）、`truncated`（浮点数量不足）、`sentinel_uninitialized`（主读数 `<= -999.0`，如 `-1e19`）、`stale`（`updated == 0`）、`silence_floor`（`updated == 1` 且 `<= -143.9 dBFS`）、`ok`（有效实时信号）、`slot_missing` / `unmapped_008d`。

---

## 8. 生产级客户端工程铁律与能力边界

### 8.1 十条生产级长跑铁律（避坑指南）

1. **每轨持久化复用 `0x0014` 处理器**：切勿在每次 Bank 翻页时重复调用 `0x0014`！同连接同工程内每轨仅首次分配一次 `(local_proc_id, fader_local_slot, functions)`，后续翻页**仅发 `0x006F(w15=0x0B, w16=1/0)`**，可防止翻页延迟随次数线性漂移（64 轨实测可稳定维持亚毫秒级本地分发）。
2. **固定本机 UDP 端口 + 复用电平订阅**：实机验证 Pro Tools 在 `0x0087` 订阅活跃期间**不支持直接热切 UDP 端口**（旧端口仍继续收包，新端口可能收 0 包）。每个连接世代应固定绑定 1 个 UDP 端口，并按 `(session, track_hid, track_gen, fn)` 复用 `0x0014` 指派与 `0x0087` 订阅；若必须迁移端点，须严格执行「`0x0087` 退订 → 等 `0x008D` 移除 → `0x0013` 改 `0x62` → 重新 `0x0087` 订阅 → 等新 `0x008D` 映射」。
3. **本地槽位池隔离与冷读必退订**：严格区分长期订阅槽（永久保留直至释放或断连）与临时冷读槽（`finally` 强制 `0x0088` 解绑；解绑失败或同连接受污染则隔离该槽永不复用），回卷分配器必须跳过活跃与隔离槽位，杜绝僵尸回调与撞轨。
4. **拓扑变更（`0x0015`）后的长期订阅治理**：收到 `0x0015` 突发后先防抖 `150–300 ms`，再通过 `0x000A` 与 `0x0002` 区分「同工程增删/重排轨道」与「切换工程」：若工程名/路径已变化、与旧轨 GUID 交集为空或清理旧槽失败，直接执行干净重连；若为同工程变更，切勿只清空本地登记表而不处理 Pro Tools 端仍活跃的旧处理器槽（否则重注册后同一轨会收到双份自动化回调），应按 `(guid, handle_id, handle_gen)` 迁移仍有效绑定并向已消失旧槽发 `0x006F(w15=0x0B, w16=0)`，且绝不用新工程连接释放旧工程句柄。
5. **多维度句柄安全与多步写入提交前复核**：句柄对象绑定 `(client_id, conn_epoch, session_gen, track_hid, track_gen)`；入口在锁内先确保连接就绪再验句柄，多步写入（插件装卸、路由确认、Touch 写入）在发送最终确认帧前应二次复核 `session_gen`，中途失效立即中止不盲重放。
6. **硬件 Touch 必须成对包裹并防悬挂**：推子/自动化/旋钮/2D-3D 声像写入必须包裹 `et=1` Touch；退出或异常时自动释放所有未松开的 Touch。
7. **路由与录音待命兼容**：Send 分配期间必须应答 `0x0045`；若仍发生 RPC 超时，严禁盲目重发步进，应重连后回读列表。处于 Record Arm 状态时 Pro Tools 会限制自动化模式切换/上报，UI 须以实读为准。
8. **重连轮换节点 ID**：同一客户端重连时轮换 `our_node_id`，避免 Pro Tools 将新连接与正在关闭的旧 mDNS 节点混淆。
9. **原生进程内 mDNS 与多节点共存**：优先使用操作系统原生进程内 Bonjour API（如 macOS `<dns_sd.h>` `DNSServiceRegister`），杜绝外部 `dns-sd` 孤儿进程残留导致 Pro Tools EUCON 闪红灯；`node_num` 避开 Avid 官方 `pid * 10` 区间，并在检测到 `EuControl` 时默认抑制 `0x71` 写入。
10. **回调线程与端口轮换防死锁**：Pro Tools 重启时会更换本地 EuDOF 监听端口；断线重建时须用独立原子状态标志（如 `conn_active`）通知回调/保活/UDP 线程退出，并在 `poll()` 循环中显式处理 `POLLNVAL | POLLERR | POLLHUP`，防止关闭监听套接字后 `join()` 永久卡死。

### 8.2 能力全景与版本边界（Pro Tools Studio 2026.4 实测）

| 功能域 | 支持程度 | 边界与说明 |
|---|---|---|
| 会话与不限轨数轨道树 | **完整支持** | 稳定 GUID、类型、完整中文/Unicode 轨名、ARGB 颜色、实时改名/改色/增删事件 |
| 实时混音、推子与自动化 | **完整支持** | 1024 级高精度 dB 推子、Touch、Mute/Solo/Select/RecArm/InputMon、6 种自动化模式、任意轨（含未选中/远端轨）实时自动化回推 |
| 实时 `EUBM` 电平表 | **完整支持（主表 + GR）** | ~50 Hz dBFS 主表（自动随 *Pre-Fader Metering* 切换推子前/后）与动态插件 GR 表（`p23=73`）；`p23=111` 为 Ultimate/HDX 专属 PEC/Direct 表 |
| 5.1 & 7.1.2 环绕声/Atmos 声像 | **完整支持** | `Front`/`Front-Rear`/`Height`/`LFE`/`Size`/`Divergence`；2D `p23=56` 需 Touch 模式 5 轴；`Size > 0` 禁用 Divergence |
| AAX 插件与 I/O、Send 路由 | **完整支持** | 全量已装插件目录浏览、无界面挂载/替换/卸载、300+ 参数实时读写、旁通与窗口开关、Input/Output/Send A–J 路由与电平 |
| 走带、四层焦点与 1,211 命令 | **完整支持** | 走带控制与严格灯态冷读、四层独立焦点、1,211 条全局命令（见 [`catalog/`](catalog/)）；部分命令依赖宿主版本（Ultimate/HDX）或当前窗口焦点 |
| 音频 DSP 流 / 官方硬控台固件 | **不在协议范围** | 仅覆盖控制、元数据与电平表平面，不传输 PCM 音频流；不涉及 S1/S3/S6 屏幕固件或 XMON 监听硬件 |

---

## 9. 全部 35 条操作码总表与 22 组参考测试向量

### 9.1 全部 35 条已验证操作码总表

完整机器可读版本见 [`schema/constants.json`](schema/constants.json) 与 [`schema/opcodes.csv`](schema/opcodes.csv)。

| 方向 | 模式 | `iface` | `meth` | `kind` | 名称与核心用途 |
|---|---|---|---:|---:|---|
| `client → pt` | RPC | `0x967A2F2C` | `0x0001` | `2` | `GetNodeInfo`：发送 `00000000`，前 4 字节返回 `pt_node_id` |
| `client → pt` | RPC | `0x967A2F2C` | `0x0002` | `2` | `GetRootObjects`：空载荷，返回全部顶层根句柄（轨道 + 命令根） |
| `client → pt` | RPC | `0x967A2F2C` | `0x000B` | `2` | `AttachToNode`：挂载客户端节点并触发 Pro Tools 反向连入回调端口 |
| `client → pt` | 单向 | `0x967A2F2C` | `0x0013` | `2` | `SetNodeAttribute`：写节点整数（`0x5E`/`0x5F=4`）或字符串属性（`0x62` UDP / `0x4D` Attention） |
| `client → pt` | RPC | `0x967A2F2C` | `0x0014` | `2` | `RemoteAssignSurfaces`：在轨道上分配虚拟通道条与功能（`6`/`63`/`73`），返回 `meter_id/gen` |
| `client → pt` | 单向 | `0x967A2F2C` | `0x0018` | `2` | `ClientKeepalive`：4B `our_node_id` 保活心跳（每 `4.0 s`） |
| `pt → client` | 回调 RPC | `0x967A2F2C` | `0x0012` | `2` | `RemoteGetSurfaceInfo`：**必答 56B** 控制面能力响应 |
| `pt → client` | 回调 RPC | `0x967A2F2C` | `0x0015` | `2` | `TopologyRebuildSync`：增删轨/切工程就绪轮询，**必答 8B `00000001 00000000`** |
| `pt → client` | 回调推送 | `0x967A2F2C` | `0x0018` | `2` | `ServerHeartbeat`：Pro Tools 周期心跳突发（~6 s） |
| `client → pt` | RPC | `0x2C390D58` | `0x0001` | `1` | `RemoteGetStringAttributeByIntW`：读节点字符串属性（`0x4D`/`0x71`/`0x7F`） |
| `client → pt` | RPC | `0x2C390D58` | `0x0004` | `1` | `RemoteGetIntAttributeByInt`：读节点整数属性 |
| `client → pt` | RPC | `0x2C390D58` | `0x000A` | `1` | `RemoteGetAllAttributesForOneObjectRIFF`：读工程元数据字符串（名称与路径） |
| `pt → client` | 回调 RPC | `0x2C390D58` | `0x0004` | `1` | `TrackListMutationSync`：拓扑变更同步，**必答 8B `00000000 00000000`** |
| `client → pt` | RPC | `0xC4BD3600` | `0x0018` | `3` | `RemoteViaNodeGetStringAttributeByIntW`：读处理器字符串属性（`3=UID`/`4=PID`/`5=UserName`） |
| `client → pt` | RPC | `0xC4BD3600` | `0x001B` | `3` | `RemoteViaNodeGetIntAttributeByInt`：读处理器 `uint32` 属性（`0x80` 界面点击区域） |
| `client → pt` | RPC | `0xC4BD3600` | `0x0021` | `3` | `GetPropertyBag`：读根处理器 TLV 属性包（GUID、类型、ARGB 颜色） |
| `client → pt` | RPC | `0xC4BD3600` | `0x002A` | `3` | `EnumerateLeafControls`：枚举命令文件夹下的叶子命令控件 |
| `client → pt` | RPC | `0xC4BD3600` | `0x002B` | `3` | `GetSubblockParamCount`：查询插件/声像/路由子块参数数量 |
| `client → pt` | RPC | `0xC4BD3600` | `0x002F` | `3` | `BindControl`：绑定控件并冷读当前值/文本/灯态 |
| `client → pt` | RPC | `0xC4BD3600` | `0x0041` | `3` | `BindParamBlock`：批量绑定子块参数槽位（含名称、初值、`tsil_id` 及 I/O 内联列表） |
| `client → pt` | 单向 | `0xC4BD3600` | `0x0046` | `3` | `SendControlEvent / SetSurfaceAttr`：116B 写值、Touch、脉冲、激活 `0x0C`、窗控 `0x50` |
| `client → pt` | RPC | `0xC4BD3600` | `0x0057` | `3` | `ResolveSubblock`：解析动态子块（`0..8` 模式或插槽/菜单项，支持 `0x42` 重试） |
| `client → pt` | RPC | `0xC4BD3600` | `0x0067` | `3` | `EnumerateChildren`：枚举子控件 `(name, handle, role, nt, p23)` |
| `client → pt` | 单向 | `0xC4BD3600` | `0x006F` | `3` | `RemoteViaNodeProcessorSend`：116B 写处理器属性（`w15=0x0B` 虚拟通道条可见性） |
| `client → pt` | 单向 | `0xC4BD3600` | `0x0087` | `3` | `SubscribeMeters`：订阅或退订 `EUBM` UDP 电平句柄列表 |
| `client → pt` | 单向 | `0xC4BD3600` | `0x0088` | `3` | `UnbindControl`：32B 解绑控件槽位，停止回调推送 |
| `pt → client` | 回调推送 | `0xC4BD3600` | `0x0000` | `3` | `TSILParameterUpdates`：`TSIL/leanhean` 实时旋钮与插件参数值/文本推送 |
| `pt → client` | 回调 RPC | `0xC4BD3600` | `0x0007` | `3` | `RemoteTransferTable`：握手下发 17 张数值表，**必答 4B `00000000`** |
| `pt → client` | 回调 RPC | `0xC4BD3600` | `0x0045` | `3` | `SubblockRebuildSync`：Send/子块重建同步（196B/124B），**必答 4B `00000000`** |
| `pt → client` | 回调推送 | `0xC4BD3600` | `0x0046` | `3` | `ControlFeedbackEvent`：116B 实时推子（`prim=0`）/ 旁通灯（`prim=8`）回调 |
| `pt → client` | 回调 RPC | `0xC4BD3600` | `0x004D` | `3` | `SurfaceFreezeSync`：控制面就绪同步，**必答 8B `00000001 00000000`** |
| `pt → client` | 回调 RPC | `0xC4BD3600` | `0x0072` | `3` | `ScaleSync`：刻度同步通知，**必答 4B `00000000`** |
| `pt → client` | 回调推送 | `0xC4BD3600` | `0x007D` | `3` | `TrackColorChanged`：116B 轨道颜色 ARGB 变更推送 |
| `pt → client` | 回调 RPC | `0xC4BD3600` | `0x0083` | `3` | `ScaleSyncSecondary`：辅助刻度同步通知，**必答 4B `00000000`** |
| `pt → client` | 回调推送 | `0xC4BD3600` | `0x008C` | `3` | `TransportClockTick`：8B 走带时钟 tick |
| `pt → client` | 回调推送 | `0xC4BD3600` | `0x008D` | `3` | `RemoteVisibilityChangedV2`：V2 电平槽位增量移除/新增映射（含 `MeterFormat`） |

### 9.2 全链路 22 组参考测试向量索引

[`vectors/reference_vectors.json`](vectors/reference_vectors.json) 提供了 **22 组**经过代码实测校验的脱敏十六进制向量（示例节点 `pt_node_id = 0x11223344`、`our_node_id = 0x55667788`），可直接用于任意语言客户端的编解码单元测试（注意：每条向量均独立自洽，例如 `#16` 测 `bucket=0`、`#17` 测 `bucket=1`，二者并非配对帧）：

| # | 向量 ID | 层级 / 方法 | 字节数 | 校验目标 |
|---:|---|---|---:|---|
| 1 | `keepalive_0018_full_frame` | 完整 TCP 帧 `0x0018` | 24 B | 20B 大端帧头 + 4B 节点保活载荷 |
| 2 | `attach_to_node_000b_request` | `0x000B` 请求 | 220 B | Bonjour 实例名 + 双 GUID + `our_node_id` + `"Artist"` + `"Any"` |
| 3 | `surface_info_0012_reply` | `0x0012` 回调回复 | 56 B | 握手必填 4×空 `\x00SEQ` 回复 |
| 4 | `property_bag_0021_reply` | `0x0021` 回复 | 132 B | 外大端 `\x00SEQ` + 内小端 TLV（GUID / Audio / ARGB） |
| 5 | `bind_control_002f_request` | `0x002F` 请求 | 182 B | 推子控件绑定（`nt=2, p23=6, slot=0x0402`） |
| 6 | `unbind_control_0088_request` | `0x0088` 请求 | 32 B | 控件槽位解绑 |
| 7 | `transport_lamp_on_002f_record` | `0x002F` 内部块 | 92 B | 走带 Play 亮灯（`tag=2, val=1, owner=571, UUID`） |
| 8 | `fader_unity_write_0046_payload` | `0x0046` 出站 | 116 B | 推子写入 `0.0 dB`（`index=767, comp=1, et=0`） |
| 9 | `resolve_subblock_0057_request` | `0x0057` 请求 | 84 B | 解析 `Inserts (mode=0)` 子块 |
| 10 | `tsil_knob_updates_0000_callback` | `0x0000` 回调 | 108 B | `TSIL/leanhean` 双条目（`0x0BADF00D` 浮点 `0.5` + 文本 `"5.99 kHz"`） |
| 11 | `assign_surface_0014_request` | `0x0014` 请求 | 169 B | 虚拟通道条分配（`fn=63 meter_main`） |
| 12 | `strip_visible_on_006f_payload` | `0x006F` 出站 | 116 B | 虚拟通道条可见性开启（`w15=0x0B, w16=1`） |
| 13 | `node_attr_int_0013_meter_v4` | `0x0013` 出站 | 68 B | 节点整数属性 `0x5E = 4`（`SurfaceMeterAPIVersion`） |
| 14 | `node_attr_str_0013_udp_addr` | `0x0013` 出站 | 98 B | 节点字符串属性 `0x62 = "127.0.0.1:49152"` |
| 15 | `subscribe_meters_0087_request` | `0x0087` 出站 | 28 B | 订阅 1 路电平句柄 `(600, 2)` |
| 16 | `meter_map_008d_callback` | `0x008D` 回调 | 49 B | 独立向量：移除 `(500, 1)` + 新增 `(600, 2)` 槽 4、`bucket=0` |
| 17 | `eubm_single_slot_minus30dbfs` | `EUBM` UDP 包 | 57 B | 独立向量：24B 小端包头 + `bucket=1`（32B/槽）槽 2 `-30.0 dBFS` |
| 18 | `transfer_table_0007_callback` | `0x0007` 回调 | 172 B | 数值表下发（含 4B 填充 + `\x00SEQ` + 2 条 dB 映射） |
| 19 | `enum_children_0067_reply` | `0x0067` 回复 | 114 B | 通道条子控件枚举（`Volume role=0` + `Rec role=10`，含 12B 尾部） |
| 20 | `bind_param_block_0041_request` | `0x0041` 请求 | 474 B | Capture-21 精确 2 槽位参数块批量绑定请求 |
| 21 | `bind_param_block_0041_reply` | `0x0041` 回复 | 409 B | 参数块回复（含 `tsil_id=42`、初值 `"5.99 kHz"`、UTF-16LE 名称与内联 Bus 列表） |
| 22 | `assign_surface_0014_reply` | `0x0014` 回复 | 136 B | 通道条分配回复（12B 头 + 32B 句柄 + 路径 + `fn=63, meter_id=600, meter_gen=2`） |
