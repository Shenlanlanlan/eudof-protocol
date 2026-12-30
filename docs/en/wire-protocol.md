# Pro Tools Native EuDOF (TCP) & EUBM (UDP) Wire Protocol Specification

**English** | [简体中文](../zh/wire-protocol.md)

> **Scope**: Binary reference for the loopback `EuDOF` (TCP) and `EUBM` (UDP) wire protocol spoken by Pro Tools (verified on macOS, Pro Tools Studio 2026.4). For the high-level architecture and connection lifecycle, read [Architecture & Connection Lifecycle](architecture-and-lifecycle.md) first; for byte-level test fixtures, see [Reference Wire Vectors](wire-vectors.md).

---

## 1. Service Discovery & Callback Registration (mDNS / Bonjour)

- **Pro Tools Endpoint**: Pro Tools' embedded `libEuCon2` advertises `_eucon_proxy._tcp.local.` directly on `127.0.0.1` whenever **Enable EUCON** is checked in *Setup → Peripherals → Ethernet Controllers* — even if `EuControl` and `MC_Client` are stopped.
- **Launch Note**: Pro Tools spawns `MC_Client` once during launch when EUCON is enabled; terminating `MC_Client` does not trigger a respawn and Pro Tools continues serving `_eucon_proxy._tcp` directly.
- **Client Callback Registration**:
  1. Bind a local TCP listener on `127.0.0.1:<cb_port>`.
  2. Advertise an `_eucon._tcp.local.` Bonjour service named `EUCON_Node_Browser <HOST_MAC> <node_num>` on `<cb_port>` with TXT keys:
     `EuCon_BE_Ver=2`, `Host_ID=<HOST_MAC>`, `IP_Address=127.0.0.1`, `NET_ADDR=127.0.0.1:<cb_port>`, `ORB=<node_num>`, `RP=<cb_port+1>`.
  3. Unregister the mDNS advertisement cleanly on disconnect.

---

## 2. EuDOF TCP Framing, Interfaces & Keepalive

### 2.1 20-Byte Big-Endian Frame Header

```text
Offset  Size  Type    Field
0       4     uint32  frame_len   Bytes following this 4-byte prefix (valid: 16 .. 16,777,216)
4       4     uint32  obj         Target object ID
8       4     uint32  iface       Interface ID
12      4     uint32  flags       0x00000000 for request/one-way; echoed in replies
16      2     uint16  meth        Method opcode
18      2     uint16  kind        Interface kind
20      N     bytes   payload     N = frame_len - 16
```

### 2.2 Core Interfaces (`obj`, `iface`, `kind`)

| Symbolic Role | `obj` | `iface` | `kind` | Scope |
|---|---:|---:|---:|---|
| Engine / Processor | `0x00000010` | `0xC4BD3600` | `3` | Control binding, events (`0x0046`), parameter blocks (`0x0041`), processor attributes (`0x006F`, `0x001B`), meter maps (`0x008D`) |
| Node / Lifecycle | `0x000002CD` | `0x967A2F2C` | `2` | Handshake (`0x0001`, `0x0002`, `0x000B`), node attrs (`0x0013`), strip assignment (`0x0014`), topology (`0x0015`), keepalive (`0x0018`) |
| Session / Attribute | `0x000004C2` | `0x2C390D58` | `1` | Node string attr read (`0x0001`), int attr read (`0x0004`), RIFF session metadata (`0x000A`), inbound mutation sync (`0x0004`) |

### 2.3 Transport Hardening Rules
- **Streaming Framer**: Buffer across arbitrary TCP read sizes and preserve partial frames across `socket.timeout`. Reject `frame_len < 16` or `> 16 MiB` immediately; raise EOF on truncated stream end.
- **RPC Verification**: Serialize writes on the RPC socket and assert `(reply.iface, reply.meth) == (req.iface, req.meth)`. On mismatch, timeout, or EOF, mark the connection epoch tainted and require a full reconnect rather than reusing a desynchronized stream.
- **Client Keepalive (`0x967A2F2C : 0x0018`)**: Send `payload = pack("!I", our_node_id)` on a `4.0 s` monotonic interval to prevent Pro Tools' ~23–27 s idle callback channel drop.

---

## 3. Handshake & Mandatory Inbound Callback Replies

### 3.1 Outbound Attach Sequence (`client -> Pro Tools`)
1. `0x967A2F2C : 0x0002` (`GetNodeInfo`) → returns `pt_node_id`
2. `0x967A2F2C : 0x0001` (`GetRootProcessor`) → returns root processor handle `(pt_node_id, hid, gen, flags)`
3. `0x967A2F2C : 0x000B` (`AttachToNode`) → Pro Tools opens an inbound TCP callback connection to `127.0.0.1:<cb_port>`
4. `0x967A2F2C : 0x0013` → set node int attributes `0x5E = 4` and `0x5F = 4` (required for cold-start V2 metering, see §4.2)

### 3.2 Mandatory Synchronous Inbound Replies (`Pro Tools -> client`)

| Interface | Meth | Kind | Purpose | Required Reply Payload |
|---|---:|---:|---|---|
| `0x967A2F2C` | `0x0012` | `2` | `RemoteGetSurfaceInfo` | 56 bytes: `20×0x00` + `4×("\x00SEQ" + 0x00000000)` + `4×0x00` |
| `0xC4BD3600` | `0x0007` | `3` | `RemoteTransferTable` (17 value tables) | `00000000` (4 bytes) |
| `0xC4BD3600` | `0x0045` | `3` | Sub-block / routing rebuild sync (e.g. Send assign; observed 196B & 124B payloads) | `00000000` (4 bytes; omitting stalls PT ~6 s) |
| `0xC4BD3600` | `0x0072`, `0x0083` | `3` | Scale / sync notifications | `00000000` (4 bytes) |
| `0xC4BD3600` | `0x004D` | `3` | Surface freeze / readiness | `00000001 00000000` (8 bytes) |
| `0x2C390D58` | `0x0004` | `1` | Track-list mutation sync | `00000000 00000000` (8 bytes: `value=0, status=0`; replying only 4B triggers silent node eviction) |
| `0x967A2F2C` | `0x0015` | `2` | Topology rebuild readiness poll | `00000001 00000000` (8 bytes: `ready=1, status=0`; replying 4B evicts node, `(0,0)` polls every 500 ms) |

---

## 4. Standalone Activation Requirements

### 4.1 Virtual Strip Surface Visibility (`0x0014` + `0xC4BD3600 : 0x006F w15=0x0B`)
1. Assign a virtual strip processor on the target track root via `0x967A2F2C : 0x0014` (`RemoteAssignSurfaces`) with `(local_proc_id, local_proc_gen)` and desired functions (`6=volume_fader`, `63=meter_main`, `73=meter_gr`).
2. Send 116-byte `0xC4BD3600 : 0x006F` (`RemoteViaNodeProcessorSend`, 29× `uint32` big-endian) to the track root handle:
   - `w[0..2]` = `(pt_node_id, track.handle_id, track.handle_gen)`
   - `w[3] = our_node_id`, `w[4] = 1`, `w[7] = 3`
   - `w[10] = our_node_id`, `w[11] = 1`, `w[14] = 1`
   - **`w[15] = 0x0B (11)` (`StripVisible`)**, **`w[16] = 1` (ON) or `0` (OFF)**
   - `w[17] = local_proc_id`, `w[18] = local_proc_gen`
3. Unlocks live `0x0046` automation pushback on any track (including unselected, off-bank tracks #9, #25+) without `EuControl` or Avid hardware. Send `w[16] = 0` on disconnect.

### 4.2 Meter API Version 4 Negotiation (`0x967A2F2C : 0x0013`)
Send `0x967A2F2C : 0x0013` with node integer attributes:
- **`0x5E (94) = 4`** (`SurfaceMeterAPIVersion`)
- **`0x5F (95) = 4`** (`ProcessorMeterAPIVersion`)

Switches cold-started Pro Tools from legacy `0x0085 (vis_handle = 0xFFFFFFFF)` to V2 `0x008D` (`RemoteVisibilityChangedV2`) and live calibrated `EUBM` UDP streaming.

---

## 5. Attribute IDs, Value Tables & Processor Roles

### 5.1 Verified Node & Processor Attributes

| ID (Hex / Dec) | Scope | Type | Meaning | Access |
|---|---|---:|---|---|
| `0x4D` (77) | Node | String | Attention Track PID (`"ProTools <id>/{GUID}"` or `""`) | Write `0x967A2F2C:0x0013` / Read `0x2C390D58:0x0001` |
| `0x5E` (94) | Node | Int | `SurfaceMeterAPIVersion` (set to `4`) | Write `0x967A2F2C:0x0013` |
| `0x5F` (95) | Node | Int | `ProcessorMeterAPIVersion` (set to `4`) | Write `0x967A2F2C:0x0013` |
| `0x62` (98) | Node | String | UDP `EUBM` destination (`"127.0.0.1:<udp_port>"`) | Write `0x967A2F2C:0x0013` |
| `0x71` (113) | Node | String | Leftmost banked track PID | Read `0x2C390D58:0x0001` |
| `0x7F` (127) | Node | String | Last DAW UI click-focused track PID | Read `0x2C390D58:0x0001` |
| `0x80` (128) | Processor | Int | DAW UI click-focused area/slot bitfield (e.g. `0x01000000` = Pan) | Read `0xC4BD3600:0x001B` |
| `3` / `4` / `5` | Processor | String | Track GUID `{...}` / Persistence ID / User Name | Processor string attrs |
| `80` (`0x50`) | Processor | Int | `AttrShowPlugin` (plugin window open/close request) | Processor int attr |

### 5.2 Core Value Table GUIDs (Transferred via `0x0007`)
- Volume fader dB (`0..1023`): `5EF48E91-6EBF-4440-B16A-D1AA4B886619`
- Stereo Pan L/R: `0D099843-9340-491D-9AD5-E34222A1D513`
- Automation Mode (`0..5`: Off, Read, Write, Touch, Latch, Touch/Latch): `EBB4EC46-8306-4D7E-A745-7C857D8F27D3`

### 5.3 Function Router Sub-Block Modes (`p23 = 21`)
`0=Inserts`, `1=Input`, `2=Dynamics`, `3=EQ`, `4=Sends`, `5=Pan`, `6=Groups`, `7=Output`, `8=HEAT`.

### 5.4 Verified `p23` Control & Meter Roles
| `p23` | Role | `p23` | Role |
|---:|---|---:|---|
| `1` | `track_name` | `28` | `sends_block` |
| `2` | `input_routing` | `39` | `inserts_bypass_category` |
| `3` | `output_routing` | `40` | `dynamics_bypass_category` |
| `4` | `track_number` | `41` | `eq_bypass_category` |
| `5` | `channel_format` | `56` | `panner_2d_xy` (value = `y * 101 + x`, `0..100`) |
| `6` | `volume_fader` | `60` | `fader_active` |
| `7` | `input_monitor` | `63` | `meter_main` (follows *Pre-Fader Metering*) |
| `9` | `solo` | `73` | `meter_gr` (Dynamics Gain Reduction, `legs[0]`) |
| `10` | `select` | `80` | `meter_scale` |
| `12` | `record_led` | `100` | `record_arm` |
| `14` | `automation_mode` | `111` | `meter_pec_direct` (Ultimate / HDX only) |
| `21` | `function_router` | `27` | `inserts_block` |

### 5.5 Channel Strip `0x0067` Slot Roles & Event Types
- **Roles**: `0=Fader/Mute`, `7=Solo`, `8=Select`, `9=RecordLED`, `10=RecordArm`, `15=InputMonitor`, `18=AutoStatus`, `19=AutoMode`, `35=InsertsOn`, `36=EQOn`, `37=DynamicsOn`.
- **Control Event Types (`w6` in `0x0046`)**:
  - `event_type = 0`: Value / toggle impulse (Solo, Select, InputMonitor, Pan value, RecordArm direct `0/1`)
  - `event_type = 1`: Hardware **Touch** (`val = 1` touch down, `val = 0` touch release)
  - `event_type = 7`: Mute toggle impulse (`1` then `0`)

---

## 6. `0x002F` Cold-Read Decoders

All `0x002F` (`BindControl`) replies carry `\x00SEQ` TLV blocks:
- **Fader (`0..1023`)**: Locate UTF-16LE `VT_VOLUME_DB` (72 bytes); immediately preceding 12 bytes are `<HHII`: `(tag=2, index, ctrl_id>0, nchars=36)`.
- **Transport Lamps (`Play`, `Stop`, `Play/Stop`)**: Scan `\x00SEQ` + big-endian `size >= 84` + `<HHII (tag, val, owner, chars)` + 72-byte UTF-16LE UUID. Require `tag == 2`, `owner == handle_id`, `chars == 36`, `val ∈ {0, 1}`, valid UUID; reject conflicting duplicate records as `unknown/None`.
- **Strip Selection LED (`role=8, prim=1`)**: Same record layout, except `owner` is the internal LED primitive ID rather than the parent control `handle_id`; accept iff exactly one consistent `val ∈ {0, 1}` record with a valid UUID exists.

---

## 7. `EUBM` UDP Audio Metering Protocol

### 7.1 `0x008D` (`RemoteVisibilityChangedV2`) Map Layout
- First `\x00SEQ`: array of removed `(meter_id, gen)` pairs (`!II`).
- Second `\x00SEQ`: array of added entries, each containing `!IIII`:
  - `meter_id`, `gen`
  - `slot_word`: `(bucket << 16) | slot_index`
  - `fmt_raw`: 32-bit `MeterFormat` (`legs = (fmt >> 27) & 0x1F`, doubled if bit 16 is set)
  - followed by a `\x00SEQ` byte array of channel descriptors.

### 7.2 24-Byte Little-Endian `EUBM` UDP Header (`<4sBBHIHHII`)

```text
Offset  Size  Type      Field
0       4     char[4]   magic       "EUBM" (0x45 0x55 0x42 0x4D)
4       1     uint8     version     Protocol version (1)
5       1     uint8     bucket      Meter bucket index (matches 0x008D upper 16 bits)
6       2     uint16    reserved    0
8       4     uint32    node_id     Pro Tools pt_node_id (filter mismatching packets)
12      2     uint16    first_slot  Inclusive starting slot index in this packet
14      2     uint16    last_slot   Inclusive ending slot index (count = last - first + 1)
16      4     uint32    seq         Packet sequence number
20      4     uint32    frame       Meter frame counter
```

### 7.3 Payload Layout, Multi-Range Merging & Status Classification
- **Body**: `count` consecutive slots of `slot_size` bytes (`slot_size = (len(body) - count) / count`, must satisfy `slot_size % 4 == 0`), each slot holding `slot_size / 4` little-endian `float32` values, followed by `count` trailing 1-byte `updated` flags (`0` or `1`).
- **Multi-Range Merge**: Pro Tools can split a bucket across multiple UDP packets covering different `[first_slot..last_slot]` ranges. Merge by key `(bucket, slot_index)`, retaining only the highest `(frame, seq)`.
- **Explicit Reading States**:
  - `sentinel_uninitialized`: any primary float `<= -999.0` (e.g. `-1.0e19`)
  - `stale`: valid float range, but trailing `updated == 0`
  - `silence_floor`: `updated == 1` and value `<= -143.9 dBFS`
  - `ok`: `updated == 1` and active reading above silence floor
  - `slot_missing` / `unmapped_008d`: no packet or no `0x008D` mapping present
