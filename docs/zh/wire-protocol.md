# Pro Tools 原生 EuDOF（TCP）与 EUBM（UDP）线协议规范

[English](../en/wire-protocol.md) | **简体中文**

> **适用范围**：Pro Tools 本地回环协议 `EuDOF`（TCP）与 `EUBM`（UDP）的二进制参考规范（基于 macOS / Pro Tools Studio 2026.4 实测）。如需先了解整体架构与连接流程，请阅读[架构模型与连接生命周期](architecture-and-lifecycle.md)；字节级校验向量见[字节级参考测试向量](wire-vectors.md)。

---

## 1. 服务发现与回调注册（mDNS / Bonjour）

- **Pro Tools 服务端点**：只要在 Pro Tools 的 *Setup → Peripherals → Ethernet Controllers* 中勾选 **Enable EUCON**，内置 `libEuCon2` 就会直接在 `127.0.0.1` 广播 `_eucon_proxy._tcp.local.`——即使 `EuControl` 和 `MC_Client` 均已关闭。
- **启动行为说明**：勾选 EUCON 后，Pro Tools 启动时会拉起一次 `MC_Client`；手动终止 `MC_Client` 后不会自动拉起，Pro Tools 仍继续直接提供 `_eucon_proxy._tcp` 服务。
- **客户端回调注册**：
  1. 在 `127.0.0.1:<cb_port>` 上监听本地 TCP 端口。
  2. 通过 Bonjour 注册 `_eucon._tcp.local.` 服务，实例名为 `EUCON_Node_Browser <HOST_MAC> <node_num>`，端口为 `<cb_port>`，TXT 记录包含：
     `EuCon_BE_Ver=2`、`Host_ID=<HOST_MAC>`、`IP_Address=127.0.0.1`、`NET_ADDR=127.0.0.1:<cb_port>`、`ORB=<node_num>`、`RP=<cb_port+1>`。
  3. 断开连接时务必清理 mDNS 广播。

---

## 2. EuDOF TCP 帧格式、核心接口与保活

### 2.1 20 字节大端帧头

```text
偏移    长度  类型     字段
0       4     uint32  frame_len   本 4 字节之后的剩余帧长度（合法范围：16 .. 16,777,216）
4       4     uint32  obj         目标对象 ID
8       4     uint32  iface       接口 ID
12      4     uint32  flags       请求/单向帧为 0x00000000；回复帧原样回显
16      2     uint16  meth        方法操作码
18      2     uint16  kind        接口类型编号
20      N     bytes   payload     有效载荷，N = frame_len - 16
```

### 2.2 三大核心接口（`obj`、`iface`、`kind`）

| 语义角色 | `obj` | `iface` | `kind` | 职责范围 |
|---|---:|---:|---:|---|
| Engine / Processor | `0x00000010` | `0xC4BD3600` | `3` | 控件绑定、事件收发（`0x0046`）、参数块（`0x0041`）、处理器属性（`0x006F`、`0x001B`）、电平映射（`0x008D`） |
| Node / Lifecycle | `0x000002CD` | `0x967A2F2C` | `2` | 握手（`0x0001`、`0x0002`、`0x000B`）、节点属性写入（`0x0013`）、通道条分配（`0x0014`）、拓扑重建（`0x0015`）、保活（`0x0018`） |
| Session / Attribute | `0x000004C2` | `0x2C390D58` | `1` | 节点字符串属性读取（`0x0001`）、整数属性读取（`0x0004`）、RIFF 工程元数据（`0x000A`）、入站拓扑同步（`0x0004`） |

### 2.3 传输层安全规范
- **流式帧组装**：支持任意 TCP 拆包粒度，并在 `socket.timeout` 时保留已接收的半帧缓冲；对 `frame_len < 16` 或 `> 16 MiB` 立即报错；在流尾出现截断帧时抛出 EOF 错误。
- **RPC 校验与污染隔离**：同一 Socket 的写入必须加锁串行化；每次 RPC 严格校验回包 `(reply.iface, reply.meth)` 与请求一致；一旦出现失配、超时或 EOF，立即将当前连接时代标记为失效（tainted），要求完整重连后再通信。
- **客户端主动保活（`0x967A2F2C : 0x0018`）**：使用单调时钟每 `4.0 s` 发送一次 `payload = pack("!I", our_node_id)`，防止 Pro Tools 在空闲约 23–27 秒后切断回调通道。

---

## 3. 握手流程与必须应答的入站回调

### 3.1 出站连接握手（`客户端 -> Pro Tools`）
1. `0x967A2F2C : 0x0002`（`GetNodeInfo`）→ 获取 `pt_node_id`
2. `0x967A2F2C : 0x0001`（`GetRootProcessor`）→ 获取根处理器句柄 `(pt_node_id, hid, gen, flags)`
3. `0x967A2F2C : 0x000B`（`AttachToNode`）→ Pro Tools 主动反向连接本地回调端口 `127.0.0.1:<cb_port>`
4. `0x967A2F2C : 0x0013` → 写入节点整数属性 `0x5E = 4` 与 `0x5F = 4`（冷启动开启 V2 电平表必需，见 §4.2）

### 3.2 必须同步应答的入站回调（`Pro Tools -> 客户端`）

| 接口（`iface`） | 方法（`meth`） | `kind` | 用途 | 必须回复的载荷 |
|---|---:|---:|---|---|
| `0x967A2F2C` | `0x0012` | `2` | `RemoteGetSurfaceInfo` | 56 字节：`20×0x00` + `4×("\x00SEQ" + 0x00000000)` + `4×0x00` |
| `0xC4BD3600` | `0x0007` | `3` | `RemoteTransferTable`（17 张数值表） | `00000000`（4 字节） |
| `0xC4BD3600` | `0x0045` | `3` | 子块/路由重建同步（如 Send 分配时触发，已观测 196B / 124B 载荷） | `00000000`（4 字节；不回复会导致 PT 卡顿约 6 秒） |
| `0xC4BD3600` | `0x0072`、`0x0083` | `3` | 刻度与同步通知 | `00000000`（4 字节） |
| `0xC4BD3600` | `0x004D` | `3` | 控制面冻结 / 就绪确认 | `00000001 00000000`（8 字节） |
| `0x2C390D58` | `0x0004` | `1` | 轨道列表变更同步 | `00000000 00000000`（8 字节：`value=0, status=0`；仅回 4 字节会被 PT 静默踢掉节点） |
| `0x967A2F2C` | `0x0015` | `2` | 节点拓扑重建就绪轮询 | `00000001 00000000`（8 字节：`ready=1, status=0`；仅回 4 字节会踢掉节点，回 `(0,0)` 会每 500 ms 无限轮询） |

---

## 4. 独立运行必需的两步激活

### 4.1 虚拟通道条可见性宣告（`0x0014` + `0xC4BD3600 : 0x006F w15=0x0B`）
1. 先通过 `0x967A2F2C : 0x0014`（`RemoteAssignSurfaces`）在目标轨道根句柄上分配虚拟通道条 `(local_proc_id, local_proc_gen)`，并请求功能（如 `6=volume_fader`、`63=meter_main`、`73=meter_gr`）。
2. 向该轨道根句柄发送 116 字节的 `0xC4BD3600 : 0x006F`（`RemoteViaNodeProcessorSend`，29 个大端 `uint32`）：
   - `w[0..2]` = `(pt_node_id, track.handle_id, track.handle_gen)`
   - `w[3] = our_node_id`、`w[4] = 1`、`w[7] = 3`
   - `w[10] = our_node_id`、`w[11] = 1`、`w[14] = 1`
   - **`w[15] = 0x0B (11)`（`StripVisible`）**、**`w[16] = 1`（开启）或 `0`（关闭）**
   - `w[17] = local_proc_id`、`w[18] = local_proc_gen`
3. 生效后即可在完全无 `EuControl` 与硬件的情况下，收到任意轨道（含未选中、超 8 轨如第 9/25 轨）的实时 `0x0046` 自动化推子回调；断连时应补发 `w[16] = 0`。

### 4.2 Meter API Version 4 协议协商（`0x967A2F2C : 0x0013`）
通过 `0x967A2F2C : 0x0013` 写入两个节点整数属性：
- **`0x5E (94) = 4`**（`SurfaceMeterAPIVersion`）
- **`0x5F (95) = 4`**（`ProcessorMeterAPIVersion`）

可将冷启动后的 Pro Tools 从旧版 `0x0085 (vis_handle = 0xFFFFFFFF)` 立即切换为 V2 `0x008D`（`RemoteVisibilityChangedV2`）与实时校准 `EUBM` UDP 电平流。

---

## 5. 属性 ID、数值表与处理器角色速查表

### 5.1 已实证的节点与处理器属性

| 属性 ID（十六进制 / 十进制） | 作用域 | 类型 | 含义 | 访问方式 |
|---|---|---:|---|---|
| `0x4D` (77) | 节点 | 字符串 | Attention 焦点轨 PID（`"ProTools <id>/{GUID}"` 或 `""`） | 写 `0x967A2F2C:0x0013` / 读 `0x2C390D58:0x0001` |
| `0x5E` (94) | 节点 | 整数 | `SurfaceMeterAPIVersion`（设为 `4`） | 写 `0x967A2F2C:0x0013` |
| `0x5F` (95) | 节点 | 整数 | `ProcessorMeterAPIVersion`（设为 `4`） | 写 `0x967A2F2C:0x0013` |
| `0x62` (98) | 节点 | 字符串 | UDP `EUBM` 接收地址（`"127.0.0.1:<udp_port>"`） | 写 `0x967A2F2C:0x0013` |
| `0x71` (113) | 节点 | 字符串 | 当前 Bank 最左侧轨道 PID | 读 `0x2C390D58:0x0001` |
| `0x7F` (127) | 节点 | 字符串 | Pro Tools 界面最近点击聚焦的轨道 PID | 读 `0x2C390D58:0x0001` |
| `0x80` (128) | 处理器 | 整数 | 界面点击聚焦的区域/槽位位掩码（如 `0x01000000` = Pan） | 读 `0xC4BD3600:0x001B` |
| `3` / `4` / `5` | 处理器 | 字符串 | 轨道 GUID `{...}` / 持久化 ID / 显示名称 | 处理器字符串属性 |
| `80` (`0x50`) | 处理器 | 整数 | `AttrShowPlugin`（请求打开/关闭插件窗口） | 处理器整数属性 |

### 5.2 核心数值表 GUID（握手时经 `0x0007` 下发）
- 音量推子 dB 映射表（`0..1023`）：`5EF48E91-6EBF-4440-B16A-D1AA4B886619`
- 立体声声像 L/R 映射表：`0D099843-9340-491D-9AD5-E34222A1D513`
- 自动化模式表（`0..5`：Off、Read、Write、Touch、Latch、Touch/Latch）：`EBB4EC46-8306-4D7E-A745-7C857D8F27D3`

### 5.3 功能路由器子块模式（`p23 = 21`）
`0=Inserts`、`1=Input`、`2=Dynamics`、`3=EQ`、`4=Sends`、`5=Pan`、`6=Groups`、`7=Output`、`8=HEAT`。

### 5.4 已实证的 `p23` 控件与电平角色
| `p23` | 角色名称 | `p23` | 角色名称 |
|---:|---|---:|---|
| `1` | `track_name` | `28` | `sends_block` |
| `2` | `input_routing` | `39` | `inserts_bypass_category` |
| `3` | `output_routing` | `40` | `dynamics_bypass_category` |
| `4` | `track_number` | `41` | `eq_bypass_category` |
| `5` | `channel_format` | `56` | `panner_2d_xy`（编码 `y * 101 + x`，`0..100`） |
| `6` | `volume_fader` | `60` | `fader_active` |
| `7` | `input_monitor` | `63` | `meter_main`（随 *Pre-Fader Metering* 切换） |
| `9` | `solo` | `73` | `meter_gr`（动态插件压缩量，`legs[0]`） |
| `10` | `select` | `80` | `meter_scale` |
| `12` | `record_led` | `100` | `record_arm` |
| `14` | `automation_mode` | `111` | `meter_pec_direct`（仅 Ultimate / HDX 有效） |
| `21` | `function_router` | `27` | `inserts_block` |

### 5.5 通道条 `0x0067` 槽位角色与事件类型
- **槽位角色**：`0=推子/Mute`、`7=Solo`、`8=Select`、`9=RecordLED`、`10=RecordArm`、`15=InputMonitor`、`18=AutoStatus`、`19=AutoMode`、`35=InsertsOn`、`36=EQOn`、`37=DynamicsOn`。
- **控件事件类型（`0x0046` 中 `w6`）**：
  - `event_type = 0`：数值写入或脉冲触发（Solo、Select、InputMonitor、声像值、RecordArm 直接 `0/1`）
  - `event_type = 1`：硬件 **Touch**（`val = 1` 按下触摸，`val = 0` 松开触摸）
  - `event_type = 7`：Mute 脉冲切换（先 `1` 后 `0`）

---

## 6. `0x002F` 冷读解码规则

`0x002F`（`BindControl`）回复帧包含若干 `\x00SEQ` 长度前缀块：
- **推子冷读（`0..1023`）**：定位 UTF-16LE 编码的 `VT_VOLUME_DB`（72 字节），其紧邻前 12 字节为小端 `<HHII`：`(tag=2, index, ctrl_id>0, nchars=36)`。
- **走带指示灯（`Play`、`Stop`、`Play/Stop`）**：扫描 `\x00SEQ` + 大端 `size >= 84` + 小端 `<HHII (tag, val, owner, chars)` + 72 字节 UTF-16LE UUID；要求 `tag == 2`、`owner == handle_id`、`chars == 36`、`val ∈ {0, 1}` 且 UUID 合法；若同一回复中出现互相冲突的重复记录，必须判为 `unknown/None`。
- **通道条选中灯（`role=8, prim=1`）**：结构体布局相同，但 `owner` 为该 LED 原语自身 ID 而非父控件 `handle_id`；当且仅当存在唯一一致的 `val ∈ {0, 1}` 合法记录时返回布尔值。

---

## 7. `EUBM` UDP 音频电平协议

### 7.1 `0x008D`（`RemoteVisibilityChangedV2`）映射结构
- 第一段 `\x00SEQ`：被移除的 `(meter_id, gen)` 列表（`!II`）。
- 第二段 `\x00SEQ`：新增条目数组，每条以 `!IIII` 开头：
  - `meter_id`、`gen`
  - `slot_word`：`(bucket << 16) | slot_index`
  - `fmt_raw`：32 位 `MeterFormat`（`legs = (fmt >> 27) & 0x1F`，若第 16 位为 1 则通道数翻倍）
  - 紧随其后为一段 `\x00SEQ` 声道描述字节数组。

### 7.2 24 字节小端 `EUBM` UDP 包头（`<4sBBHIHHII`）

```text
偏移    长度  类型       字段
0       4     char[4]   magic       固定 "EUBM"（0x45 0x55 0x42 0x4D）
4       1     uint8     version     协议版本号（1）
5       1     uint8     bucket      电平桶编号（对应 0x008D 的高 16 位）
6       2     uint16    reserved    0
8       4     uint32    node_id     Pro Tools 的 pt_node_id（用于过滤非本节点包）
12      2     uint16    first_slot  本包覆盖的起始槽位（闭区间）
14      2     uint16    last_slot   本包覆盖的结束槽位（槽位数 count = last - first + 1）
16      4     uint32    seq         包序号
20      4     uint32    frame       电平帧计数器
```

### 7.3 包体结构、多段合并与显式状态分类
- **包体**：连续 `count` 个槽位，每槽占 `slot_size` 字节（`slot_size = (len(body) - count) / count`，必须满足 `slot_size % 4 == 0`），内含 `slot_size / 4` 个小端 `float32` 电平值；包尾紧跟 `count` 个 1 字节 `updated` 标志位（`0` 或 `1`）。
- **多段合并**：Pro Tools 常把同一个 `bucket` 拆成多个不同 `[first_slot..last_slot]` 区间的 UDP 包发射；接收端应按 `(bucket, slot_index)` 合并，并仅保留 `(frame, seq)` 最大的最新读数。
- **显式读数状态**：
  - `sentinel_uninitialized`：主读数 `<= -999.0`（如 `-1.0e19` 未初始化哨兵值）
  - `stale`：数值在合法区间，但尾部 `updated == 0`
  - `silence_floor`：`updated == 1` 且读数 `<= -143.9 dBFS`
  - `ok`：`updated == 1` 且为高于底噪的有效实时信号
  - `slot_missing` / `unmapped_008d`：尚未收到对应槽位包或未建立 `0x008D` 映射
