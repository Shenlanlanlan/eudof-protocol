# Pro Tools Native EuDOF (TCP) & EUBM (UDP) Complete Protocol Specification

[简体中文](PROTOCOL.md) | **English** | [Back to README](README.en.md)

> **Scope & Purpose**: This single file is the **complete master wire specification** for this repository, structured bottom-up from **Architecture & Object Tree → Discovery & Binary Primitives → Handshake & Mandatory ACKs → Tree Enumeration → Real-Time Controls & Callbacks → Dynamic Subblocks (Plugins/Routing/Panning) → Standalone Activation & EUBM Metering → Engineering Invariants & Scope → Opcode Table & Wire Vectors**. Any developer or AI agent can implement a standalone Pro Tools client from scratch in any language using only this document plus [`schema/`](schema/), [`catalog/`](catalog/), and [`vectors/`](vectors/).
>
> **Verification Baseline**: macOS + Pro Tools Studio 2026.4, running standalone at runtime without `EuControl.app`, `MC_Client`, or Avid hardware.

---

## Table of Contents

1. [System Architecture & Pro Tools Object Tree](#1-system-architecture--pro-tools-object-tree)
2. [Service Discovery, TCP Framing & Binary Primitives](#2-service-discovery-tcp-framing--binary-primitives)
3. [Handshake, Value Tables, Keepalive & 7 Mandatory Callback ACKs](#3-handshake-value-tables-keepalive--7-mandatory-callback-acks)
4. [Object Tree Enumeration: Tracks, Strip Controls & 1,211 Commands](#4-object-tree-enumeration-tracks-strip-controls--1211-commands)
5. [Control Binding, Cold-Read, Unbind & Real-Time Events (0x002F / 0x0088 / 0x0046 / Callbacks)](#5-control-binding-cold-read-unbind--real-time-events-0x002f--0x0088--0x0046--callbacks)
6. [Dynamic Subblocks: AAX Plugins, I/O & Send Routing, 5.1 / Atmos Panning](#6-dynamic-subblocks-aax-plugins-io--send-routing-51--atmos-panning)
7. [Standalone Activation, Four-Layer Focus & EUBM UDP Metering](#7-standalone-activation-four-layer-focus--eubm-udp-metering)
8. [Production Client Invariants & Capability Scope](#8-production-client-invariants--capability-scope)
9. [Complete 35-Opcode Registry & 22 Reference Wire Vectors](#9-complete-35-opcode-registry--22-reference-wire-vectors)

---

## 1. System Architecture & Pro Tools Object Tree

### 1.1 Dual-TCP + Single Fixed-UDP Loopback Architecture

Once Avid's free EuControl / EUCON Workstation runtime library (`/usr/local/lib/libEuCon2.dylib`) is installed and **Enable EUCON** is checked in Pro Tools (*Setup → Peripherals → Ethernet Controllers*), Pro Tools exposes its native control plane directly on `127.0.0.1`. At runtime, **neither `EuControl.app`, nor `MC_Client`, nor Avid hardware needs to run**.

An independent client communicates with Pro Tools over **three loopback channels**:

```text
  Independent Client (127.0.0.1)                    Pro Tools Process (127.0.0.1)
  ──────────────────────────────                    ─────────────────────────────
  1. Outbound RPC Channel (client connects)
     ── TCP EuDOF Requests ───────────────────────► Listening 127.0.0.1:<pt_port>
     ◄── TCP EuDOF Replies ──────────────────────── (dynamic port; ignore PTSL 31416)

  2. Inbound Callback Channel (Pro Tools connects)
     Client listens on 127.0.0.1:<cb_port>
     and advertises _EuDOF-<Host>._tcp via Bonjour
     ◄── TCP Push Events + Sync Callback RPCs ───── Pro Tools connects upon 0x000B
     ── Mandatory Sync Callback ACKs ─────────────► (17 value tables/faders/TSIL/0x008D)

  3. Fixed UDP Meter Receiver (optional)
     Client binds one fixed 127.0.0.1:<udp_port>
     and registers it via 0x0013 (attr 0x62)
     ◄── UDP ~50 Hz EUBM Datagrams ──────────────── Calibrated dBFS Main & Dynamics GR
```

### 1.2 Pro Tools Object Tree (Complete Addressing Map)

Pro Tools models the live session as a **handle-addressed object tree**:

```text
Pro Tools Node (pt_node_id, retrieved via 0x0001)
 │
 └── 0x0002 GetRootObjects ──► All top-level root handles (16B Handle array)
      │  Classify each root via 0x0021 GetPropertyBag:
      │
      ├── [A] Track Roots (has prop 0x2C track type, or prop 0x03 starting with "{")
      │    │  prop 0x03/0x1E = Track GUID (stable primary key)
      │    │  prop 0x2C      = Track Type (Audio / Aux / Master / BasicFolder)
      │    │  prop 0x2D      = Track Color (uint32 ARGB)
      │    │
      │    ├── 0x0014 RemoteAssignSurfaces + 0x006F(w15=0x0B)
      │    │     └── Virtual strip registration: unlocks live pushback & yields meter_id/gen
      │    │
      │    └── 0x0067 EnumerateChildren ──► Direct strip controls (name, handle, role, nt, p23)
      │         ├── nt=15, p23=1..5    : Name / Input / Output / Track# / Format (0x002F text)
      │         ├── role=0,  p23=6     : Volume Fader (0..1023) & Mute (event_type=7)
      │         ├── role=7,  p23=9     : Solo
      │         ├── role=8,  p23=10    : Select (with Selection LED cold-read)
      │         ├── role=10, p23=100   : Record Arm (distinct from role=9 RecordLED)
      │         ├── role=15, p23=7     : Input Monitor
      │         ├── role=19, p23=14    : Automation Mode (0..5; distinct from role=18 AutoStatus)
      │         ├── p23=56             : 2D Panner XY (y*101+x; requires mode-5 axis Touch)
      │         └── p23=21 function_router ──► 0x0057 ResolveSubblock(mode):
      │              ├── mode=0 Inserts ──► slot[0..9]=mounted plugins, slot[10..19]=assign menu
      │              ├── mode=1 Input   ──► slot[0]=input assign (0x0041 inline choice lists)
      │              ├── mode=2 Dynamics / mode=3 EQ / mode=6 Groups / mode=8 HEAT
      │              ├── mode=4 Sends   ──► slot[0..9]=Send A–J levels, slot[10..19]=assign menu
      │              ├── mode=5 Pan     ──► 2D/5.1/7.1.2 axes (Front/F-R/Height/LFE/Size/Div)
      │              └── mode=7 Output  ──► slot[0]=output assign menu
      │                   └── Any subblock ──► 0x002B(count) → 0x0041(bind) → 0x0046(activate TSIL)
      │
      └── [B] Global Command Roots (24 top-level categories: Transport, Edit Menu, Automation, ...)
           └── Recursive 0x0067 (folder nt=0x0E) + 0x002A (leaf controls)
                └── 1,211 Global Commands (trigger via 0x0046; state toggles cold-read via 0x002F)
```

### 1.3 Six-Stage Connection Lifecycle

1. **Discover & Listen**: Find Pro Tools loopback `<pt_port>`, open local `<cb_port>` TCP listener, advertise `_EuDOF-<Host>._tcp` via Bonjour.
2. **Handshake & Sync**: Connect to `<pt_port>` → `0x0001` (`pt_node_id`) → `0x000B` (`AttachToNode`) → wait for inbound callback TCP → reply synchronously to `0x0012`, 17× `0x0007`, `0x0072`, `0x0083`, `0x004D`.
3. **Standalone Activation**: `0x0013` write `0x5E=4` & `0x5F=4` (V2 meters); `0x0014` + `0x006F(w15=0x0B, w16=1)` for visible tracks.
4. **Keepalive & Topology ACKs**: Send `0x0018` every `4.0 s` on monotonic clock; reply to `0x0045` (4B), `0x0004` (8B), `0x0015` (8B).
5. **Runtime Operations**: Enumerate tracks/commands, mix/pan/plug-in/route, stream `EUBM` on a fixed local UDP port.
6. **Clean Teardown**: Release all active Touches (`et=1, val=0`) → unsubscribe `0x0087` → send `0x006F(w15=0x0B, w16=0)` → close sockets → stop Bonjour advertisement.

---

## 2. Service Discovery, TCP Framing & Binary Primitives

### 2.1 Exact Bonjour Service Type & Port Discovery (macOS)

- **Service Type (Critical)**: The live service type is **`_EuDOF-<AlphanumericLocalHostName>._tcp`** (domain `local.`), **not** `_eucon._tcp`.
  - Derivation: read `scutil --get LocalHostName`, strip all non-alphanumeric characters (`[^A-Za-z0-9]`), and format `_EuDOF-<CleanHost>._tcp`.
- **Discovering Pro Tools' TCP Port**:
  - Browse `_EuDOF-<CleanHost>._tcp.local.`, or inspect `Pro Tools`' loopback `127.0.0.1` `LISTEN` TCP sockets while **excluding PTSL port `31416`**.
- **Discovering `Host_ID` (MAC)**: Extract the uppercase hyphenated 6-byte `XX-XX-XX-XX-XX-XX` identifier from `_EuDOF-<CleanHost>._tcp` browse results.
- **Advertising the Client Callback Listener**:
  1. Listen on `127.0.0.1:<cb_port>` (e.g., `59200..59850`).
  2. Pick a 32-bit `our_node_id` (**rotate to a fresh `our_node_id` on every reconnect**!) and compute `node_num = 2000000 + (our_node_id & 0x7FFFF)` (**EuControl coexistence rule**: official Avid `EuControl` / `MC_Client` uses `pid * 10` (`< 1,000,000`), so third-party clients MUST stay in a disjoint high range `>= 2,000,000` to avoid Bonjour name collisions).
  3. Instance name: `svc_name = "EUCON_Node_Browser <Host_ID> <node_num>"`.
  4. **Use native in-process Bonjour APIs in production** (e.g., macOS `<dns_sd.h>` `DNSServiceRegister()` / `DNSServiceBrowse()`, zero child processes). **Never spawn an external `dns-sd -R` subprocess in production**: if the client crashes or receives `SIGKILL`, an orphaned `dns-sd` continues advertising a dead callback port, causing Pro Tools to hit repeated `ECONNREFUSED`, **flash RED on its EUCON indicator**, and stall new attachments! With in-process `DNSServiceRegister()`, the OS kernel closes the `mDNSResponder` socket and unregisters the node in `< 1 ms` even on `SIGKILL`. Register on `_EuDOF-<CleanHost>._tcp`, `local.`, `<cb_port>` with all 6 TXT records:
     `EuCon_BE_Ver=2`, `Host_ID=<Host_ID>`, `IP_Address=127.0.0.1`, `NET_ADDR=127.0.0.1:<cb_port>`, `ORB=<node_num>`, `RP=<cb_port + 1>` (`RP` is a TXT compatibility placeholder only — **no `listen()` is required** on `cb_port + 1`; Pro Tools connects only to `<cb_port>`).
  5. Wait ~`0.5 s` for mDNS propagation before sending `0x000B AttachToNode`.

### 2.2 20-Byte Big-Endian TCP Frame Header (`EuDOF`)

Both outbound RPC and inbound callback channels use identical framing (`!IIIIHH`):

```text
Offset  Size  Type     Field       Description
─────────────────────────────────────────────────────────────────────────
0       4     uint32   frame_len   Remaining bytes after this field (valid: 16 .. 16,777,216)
4       4     uint32   obj         Target object constant (§2.3)
8       4     uint32   iface       Interface ID constant (§2.3)
12      4     uint32   flags       0x00000000 on outbound requests; echoed verbatim on replies
16      2     uint16   meth        Method opcode
18      2     uint16   kind        Interface kind (§2.3)
20      N     bytes    payload     Payload bytes, N = frame_len - 16
```

**Streaming Transport Requirements**:
- Maintain a persistent reassembly buffer across arbitrary TCP chunk sizes; **never discard partial bytes on `socket.timeout`**. Reject `frame_len < 16` or `> 16 MiB`; raise EOF error on trailing truncated bytes at stream close.
- Serialize all writes on the outbound socket; verify `(reply.iface, reply.meth) == (req.iface, req.meth)` on every RPC; mark the connection `tainted` and reconnect cleanly on any timeout, EOF, or mismatch.

### 2.3 Three Core Interfaces

| Role | Alias | `obj` | `iface` | `kind` | Responsibilities |
|---|---|---:|---:|---:|---|
| **Engine / Processor** | `ENGINE` | `0x00000010` | `0xC4BD3600` | `3` | PropertyBag, enumeration, bind/unbind, `0x0046` events, `0x0057`/`0x0041` subblocks, `0x006F` visibility, `0x0087`/`0x008D` meters |
| **Node / Lifecycle** | `NODE` | `0x000002CD` | `0x967A2F2C` | `2` | Handshake `0x0001`/`0x0002`/`0x000B`, node attr write `0x0013`, `0x0014` assign, `0x0015` topology poll, `0x0018` keepalive |
| **Session / Attribute** | `ATTR` | `0x000004C2` | `0x2C390D58` | `1` | Node string attr read `0x0001`, int attr read/sync `0x0004`, session RIFF metadata `0x000A` |

### 2.4 Six Binary Primitives

Payloads use big-endian outer containers with specific little-endian inner structs (`0x0021`, `0x002F` records, `TSIL 0x0000`, and `EUBM` UDP):

1. **`Handle` (16B, `!IIII`)**: `node_id | handle_id | handle_gen | flags` (Pro Tools targets use `pt_node_id`, `flags=0`; local virtual slots use `our_node_id`).
2. **`ASCII String`**: `byte_len (u32 BE) | ascii_bytes[byte_len]`.
3. **`UTF-16BE String`**: `byte_len (u32 BE) | utf16be_bytes[byte_len]` (**byte length**, i.e., `char_count * 2`).
4. **`UTF-16LE Marker String` (Full Unicode Labels)**: 9-byte marker `00 ff ff 00 00 00 00 00 00` + `nchars (u32 LE)` + `utf16le_bytes[nchars * 2]` (**character count**).
5. **`\x00SEQ` Sequence**: `00 53 45 51` + `count_or_byte_len (u32 BE)` + elements (empty sequence = `00 53 45 51 00 00 00 00`).
6. **`PropertyBag` (`0x0021` Reply — BE outer, LE inner TLV)**:
   - `\x00SEQ` + `blob_len (u32 BE)` + `blob[blob_len]`.
   - Inside `blob` (all little-endian): `prop_count (u32 LE)`, then `prop_count` entries of `(ptype u32 LE, prop_key u32 LE)`:
     - `ptype ∈ {1, 5}`: `nchars (u32 LE)` + `utf16le_bytes[nchars * 2]` (strip trailing NUL)
     - `ptype ∈ {3, 7}`: `val (u32 LE)`
     - `ptype == 4`: `val (f32 LE)`
     - **Unknown `ptype` fallback**: Entries carry no per-entry byte length; if an unknown `ptype` appears, **stop parsing the remaining entries safely and return all properties parsed so far** (never guess a skip width; all core keys `0x03`/`0x1E`/`0x2C`/`0x2D` use the known types above).

---

## 3. Handshake, Value Tables, Keepalive & 7 Mandatory Callback ACKs

### 3.1 Exact Outbound Handshake (`Client → Pro Tools`)

1. **`NODE : 0x0001` RPC**: Send 4 bytes `00 00 00 00`. First 4 bytes of reply (`!I`) = `pt_node_id`.
2. **Start local callback TCP server & register Bonjour `_EuDOF-<Host>._tcp`** (§2.1).
3. **`NODE : 0x000B` (`AttachToNode`) RPC**: Concatenate 6 fields:
   ```text
   pack_ascii(svc_name)           # Must match advertised Bonjour instance name
   pack_utf16be(surf_guid)        # Random uppercase 36-char UUID
   pack_utf16be(surf_guid)        # Repeated identical UUID
   pack("!I", our_node_id)        # Client 32-bit node ID
   pack_ascii(surface_class)      # e.g. "Artist" or "S6" (both behave identically for standalone pushback & EUBM; "Artist" recommended)
   pack_ascii("Any")              # Target host filter
   ```
   Pro Tools connects back to `<cb_port>`, runs `0x0012` + 17× `0x0007` table transfers, then completes the `0x000B` reply (`reply[-8:-4]` also carries `pt_node_id`). Verify the reverse TCP socket accepted before marking attached.

### 3.2 All 7 Mandatory Synchronous Inbound Replies (`Pro Tools → Client`)

Echo `(obj, iface, flags, meth, kind)` on the callback socket with the exact required payload:

| `iface` | `meth` | `kind` | Meaning | Required Reply Payload (hex) | Failure Mode if Wrong/Omitted |
|---|---:|---:|---|---|---|
| `0x967A2F2C` | `0x0012` | `2` | `RemoteGetSurfaceInfo` | **56B**: `20×00` + `4×(00534551 00000000)` + `4×00` | `0x000B` handshake stalls |
| `0xC4BD3600` | `0x0007` | `3` | `RemoteTransferTable` (17 tables) | **4B**: `00000000` | Handshake stalls; no dB table |
| `0xC4BD3600` | `0x0072` / `0x0083` | `3` | Scale/sync notifications | **4B**: `00000000` | Callback channel stalls |
| `0xC4BD3600` | `0x004D` | `3` | Surface freeze / readiness | **8B**: `00000001 00000000` | Surface sync deadlock |
| `0xC4BD3600` | `0x0045` | `3` | Subblock/routing rebuild (Send assign; observed **196B & 124B** payloads) | **4B**: `00000000` | Pro Tools blocks ~6 s (`0x0057` timeout) |
| `0x2C390D58` | `0x0004` | `1` | Track mutation sync (e.g., `attr=0x77`) | **8B**: `00000000 00000000` (`val=0, status=0`) | Replying 4B causes `EuRPCPacketReader` underflow & silent node eviction |
| `0x967A2F2C` | `0x0015` | `2` | Topology rebuild readiness poll | **8B**: `00000001 00000000` (`ready=1, status=0`) | Replying 4B evicts node; `(0,0)` makes PT poll every 500 ms indefinitely |

### 3.3 `0x0007` Value Table Decoding (Dynamic GUID Rule)

Each inbound `ENGINE : 0x0007` payload is big-endian:
`guid_utf16be` → forward-scan `find(b"\x00SEQ", 4 + guid_byte_len)` (skipping any 0+ header/padding bytes) → `count (u32 BE)` → `count` entries of `(int_val u32 BE, float_val f32 BE, 3 × UTF-16BE labels)` (see vector `transfer_table_0007_callback`).

- **Critical Rule — Never Hardcode the Volume Table GUID**: Pro Tools randomizes the 1,024-entry Volume table GUID on every launch! Detect it dynamically by matching **`len(entries) == 1024` and `entries[-1].label_long.strip() in ("12.0 dB", "+12.0 dB")`** (`index 767 = 0.0 dB`, `1023 = +12.0 dB`), and keep its live `vol_guid` for `0x002F` fader cold-reads.
  - **Cold-Read Startup Race**: On fresh attach, Pro Tools may not deliver the 1,024-entry Volume table until the first fader `0x002F` bind is sent. Wait for `vol_guid` to populate (issuing one probe `0x002F` and waiting up to `500 ms` if needed) before batch cold-reading tracks `#1..#8`, otherwise early tracks fail GUID lookup and report `-inf dB`.
- **Automation Mode Table**: Pro Tools sends both an 11-entry and a 12-entry table containing `{"off", "read", "touch", "latch"}`; `role=19` `0x002F` uses the **`len == 12`** table (`0=Off, 1=Read, 2=Write, 3=Touch, 4=Latch, 5=Touch/Latch`, `6..11` Trim variants).

### 3.4 Active Keepalive

Send one-way `NODE : 0x0018` with `pack("!I", our_node_id)` every **`4.0 s`** on a monotonic timer; without it, Pro Tools tears down callbacks after ~23–27 s idle. Pro Tools pushes inbound `NODE : 0x0018` heartbeat bursts every ~6 s (no reply needed).

---

## 4. Object Tree Enumeration: Tracks, Strip Controls & 1,211 Commands

### 4.1 Root Objects (`NODE : 0x0002` + `ENGINE : 0x0021`)

1. Send `NODE : 0x0002` (empty payload). Find `\x00SEQ` → `count (u32 BE)` → `count` × 16B root handles.
2. For each root `rh`, call `ENGINE : 0x0021` with `rh (16B) + \x00SEQ(0) (8B) + pack("!I", 1) (4B)` and parse `PropertyBag` (§2.4):
   - **Track Root**: `0x2C` is non-empty OR `str(bag.get(0x03, "")).startswith("{")`. Keys: `0x03/0x1E = GUID`, `0x2C = track_type`, `0x2D = ARGB color`.
   - **Global Command Root**: Otherwise (`0x03` is one of the 24 top-level menu/command categories).
   - **Visual Track Ordering (Live Erratum)**: `NODE : 0x0002` returns tracks in Pro Tools' **internal creation/object-table order**, NOT visual Mix/Edit window order! Clients MUST cold-read **`p23=4` (`track_number`)** on each track and numerically sort by `p23=4` to match Pro Tools' true left-to-right track layout.

### 4.2 Child Controls (`ENGINE : 0x0067`) & Command Leaves (`ENGINE : 0x002A`)

- **`ENGINE : 0x0067`**: Request `parent_h (16B) + \x00SEQ(0)`. Reply `\x00SEQ + count` items, each: `name_utf16be` + 40 bytes where `[0:28]` unpacks `!IIIIiII (nid, hid, gen, role, pad, nt, p23)` + 12B opaque reserved tail (always advance 40B; see vector `enum_children_0067_reply`). Child handle = `!IIII(nid, hid, gen, 0)`.
  - For `nt == 15` and `p23 ∈ {1..5}`, temporarily `0x002F`-bind and decode the UTF-16LE label (§5.2) to obtain **name (1), input (2), output (3), track number (4), channel format (5)**, then immediately `0x0088`-unbind.
- **`ENGINE : 0x002A`**: Used on command folder nodes (`nt == 0x0E`) when `0x0067` is empty. Identical item layout (`name_utf16be + 40B`, handle at `[0:16]`, `nt` at `[20:24]`), plus if the next 4 bytes equal `\x00SEQ`, read `blen (u32 BE)` (**byte length**, not item count) and skip `8 + blen` bytes. Recursive walk yields all **1,211 Pro Tools 2026.4 commands** ([`catalog/global_commands_pt2026_4.json`](catalog/global_commands_pt2026_4.json)).

### 4.3 `p23` Function IDs & `0x0067` Strip Slot Roles

| `p23` | Function Role | `p23` | Function Role | `0x0067 role` | Strip Slot Role |
|---:|---|---:|---|---:|---|
| `1` | `track_name` | `28` | `sends_block` | `0` | Fader / Mute |
| `2` | `input_routing` | `39` | `inserts_bypass_category` | `7` | Solo |
| `3` | `output_routing` | `40` | `dynamics_bypass_category` | `8` | Select (with LED) |
| `4` | `track_number` | `41` | `eq_bypass_category` | `9` | Record LED (indicator only) |
| `5` | `channel_format` | `56` | `panner_2d_xy` (`y*101+x`) | `10` | **Record Arm (use for write)** |
| `6` | `volume_fader` | `60` | `fader_active` | `15` | Input Monitor |
| `7` | `input_monitor` | `63` | `meter_main` (tracks Pre-Fader) | `18` | Auto Status |
| `9` | `solo` | `73` | `meter_gr` (Dynamics GR) | `19` | **Automation Mode (use for R/W)** |
| `10` | `select` | `80` | `meter_scale` | `35` | Inserts On/Bypass |
| `12` | `record_led` | `100` | `record_arm` | `36` | EQ On/Bypass |
| `14` | `automation_mode` | `111` | `meter_pec_direct` (Ultimate/HDX) | `37` | Dynamics On/Bypass |
| `21` | `function_router` | `27` | `inserts_block` | — | — |

---

## 5. Control Binding, Cold-Read, Unbind & Real-Time Events (`0x002F` / `0x0088` / `0x0046` / Callbacks)

### 5.1 `BindControl (0x002F)` & `UnbindControl (0x0088)`

- **`ENGINE : 0x002F` Request (182B for 2-char label)**:
  `pt_h (16B) + !IIII(our_nid, slot, 1, 0) + pack_utf16be(f"{slot:02d}"[-2:]) + !IIII(our_nid, slot, 1, slot & 0xFF) + !IIIII(0xFFFFFFFF, nt, p23, 0xFFFFFFFF, 0xFFFFFFFF) + b"01000" + (101 × 0x00)` (where `lbl` is any 2-char short label, `slot & 0xFF` is an opaque sub-slot tag in word 3 of `our_h2`, and `b"01000" + 101×0x00` is a fixed 106B observed capability flag block sent verbatim).
- **`ENGINE : 0x0088` One-Way Unbind (32B)**:
  `pt_h[:16] + !IIII(our_nid, slot, 1, 0)`.
  - **Rule**: Every temporary cold-read MUST send `0x0088` in `finally` to prevent zombie callbacks and slot-pool exhaustion.

### 5.2 Four `0x002F` Reply Decoders

1. **Unicode Label**: Find `00 ff ff 00 00 00 00 00 00` → `<I nchars` → `utf16le[nchars * 2]`.
2. **Fader Cold-Read (`nt=2, p23=6`)**: Find live `vol_guid.encode("utf-16-le")` (72B); preceding 12B `<HHII` = `(tag, idx, ctrl_id, nchars)`. Valid iff `tag==2, nchars==36, 0<=idx<=1023, ctrl_id>0`.
3. **Enum / Boolean Command**: Automation mode (`role=19, nt=13, p23=14`) uses the same `<HHII` preceding the 12-entry automation table GUID. Automation Write Enable commands locate `<I handle_id` at offset `>= 150`; preceding `<H` is `0` or `1`.
4. **Transport Lamps (`Play`, `Stop`, `Play/Stop`) & Track Select LED (`role=8`)**: Scan `\x00SEQ` + `size (u32 BE >= 84)` + `<HHII (tag, val, owner, chars)` + valid 72B UTF-16LE UUID. Transport requires `tag==2, owner==cmd.handle_id, chars==36, val∈{0,1}` with zero conflicting duplicates; Select LED uses identical layout without the `owner==parent_id` constraint (must still yield a single consistent boolean).

### 5.3 `ENGINE : 0x0046` Control & Surface Attribute Frame (116B = `!29I`)

- **Outbound Control Event**: `w[0..2]=pt_nid,hid,gen`, `w[3]=our_nid`, `w[4]=component` (`1`=absolute/button/touch, `2`=signed `int32` delta — typically `±1` for stepped menus/enums, `±5..±20` for continuous plugin knobs, read back via TSIL), `w[6]=event_type`, `w[7]=val & 0xFFFFFFFF`, `w[18]=seq`:
  - `et=0`: Fader (`0..1023`), AutoMode (`0..5`), 2D pan (`y*101+x`), RecordArm (`0/1`), relative knob (`comp=2`), Solo/Select/Command (`1→0` pulse).
  - `et=1`: **Hardware Touch** (`1`=press, `0`=release; hold ~15 ms after final value before releasing).
  - `et=2`: Insert assign menu confirm (`1` → 40 ms → `0`).
  - `et=7`: **Mute pulse** on `volume_fader` handle (`1` → 20 ms → `0`).
  - `et=8`: Send assign confirm / Insert slot bypass pulse (`1` → 50 ms → `0`).
- **Outbound Surface Attribute**: `w[0..2]=target_h`, `w[3]=our_nid`, `w[4]=3`, `w[7]=4`, `w[9]` optional correlation tag (`0` or `0x2B00 + (seq & 0xFF)` both work), `w[10]=our_nid`, `w[11]=1`, `w[14]=1`, `w[15]=attr_id` (`0x0C`=activate subblock TSIL flood, `80`=plugin window open/close), `w[16]=val (1/0)`, `w[17]=local_slot_or_base`, `w[18]=1`.
- **Inbound `0x0046` Push (116B = `!29I`)**: `w[1]=local_slot`, `w[4]=comp`, `w[6]=prim` (`0`=fader `0..1023`, `8`=insert active `1`/bypassed `0`), `w[7]=val`.

### 5.4 Other Inbound Real-Time Push Callbacks

1. **`ENGINE : 0x0000` (`TSIL` / `leanhean` Knob & Plugin Updates)**:
   - Seek `b"leanhean"` + 8 bytes → `tail`. `tail[0:8]` is an 8-byte reserved sub-header; `count = unpack("<I", tail[8:12])[0]`. Iterate from `p=12` (all LE) using **strict `if / elif / else` precedence**:
   - Read 20B `<IIIII (param_id, flag, val_u32, extra1, extra2)`:
     - **Priority 1**: If `val_u32 == 0x0BADF00D` and `p + 28 <= len(tail)`: normalized `float32` at `tail[p+20:p+24]` (`tail[p+24:p+28]` is 4B reserved padding), advance `28`.
     - **Priority 2**: Else if `1 <= extra2 <= 6`: parse `extra2` inline UTF-16LE strings (`<I nchars + nchars*2`, `nchars <= 256`, e.g., long/med/short `"5.99 kHz"`); if bounds-check succeeds advance past strings, otherwise fall back to Priority 3 (`p += 20`).
     - **Priority 3**: Else integer `val_u32`, advance `20`.
   - Ignore system IDs `param_id ∈ {13, 561}` for knob state caching.
2. **`ENGINE : 0x007D` (Track Color, 116B = `!29I`)**: `w[1]=slot`, `w[15]=attr`, `w[16]=argb`, `w[17]=track_hid`.
3. **`ENGINE : 0x008C` (Transport Clock, 8B)**: `tick = unpack("!Q", pay)[0]`.

---

## 6. Dynamic Subblocks: AAX Plugins, I/O & Send Routing, 5.1 / Atmos Panning

All dynamic features live under `function_router` (`p23=21`) and follow **`0x0057` Resolve → `0x002B` Count → `0x0041` Bind → `0x0046(Attr=0x0C)` Activate**.

### 6.1 `ResolveSubblock (0x0057)` & `GetSubblockParamCount (0x002B)`

- **`ENGINE : 0x0057` Request (84B)**: `parent_h (16B) + !III(mode_or_slot, 0, 0) + 3×\x00SEQ(0) + !II(0, 0) + 3×\x00SEQ(0)`.
  - Modes on `function_router`: `0=Inserts, 1=Input, 2=Dynamics, 3=EQ, 4=Sends, 5=Pan, 6=Groups, 7=Output, 8=HEAT`.
  - Valid reply: `len >= 20`, `rep[0] == 0x31 ('1')`, non-zero `hid` → handle is `rep[1:17]`.
  - **Async Retry**: If `rep[-1] == 0x42 (E_PENDING)`, sleep `100–120 ms` and retry (up to 12 times).
- **`ENGINE : 0x002B`**: Request `block_h (16B) + \x00SEQ(0)`; count all numeric UTF-16BE strings in the reply.

### 6.2 `BindParamBlock (0x0041)` Exact Layout & Parsing

- **Request** (see vector `bind_param_block_0041_request`): `pt_blk_h[:12] + !I(our_nid) + !IIII(our_nid, slot_base, 1, 8) + pack_utf16be(base_path) + \x00SEQ + !I(num_slots)` + `num_slots` entries of `pack_utf16be(f"{base_path}/{10910+i}") + !IIIIIII(0,0,7,0,0xFFFFFFFF,0,our_nid) + !II(slot_base+1+i, 1) + b"0000"` + `20×0x00 + 2×\x00SEQ(0)` (`base_path` is any unique client-chosen virtual path such as `"2ED111B9-B4E6-41C1-8D87-984079537185/6849/10909"` — `6849/10909` and `/10910+i` are arbitrary virtual node IDs, not magic constants).
- **Reply** (see vector `bind_param_block_0041_reply`): Because outer per-slot prefix framing varies across plugin/panner/routing subblocks, scanning from offset `16` for `pack("!I", pt_node_id)` validated by `0 < hid < 0x10000000`, `1 <= gen <= 100000`, and `chunk[12] ∈ {'0','1'}` is the proven cross-version framing method:
  - `tsil_id`: trailing `/(\d+)$` of the `"ProTools ..."` UTF-16BE string (match substring `ProTools [^\x00]*/(\d+)$` rather than bare `startswith` so short paths whose length prefix falls in printable ASCII cannot skew matching);
  - `name`: first UTF-16LE label after `00 ff ff 00 00 00 00 00 00` (empty insert slot is bare letter `"b"`; inactive plugin starts with `"@"`);
  - `initial_display`: UTF-16BE string appearing before the first `\x00\xff\xff` marker;
  - **Inline I/O Choice Lists**: Scan `00 11 00 00 00 00 + cnt (u16 BE) + 00 ff ff + 9×0x00`, then `cnt` items of 3 × `(u16 BE nchars + 2B pad + UTF-16BE)` (+ optional 4B zero) — list 0 = physical I/O, list 1 = buses.

### 6.3 Exact Multi-Step Control Sequences

- **AAX Plugin Mount/Replace/Unmount**: `0x0057(fn_router, 0)` → `0x0041(20)` → `0x0057(rh_ins, 10+slot_idx)` → `0x0041(16)` (`top[0]` = `no insert`) → traverse branch/category via `0x0057`+`0x0041` → confirm handle with `0x0046(et=2, comp=1)` `1→0`.
- **Plugin Parameter Nudge / Bypass / Window**: Parameter nudge via `et=1` Touch + `0x0046(et=0, comp=2, delta)` correlated by `tsil_id`; bypass via temporary `0x002F` + `0x0046(et=8)` `1→0` (read `prim=8`) + `0x0088`; window via temporary `0x002F` + `0x0046(Attr=80, val=1/0)` + `0x0088`.
- **Input / Output / Send A–J Routing**: `mode ∈ {1,7,4}`, `sub_slot = 10+send_idx` (Send) or `0` (In/Out) → `0x0041(8)` + activate `0x0C` → pick category handle → `0x0046(et=0, comp=2, delta)` → 120 ms → `0x0046(et=8, comp=1)` `1→0` (callback loop MUST ACK `0x0045`!).
- **5.1 / 7.1.2 & Atmos Panning**:
  - **Mono 2D XY (`p23=56`) — Inverted Y-Axis Erratum**: `p23=56` uses an **inverted front/rear Y-axis** (`0 = Front`, `100 = Rear`; `x`: `0 = Left`, `100 = Right`)! When converting from conventional `y_front` (`100 = Front`, `0 = Rear`), compute **`pt_y = 100 - clamp(y_front, 0, 100)`** and encode `pt_y * 101 + clamp(x, 0, 100)`. MUST wrap mode-5 `Front` and `Front/Rear` axis handles in `et=1` Touch.
  - **Stereo Surround/Atmos Tracks (Dual Pucks)**: `p23=56` is mono-only and misbehaves on stereo surround tracks. Clients MUST write Mode-5 channel axis handles directly (`Left Front`, `Left Front/Rear`, `Right Front`, `Right Front/Rear`, `Left Height`, `Right Height`) wrapped in `et=1` Touch; note Mode-5 `Front/Rear` uses `0 = Rear, 100 = Front` (opposite of `p23=56`).
  - **Single-Axis Writes & Interlock**: Wrap each axis in Touch. Never silently zero `Size` when `Size > 0` disables `Divergence`.

---

## 7. Standalone Activation, Four-Layer Focus & EUBM UDP Metering

### 7.1 `RemoteAssignSurfaces (0x0014)` & Strip Visibility (`0x006F`)

- **`NODE : 0x0014` Request** (one per function `fn`, e.g., `6`, `63`, `73`):
  ```text
  ncd = !8i(loc_slot, 0, loc_slot, 1, 0, 0, 0, 0) + pack_utf16be("") + 2×\x00SEQ(0) + 3×0x00
  payload = !I(our_nid) + \x00SEQ + !I(1) + pack_utf16be(f"EuDOF/Strip/{tr.hid}/{fn}")
          + !i(signed32(our_nid)) + !IIII(pt_nid, tr.hid, tr.gen, 0) + !IIII(our_nid, loc_proc, loc_gen, 0)
          + \x00SEQ + !I(1) + !i(fn) + ncd + \x00SEQ(0) + !I(0)
  ```
- **Local ID Allocation**: Allocate `loc_proc_id` and each `loc_slot` from the **same non-overlapping client permanent slot pool** (isolated from temporary `0x002F` cold-reads), with `loc_proc_gen = 1`. Multiple functions (`6`/`63`/`73`) on the same track share one `loc_proc_id` with distinct `loc_slot` values.
- **`0x0014` Reply (`meter_id, meter_gen` Extraction & Failure Criteria — see vector `assign_surface_0014_reply`)**: `[0:12]` = 12B response header, `[12:44]` = echoed `pt_track_handle (16B) + our_proc_handle (16B)`. From `p=44` → skip echoed `UTF-16BE` path (`4 + u32BE`) → skip optional `\x00SEQ` (`8 + u32BE`) → if `\x00SEQ` with `count >= 1`, `r_fn = !i` at `p+8` and `(_,_,_,_, meter_id, meter_gen, _, _) = !8i` at `p+12..p+44`. Treat `len(rep) < 56`, missing `\x00SEQ`, `count == 0`, or (for meter functions `63`/`73`) `meter_id <= 0` as assignment failure.
- **`ENGINE : 0x006F` (116B = `!29I`)**: `w[0..2]=pt_nid,tr.hid,tr.gen`, `w[3]=our_nid, w[4]=1, w[7]=3`, `w[10]=our_nid, w[11]=1, w[14]=1`, **`w[15]=0x0B`**, **`w[16]=1 (ON) / 0 (OFF)`**, `w[17]=loc_proc`, `w[18]=loc_gen`.

### 7.2 Node/Processor Attributes & Four-Layer Focus

- **Write Node Int Attr (`NODE : 0x0013`, 68B)**: `!IIIII(0x0A,0x0A,1,0,0) + \x00SEQ + !III(2,0,0) + \x00SEQ + !III(2, attr_id, val) + 2×\x00SEQ(0)` (use `0x5E=4`, `0x5F=4` for V2 meters).
- **Write Node String Attr (`NODE : 0x0013`)**: `!IIIII(0x0A,0x0A,1,0,1) + \x00SEQ + !I(2) + pack_utf16be("") + pack_utf16be(str_val) + \x00SEQ + !III(2, attr_id, 0) + 2×\x00SEQ(0)` (use `0x62` for `"127.0.0.1:<udp_port>"`, `0x4D` for Attention PID).
- **Read RPCs**: Node str `ATTR:0x0001(!I attr_id)`; Node int `ATTR:0x0004(!I attr_id)`; Session RIFF `ATTR:0x000A(\x00SEQ(0)+!I(1))` (scan printable UTF-16BE runs of `(0x00, 0x20..0x7E)` with length `>= 2` chars — entries containing `/` or ending in `.ptx` give the session path, and the remaining short stem or `.ptx` basename gives the session name); Proc str `ENGINE:0x0018(h+!I attr_id)` (`3=UID, 4=PID, 5=UserName`); Proc int `ENGINE:0x001B(h+!I attr_id)` → `!Ii(val, status)`.
- **Four Separate Focus Layers**: (1) Session metadata `ATTR:0x000A`; (2) Track selection `role=8` LED; (3) Attention `0x4D` (independent of selection); (4) DAW click focus `0x7F` + proc `0x80` (`0x01000000` = pan/output area; `0x71` = leftmost banked track PID).
- **Coexistence with Official `EuControl` / Avid S1 (Live-Verified on Pro Tools 2026.4)**:
  - Pro Tools `libEuCon2` natively supports multiple simultaneous EUCON surface nodes (`EuControl.app` + `MC_Client` + physical Avid S1 + third-party EuDOF clients run concurrently with zero unsafe slots).
  - Polling `0x71` (`LeftmostBankTrack`) accurately tracks Avid S1's live bank/nudge leftmost track (enabling seamless `S1 + 8` bank locking).
  - When `EuControl` is present, third-party clients MUST suppress outbound `0x71` writes by default to avoid bank-stealing conflicts; note that `EuControl` does not follow third-party `0x71` writes back onto S1.

### 7.3 `EUBM` UDP Metering (`0x0087` + `0x008D` + `MeterFormat` + 24B UDP)

- **`ENGINE : 0x0087` Subscribe/Unsubscribe**: `!I(our_nid) + \x00SEQ(unsub_pairs as !II) + \x00SEQ(sub_pairs as !II)`.
- **`ENGINE : 0x008D` (`RemoteVisibilityChangedV2`)**: `\x00SEQ(rem_cnt × !II mid,gen)` + `\x00SEQ(add_cnt × (!IIII mid,gen,vis_raw,fmt_raw + \x00SEQ + seq_len u32BE + ch_map uint8[seq_len]))` (1 byte per channel index). Reject `vis_raw==0xFFFFFFFF` (and evict any prior slot mapping for that handle!). `slot_index = vis_raw & 0xFFFF`.
- **`MeterFormat` Bitfield & 32-Bucket Table**:
  - `legs = (fmt >> 27) & 0x1F` (`* 2` if bit 16 set); `leg_params = popcount(fmt & 0xFF)`; `meter_params = popcount((fmt >> 12) & 0x0F)`; `total = meter_params + leg_params * legs`; `bucket` = smallest index `b` where `METER_BUCKET_SIZES[b] >= total`.
  - **`METER_BUCKET_SIZES[32]`**: `[4, 8, 13, 17, 21, 25, 29, 33, 37, 42, 46, 50, 54, 58, 62, 66, 70, 74, 78, 82, 86, 90, 94, 98, 102, 106, 110, 114, 118, 122, 126, 130]`.
- **24-Byte Little-Endian `EUBM` UDP Header (`<4sBBHIHHII`)**:
  - `magic=="EUBM"`, `version==1`, `0<=bucket<32`, `reserved`, `node_id==pt_node_id`, `first_slot`, `last_slot`, `seq`, `frame`.
  - Body: `count = last_slot - first_slot + 1`, `slot_size = (len(body) - count) // count` (must divide evenly and be a non-zero multiple of 4); `count × (slot_size/4)` little-endian `float32` values followed by `count` `updated` flag bytes (`0/1`).
  - Merge multi-range packets by `(bucket, slot_index)` accepting only strictly newer `(frame, seq)`. Classify explicitly into `invalid_nonfinite`, `truncated`, `sentinel_uninitialized (<= -999.0)`, `stale (updated==0)`, `silence_floor (<= -143.9)`, `ok`, `slot_missing`, `unmapped_008d`.

---

## 8. Production Client Invariants & Capability Scope

### 8.1 Ten Production Long-Run Invariants

1. **Persistently Reuse `0x0014` Strip Processors**: Assign `(local_proc_id, fader_local_slot, functions)` once per track per session and toggle only `0x006F(w15=0x0B, w16=1/0)` on bank switches (prevents linear bank-switch latency drift).
2. **Fixed Local UDP Port + Reused Meter Subscriptions**: Pro Tools does not seamlessly hot-swap UDP ports while `0x0087` is subscribed. Bind one fixed UDP port per connection epoch and reuse `(session, track_hid, track_gen, fn)` assignments; migration requires full `0x0087` unsub → wait `0x008D` removal → `0x0013` `0x62` → re-sub → wait new `0x008D`.
3. **Slot-Pool Isolation & Mandatory Cold-Read `0x0088`**: Keep long-lived slots permanently reserved, always `0x0088`-unbind temporary cold-reads in `finally`, quarantine failed unbinds, and skip reserved/quarantined slots on wrap-around.
4. **Long-Lived Subscription Governance Across `0x0015` Topology Changes**: Debounce `0x0015` bursts for `150–300 ms`, then re-read `0x000A` session metadata and `0x0002` roots to distinguish in-session track edits from session switches. If the session name/path changed, track GUID overlap is empty, or stale strip release fails, perform a clean reconnect; otherwise migrate still-valid `(guid, hid, gen)` bindings and send `0x006F(w15=0x0B, w16=0)` to vanished strips (never clear local strip tables while leaving server-side processors active, and never release old-session handles over a new session).
5. **Multi-Layer Handle Validation & Pre-Commit Recheck**: Stamp handles with `(client_id, conn_epoch, session_gen, hid, gen)`; verify inside the connection lock after `ensure_connected()`, and recheck `session_gen` immediately before final commit frames of multi-step writes.
6. **Paired Hardware Touch**: Wrap fader, automation, knob, and 2D/3D panner writes in `et=1` Touch and release all active Touches on teardown/error.
7. **Routing & Record-Arm Hygiene**: ACK `0x0045`; never blind-retry mutating Send deltas on timeout (reconnect and read back); rely on live readback rather than write caches when Record Arm restricts automation modes.
8. **Rotate `our_node_id` on Reconnect**: Prevent Pro Tools from conflating a new attachment with a tearing-down mDNS registration.
9. **Native In-Process mDNS & Multi-Client Coexistence**: Use OS-native in-process Bonjour registration (e.g., macOS `<dns_sd.h>` `DNSServiceRegister`) to prevent orphaned `dns-sd` processes from making Pro Tools flash red on EUCON; keep `node_num >= 2,000,000` disjoint from Avid's `pid * 10`, and suppress `0x71` writes when `EuControl` is running.
10. **Deadlock-Free Callback Teardown on Port Rotation**: Pro Tools rotates its loopback EuDOF port on relaunch; guard callback/keepalive/UDP loops with an explicit atomic `conn_active` flag and exit on `POLLNVAL | POLLERR | POLLHUP` so closing sockets during reconnect never deadlocks thread joins.

### 8.2 Capability Scope Summary (Pro Tools Studio 2026.4)

- **Fully Verified**: Unlimited track tree (GUID/Unicode/color/live mutations), 1024-step faders + Touch + Mute/Solo/Select/RecArm/InputMon + 6 automation modes + off-bank unselected live pushback, ~50 Hz calibrated `EUBM` Main (tracks Pre-Fader setting) & Dynamics GR, 5.1 & 7.1.2 panning, full AAX plugin catalog/mount/replace/unmount/300+ params/bypass/window, Input/Output/Send A–J routing & levels, transport & lamp cold-read, 4-layer Focus & Attention, 1,211 global commands ([`catalog/`](catalog/)).
- **Out of Scope / Host-Edition Gated**: No audio DSP/PCM stream; Ultimate/HDX-only features (`p23=111` PEC/Direct meters, Trim/Preview/Capture) and dedicated hardware protocols (S1/S3/S6 OLED firmware, XMON) remain governed by Pro Tools edition/hardware.

---

## 9. Complete 35-Opcode Registry & 22 Reference Wire Vectors

### 9.1 All 35 Verified Opcodes

Machine-readable tables: [`schema/constants.json`](schema/constants.json) · [`schema/opcodes.csv`](schema/opcodes.csv).

| Dir | Mode | `iface` | `meth` | `kind` | Name & Summary |
|---|---|---|---:|---:|---|
| `c → pt` | RPC | `0x967A2F2C` | `0x0001` | `2` | `GetNodeInfo` (`00000000` → first 4B = `pt_node_id`) |
| `c → pt` | RPC | `0x967A2F2C` | `0x0002` | `2` | `GetRootObjects` (empty → all root 16B handles) |
| `c → pt` | RPC | `0x967A2F2C` | `0x000B` | `2` | `AttachToNode` (attach surface & trigger reverse callback TCP) |
| `c → pt` | One-way | `0x967A2F2C` | `0x0013` | `2` | `SetNodeAttribute` (int `0x5E`/`0x5F=4` or str `0x62`/`0x4D`) |
| `c → pt` | RPC | `0x967A2F2C` | `0x0014` | `2` | `RemoteAssignSurfaces` (assign virtual strip & return `meter_id/gen`) |
| `c → pt` | One-way | `0x967A2F2C` | `0x0018` | `2` | `ClientKeepalive` (4B `our_node_id` every `4.0 s`) |
| `pt → c` | CB RPC | `0x967A2F2C` | `0x0012` | `2` | `RemoteGetSurfaceInfo` (**MUST reply 56B**) |
| `pt → c` | CB RPC | `0x967A2F2C` | `0x0015` | `2` | `TopologyRebuildSync` (**MUST reply 8B `00000001 00000000`**) |
| `pt → c` | CB Push | `0x967A2F2C` | `0x0018` | `2` | `ServerHeartbeat` (~6 s bursts) |
| `c → pt` | RPC | `0x2C390D58` | `0x0001` | `1` | `RemoteGetStringAttributeByIntW` (`0x4D`/`0x71`/`0x7F`) |
| `c → pt` | RPC | `0x2C390D58` | `0x0004` | `1` | `RemoteGetIntAttributeByInt` (read node uint32 attr) |
| `c → pt` | RPC | `0x2C390D58` | `0x000A` | `1` | `RemoteGetAllAttributesForOneObjectRIFF` (session metadata) |
| `pt → c` | CB RPC | `0x2C390D58` | `0x0004` | `1` | `TrackListMutationSync` (**MUST reply 8B `00000000 00000000`**) |
| `c → pt` | RPC | `0xC4BD3600` | `0x0018` | `3` | `RemoteViaNodeGetStringAttributeByIntW` (`3=UID, 4=PID, 5=UserName`) |
| `c → pt` | RPC | `0xC4BD3600` | `0x001B` | `3` | `RemoteViaNodeGetIntAttributeByInt` (`0x80` click focus area) |
| `c → pt` | RPC | `0xC4BD3600` | `0x0021` | `3` | `GetPropertyBag` (GUID, track type, ARGB color) |
| `c → pt` | RPC | `0xC4BD3600` | `0x002A` | `3` | `EnumerateLeafControls` (leaf command controls) |
| `c → pt` | RPC | `0xC4BD3600` | `0x002B` | `3` | `GetSubblockParamCount` (subblock parameter count) |
| `c → pt` | RPC | `0xC4BD3600` | `0x002F` | `3` | `BindControl` (bind & cold-read fader/text/lamp/enum) |
| `c → pt` | RPC | `0xC4BD3600` | `0x0041` | `3` | `BindParamBlock` (batch-bind subblock slots & inline I/O choices) |
| `c → pt` | One-way | `0xC4BD3600` | `0x0046` | `3` | `SendControlEvent / SetSurfaceAttr` (116B value/Touch/pulse/attrs) |
| `c → pt` | RPC | `0xC4BD3600` | `0x0057` | `3` | `ResolveSubblock` (dynamic subblock, `0x42` retry) |
| `c → pt` | RPC | `0xC4BD3600` | `0x0067` | `3` | `EnumerateChildren` (`name, handle, role, nt, p23`) |
| `c → pt` | One-way | `0xC4BD3600` | `0x006F` | `3` | `RemoteViaNodeProcessorSend` (116B `w15=0x0B` visibility) |
| `c → pt` | One-way | `0xC4BD3600` | `0x0087` | `3` | `SubscribeMeters` (`EUBM` subscribe/unsubscribe pairs) |
| `c → pt` | One-way | `0xC4BD3600` | `0x0088` | `3` | `UnbindControl` (32B unbind local slot) |
| `pt → c` | CB Push | `0xC4BD3600` | `0x0000` | `3` | `TSILParameterUpdates` (`TSIL/leanhean` knob/plugin values & text) |
| `pt → c` | CB RPC | `0xC4BD3600` | `0x0007` | `3` | `RemoteTransferTable` (17 value tables; **MUST reply 4B `00000000`**) |
| `pt → c` | CB RPC | `0xC4BD3600` | `0x0045` | `3` | `SubblockRebuildSync` (196B/124B; **MUST reply 4B `00000000`**) |
| `pt → c` | CB Push | `0xC4BD3600` | `0x0046` | `3` | `ControlFeedbackEvent` (116B `prim=0` fader / `prim=8` bypass) |
| `pt → c` | CB RPC | `0xC4BD3600` | `0x004D` | `3` | `SurfaceFreezeSync` (**MUST reply 8B `00000001 00000000`**) |
| `pt → c` | CB RPC | `0xC4BD3600` | `0x0072` | `3` | `ScaleSync` (**MUST reply 4B `00000000`**) |
| `pt → c` | CB Push | `0xC4BD3600` | `0x007D` | `3` | `TrackColorChanged` (116B ARGB color change) |
| `pt → c` | CB RPC | `0xC4BD3600` | `0x0083` | `3` | `ScaleSyncSecondary` (**MUST reply 4B `00000000`**) |
| `pt → c` | CB Push | `0xC4BD3600` | `0x008C` | `3` | `TransportClockTick` (8B monotonic tick) |
| `pt → c` | CB Push | `0xC4BD3600` | `0x008D` | `3` | `RemoteVisibilityChangedV2` (delta meter slot map & `MeterFormat`) |

### 9.2 22 End-to-End Reference Wire Vectors

All **22** code-verified, sanitized hex vectors live in [`vectors/reference_vectors.json`](vectors/reference_vectors.json) (synthetic `pt_node_id = 0x11223344`, `our_node_id = 0x55667788`; note that each vector is an independent unit test — e.g. `meter_map_008d_callback` tests `bucket=0` while `eubm_single_slot_minus30dbfs` independently tests `bucket=1`), covering: `0x0018` full TCP frame, `0x000B` attach request, `0x0012` 56B reply, `0x0021` PropertyBag, `0x002F` bind request, `0x0088` unbind, `0x002F` transport lamp record, `0x0046` unity fader write, `0x0057` resolve subblock, `0x0000` TSIL float+text push, `0x0014` assign surface request & reply, `0x006F` visibility ON, `0x0013` int (`0x5E=4`) & string (`0x62` UDP addr), `0x0087` subscribe, `0x008D` delta map, `EUBM` 57B `-30.0 dBFS` UDP datagram, `0x0007` value table callback, `0x0067` children reply, and `0x0041` param-block request & reply (with `tsil_id` and inline I/O choice list).
