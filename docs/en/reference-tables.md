# Complete Opcode Registry & Global Command Catalog

**English** | [简体中文](../zh/reference-tables.md)

This page indexes the machine-readable protocol schemas and full Pro Tools command catalog included in this repository:

- **All Protocol Constants & Opcodes (JSON)**: [`schema/constants.json`](../../schema/constants.json) — code-generation ready for C++, Rust, Go, Python, Swift, and TypeScript
- **Flat Opcode Table (CSV)**: [`schema/opcodes.csv`](../../schema/opcodes.csv)
- **Full 1,211 Global Commands (JSON / CSV)**: [`catalog/global_commands_pt2026_4.json`](../../catalog/global_commands_pt2026_4.json) | [`catalog/global_commands_pt2026_4.csv`](../../catalog/global_commands_pt2026_4.csv)

---

## 1. Master EuDOF Opcode Table (35 Methods)

### Node / Lifecycle Interface (`obj=0x000002CD`, `iface=0x967A2F2C`, `kind=2`)

| Direction | Mode | Method | Name | Purpose |
|---|---|---:|---|---|
| `client → pt` | RPC | `0x0001` | `GetRootProcessor` | Query Pro Tools root processor handle and `pt_node_id` |
| `client → pt` | RPC | `0x0002` | `GetRootObjects` | Enumerate all top-level root handles (tracks, command roots) |
| `client → pt` | RPC | `0x000B` | `AttachToNode` | Attach client surface node and trigger inbound callback TCP connection |
| `client → pt` | One-way | `0x0013` | `SetNodeAttribute` | Write node int/string attributes (`0x5E/0x5F=4` V2 meters, `0x62` UDP addr, `0x4D` Attention) |
| `client → pt` | RPC | `0x0014` | `RemoteAssignSurfaces` | Assign virtual strip processor & functions (`6=fader`, `63=meter_main`, `73=meter_gr`) |
| `client → pt` | One-way | `0x0018` | `ClientKeepalive` | Periodic client heartbeat (`4B our_node_id`, every `4.0 s`) |
| `pt → client` | Callback RPC | `0x0012` | `RemoteGetSurfaceInfo` | Handshake query; **must reply** with 56-byte surface info payload |
| `pt → client` | Callback RPC | `0x0015` | `TopologyRebuildSync` | Track add/delete / session-switch readiness poll; **must reply** with `00000001 00000000` (8B) |
| `pt → client` | Callback Push | `0x0018` | `ServerHeartbeat` | Periodic server heartbeat burst (~6 s interval) |

### Session / Attribute Interface (`obj=0x000004C2`, `iface=0x2C390D58`, `kind=1`)

| Direction | Mode | Method | Name | Purpose |
|---|---|---:|---|---|
| `client → pt` | RPC | `0x0001` | `RemoteGetStringAttributeByIntW` | Read node UTF-16BE string attribute (`0x4D` Attention, `0x71` LeftmostBank, `0x7F` ClickFocus) |
| `client → pt` | RPC | `0x0004` | `RemoteGetIntAttributeByInt` | Read node integer attribute |
| `client → pt` | RPC | `0x000A` | `RemoteGetAllAttributesForOneObjectRIFF` | Read session metadata strings (session name and path) |
| `pt → client` | Callback RPC | `0x0004` | `TrackListMutationSync` | Track-list mutation sync; **must reply** with `00000000 00000000` (8B) |

### Engine / Processor Interface (`obj=0x00000010`, `iface=0xC4BD3600`, `kind=3`)

| Direction | Mode | Method | Name | Purpose |
|---|---|---:|---|---|
| `client → pt` | RPC | `0x0018` | `RemoteViaNodeGetStringAttributeByIntW` | Read processor UTF-16BE string attribute (`3=UID`, `4=PID`, `5=UserName`) |
| `client → pt` | RPC | `0x001B` | `RemoteViaNodeGetIntAttributeByInt` | Read processor `uint32` attribute (`0x80` click-focus area bitfield) |
| `client → pt` | RPC | `0x0021` | `GetPropertyBag` | Read typed property bag on a processor root (GUID, type, name, color) |
| `client → pt` | RPC | `0x002A` | `EnumerateLeafControls` | Enumerate leaf command controls under a command folder node |
| `client → pt` | RPC | `0x002B` | `EnumerateSubblockSlots` | Query sub-block slot layout prior to `0x0041` binding |
| `client → pt` | RPC | `0x002F` | `BindControl` | Bind a control for live callbacks and cold-read its current state |
| `client → pt` | RPC | `0x0041` | `BindParamBlock` | Bind parameter block slots (plugins, panner axes, routing choices) |
| `bidirectional` | One-way / Push | `0x0046` | `ControlEvent` | 116B control event: send values/Touch/deltas/attrs, receive live automation & LEDs |
| `client → pt` | RPC | `0x0057` | `ResolveSubblockOrRoute` | Switch `function_router` sub-block mode (Inserts/Pan/Sends/IO) or commit routing |
| `client → pt` | RPC | `0x0067` | `EnumerateChildren` | Enumerate child controls/folders with role index, control type, and `p23` function ID |
| `client → pt` | One-way | `0x006F` | `RemoteViaNodeProcessorSend` | 116B processor attribute send (`w15=0x0B w16=1/0` activates standalone automation pushback) |
| `client → pt` | One-way | `0x0087` | `SubscribeMeters` | Subscribe or unsubscribe `EUBM` UDP metering for assigned meter handles |
| `client → pt` | One-way | `0x0088` | `UnbindControl` | 32B unbind request to stop callbacks on a local slot |
| `pt → client` | Callback Push | `0x0000` | `TSILParameterUpdate` | Real-time `TSIL`/`leanhean` parameter, display-string, and track-name updates |
| `pt → client` | Callback RPC | `0x0007` | `RemoteTransferTable` | Transfers 17 built-in value lookup tables; **must reply** with `00000000` (4B) |
| `pt → client` | Callback RPC | `0x0045` | `SubblockRebuildSync` | Routing/sub-block rebuild sync (e.g. Send assignment); **must reply** with `00000000` (4B) |
| `pt → client` | Callback RPC | `0x004D` | `SurfaceFreezeSync` | Surface readiness/freeze sync; **must reply** with `0000000100000000` (8B) |
| `pt → client` | Callback RPC | `0x0072` | `ScaleSync72` | Scale/sync notification; **must reply** with `00000000` (4B) |
| `pt → client` | Callback Push | `0x007D` | `TrackColorEvent` | 116B track color change pushback |
| `pt → client` | Callback RPC | `0x0083` | `ScaleSync83` | Scale/sync notification; **must reply** with `00000000` (4B) |
| `pt → client` | Callback Push | `0x008C` | `ClockTickEvent` | 8B transport/clock tick notification |
| `pt → client` | Callback Push | `0x008D` | `RemoteVisibilityChangedV2` | Stateful V2 `EUBM` meter slot add/remove map (requires Meter API V4) |

---

## 2. Pro Tools 2026.4 Global Command Catalog Summary (1,211 Commands)

Pro Tools exposes **1,211** hierarchical global commands across **24** top-level categories (identical under both `Artist` and `S6` surface classes). Command handles are assigned dynamically per session; clients match commands by path string after enumerating the command tree via `0x0067` / `0x002A`.

| Category | Count | Category | Count | Category | Count |
|---|---:|---|---:|---|---:|
| `Project` | 203 | `Transport` | 56 | `1289` | 23 |
| `Window Menu` | 130 | `Preferences` | 53 | `Setup Menu` | 18 |
| `Groups` | 115 | `Options Menu` | 42 | `LeftEditControl` | 13 |
| `Automation` | 96 | `File Menu` | 40 | `RightEditControl` | 13 |
| `View Menu` | 90 | `Event Menu` | 31 | `Global` | 11 |
| `Editing` | 84 | `Track Menu` | 27 | `OS Modifiers` | 4 |
| `Edit Menu` | 71 | `Clip Menu` | 26 | `Rulers` | 4 |
| `Navigation` | 58 | `Mixing` | 2 | `1082` | 1 |

Browse the complete searchable list in [`catalog/global_commands_pt2026_4.csv`](../../catalog/global_commands_pt2026_4.csv) or consume [`catalog/global_commands_pt2026_4.json`](../../catalog/global_commands_pt2026_4.json) programmatically.
