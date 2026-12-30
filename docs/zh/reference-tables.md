# 完整操作码总表与全局命令目录

[English](../en/reference-tables.md) | **简体中文**

本页汇总了仓库中附带的机器可读协议常量表与 Pro Tools 全量全局命令目录：

- **全量协议常量与操作码（JSON）**：[`schema/constants.json`](../../schema/constants.json) — 可直接用于 C++、Rust、Go、Python、Swift、TypeScript 的枚举与结构生成
- **平面操作码总表（CSV）**：[`schema/opcodes.csv`](../../schema/opcodes.csv)
- **全部 1,211 条全局命令目录（JSON / CSV）**：[`catalog/global_commands_pt2026_4.json`](../../catalog/global_commands_pt2026_4.json) | [`catalog/global_commands_pt2026_4.csv`](../../catalog/global_commands_pt2026_4.csv)

---

## 1. EuDOF 全部 35 条核心操作码总表

### Node / 生命周期接口（`obj=0x000002CD`，`iface=0x967A2F2C`，`kind=2`）

| 方向 | 模式 | 方法码 | 名称 | 用途说明 |
|---|---|---:|---|---|
| `client → pt` | RPC | `0x0001` | `GetRootProcessor` | 查询 Pro Tools 根处理器句柄与 `pt_node_id` |
| `client → pt` | RPC | `0x0002` | `GetRootObjects` | 枚举所有顶层根对象句柄（轨道、全局命令根） |
| `client → pt` | RPC | `0x000B` | `AttachToNode` | 挂载客户端节点并触发 Pro Tools 反向建立回调 TCP 连接 |
| `client → pt` | 单向 | `0x0013` | `SetNodeAttribute` | 写入节点整数/字符串属性（`0x5E/0x5F=4` V2 电平、`0x62` UDP 地址、`0x4D` Attention） |
| `client → pt` | RPC | `0x0014` | `RemoteAssignSurfaces` | 在轨道上分配虚拟通道条与所需功能（`6=推子`、`63=主表`、`73=GR 表`） |
| `client → pt` | 单向 | `0x0018` | `ClientKeepalive` | 客户端周期保活心跳（4B `our_node_id`，建议每 `4.0 s` 发送） |
| `pt → client` | 回调 RPC | `0x0012` | `RemoteGetSurfaceInfo` | 握手查询；**必须回复** 56 字节控制面信息载荷 |
| `pt → client` | 回调 RPC | `0x0015` | `TopologyRebuildSync` | 增删轨道/切工程拓扑就绪轮询；**必须回复** 8 字节 `00000001 00000000` |
| `pt → client` | 回调推送 | `0x0018` | `ServerHeartbeat` | Pro Tools 服务端周期心跳突发（约 6 秒一组） |

### Session / 属性接口（`obj=0x000004C2`，`iface=0x2C390D58`，`kind=1`）

| 方向 | 模式 | 方法码 | 名称 | 用途说明 |
|---|---|---:|---|---|
| `client → pt` | RPC | `0x0001` | `RemoteGetStringAttributeByIntW` | 读取节点 UTF-16BE 字符串属性（`0x4D` Attention、`0x71` 最左 Bank、`0x7F` 点击焦点） |
| `client → pt` | RPC | `0x0004` | `RemoteGetIntAttributeByInt` | 读取节点整数属性 |
| `client → pt` | RPC | `0x000A` | `RemoteGetAllAttributesForOneObjectRIFF` | 读取工程元数据字符串（工程名称与路径） |
| `pt → client` | 回调 RPC | `0x0004` | `TrackListMutationSync` | 轨道列表变更同步；**必须回复** 8 字节 `00000000 00000000` |

### Engine / 处理器接口（`obj=0x00000010`，`iface=0xC4BD3600`，`kind=3`）

| 方向 | 模式 | 方法码 | 名称 | 用途说明 |
|---|---|---:|---|---|
| `client → pt` | RPC | `0x0018` | `RemoteViaNodeGetStringAttributeByIntW` | 读取处理器 UTF-16BE 字符串属性（`3=UID`、`4=PID`、`5=显示名`） |
| `client → pt` | RPC | `0x001B` | `RemoteViaNodeGetIntAttributeByInt` | 读取处理器 `uint32` 属性（`0x80` 界面点击聚焦区域位掩码） |
| `client → pt` | RPC | `0x0021` | `GetPropertyBag` | 读取处理器根属性包（轨道 GUID、类型、名称、颜色） |
| `client → pt` | RPC | `0x002A` | `EnumerateLeafControls` | 枚举命令文件夹下的叶子命令控件 |
| `client → pt` | RPC | `0x002B` | `EnumerateSubblockSlots` | 在 `0x0041` 绑定前查询子功能块槽位结构 |
| `client → pt` | RPC | `0x002F` | `BindControl` | 绑定控件订阅实时回调，同时冷读当前状态 |
| `client → pt` | RPC | `0x0041` | `BindParamBlock` | 绑定参数块槽位（插件、声像轴、路由选项列表） |
| `bidirectional` | 单向/推送 | `0x0046` | `ControlEvent` | 116B 控件事件：发送推子/按钮/Touch/步进/属性，接收实时自动化与指示灯回推 |
| `client → pt` | RPC | `0x0057` | `ResolveSubblockOrRoute` | 切换 `function_router` 子块模式（Inserts/Pan/Sends/IO）或提交路由变更 |
| `client → pt` | RPC | `0x0067` | `EnumerateChildren` | 枚举子控件/子目录，返回角色槽号、控件类型及 `p23` 功能号 |
| `client → pt` | 单向 | `0x006F` | `RemoteViaNodeProcessorSend` | 116B 处理器属性发送（`w15=0x0B w16=1/0` 开启/关闭独立实时自动化回推） |
| `client → pt` | 单向 | `0x0087` | `SubscribeMeters` | 为已分配的电平句柄订阅或退订 `EUBM` UDP 电平流 |
| `client → pt` | 单向 | `0x0088` | `UnbindControl` | 32B 解绑请求，停止指定本地槽位的回调推送 |
| `pt → client` | 回调推送 | `0x0000` | `TSILParameterUpdate` | 实时 `TSIL`/`leanhean` 参数值、显示字符串与轨道改名推送 |
| `pt → client` | 回调 RPC | `0x0007` | `RemoteTransferTable` | 下发 17 张内置数值映射表；**必须回复** 4 字节 `00000000` |
| `pt → client` | 回调 RPC | `0x0045` | `SubblockRebuildSync` | 路由/子块重建同步（如 Send 分配）；**必须回复** 4 字节 `00000000` |
| `pt → client` | 回调 RPC | `0x004D` | `SurfaceFreezeSync` | 控制面就绪/冻结同步；**必须回复** 8 字节 `0000000100000000` |
| `pt → client` | 回调 RPC | `0x0072` | `ScaleSync72` | 刻度/同步通知；**必须回复** 4 字节 `00000000` |
| `pt → client` | 回调推送 | `0x007D` | `TrackColorEvent` | 116B 轨道颜色变更实时推送 |
| `pt → client` | 回调 RPC | `0x0083` | `ScaleSync83` | 刻度/同步通知；**必须回复** 4 字节 `00000000` |
| `pt → client` | 回调推送 | `0x008C` | `ClockTickEvent` | 8B 走带/时钟节拍通知 |
| `pt → client` | 回调推送 | `0x008D` | `RemoteVisibilityChangedV2` | 有状态的 V2 `EUBM` 电平槽位增删映射（需先协商 Meter API V4） |

---

## 2. Pro Tools 2026.4 全局命令目录分布（共 1,211 条）

Pro Tools 在 **24 个**顶层分类下共暴露 **1,211 条**层级化全局命令（在 `Artist` 与 `S6` 控制面身份下完全一致）。各命令的句柄在每次会话中动态分配，客户端运行期通过 `0x0067` / `0x002A` 枚举命令树并按路径字符串匹配即可调用。

| 分类 | 命令数 | 分类 | 命令数 | 分类 | 命令数 |
|---|---:|---|---:|---|---:|
| `Project` | 203 | `Transport` | 56 | `1289` | 23 |
| `Window Menu` | 130 | `Preferences` | 53 | `Setup Menu` | 18 |
| `Groups` | 115 | `Options Menu` | 42 | `LeftEditControl` | 13 |
| `Automation` | 96 | `File Menu` | 40 | `RightEditControl` | 13 |
| `View Menu` | 90 | `Event Menu` | 31 | `Global` | 11 |
| `Editing` | 84 | `Track Menu` | 27 | `OS Modifiers` | 4 |
| `Edit Menu` | 71 | `Clip Menu` | 26 | `Rulers` | 4 |
| `Navigation` | 58 | `Mixing` | 2 | `1082` | 1 |

完整清单可直接在 GitHub 表格视图中检索 [`catalog/global_commands_pt2026_4.csv`](../../catalog/global_commands_pt2026_4.csv)，或通过程序读取 [`catalog/global_commands_pt2026_4.json`](../../catalog/global_commands_pt2026_4.json)。
