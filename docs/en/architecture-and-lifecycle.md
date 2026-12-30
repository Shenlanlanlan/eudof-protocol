# Architecture & Connection Lifecycle

**English** | [简体中文](../zh/architecture-and-lifecycle.md)

This guide introduces the **mental model and connection lifecycle** of Pro Tools' native local control protocols — **`EuDOF`** (*EUCON Distributed Object Framework*, TCP) and **`EUBM`** (*EUCON Batched Metering*, UDP) — from scratch. Read this before diving into the byte-level [Wire Protocol Specification](wire-protocol.md).

---

## 1. Two-Plane Local Architecture

When **Enable EUCON** is checked in Pro Tools (*Setup → Peripherals → Ethernet Controllers*), Pro Tools embeds a local EUCON proxy directly inside its own process (`libEuCon2`). Rather than using a single request/response socket, the protocol uses **two TCP connections plus one optional UDP channel**, all over `127.0.0.1`:

```text
  Client Process (127.0.0.1)                     Pro Tools Process (127.0.0.1)
  ──────────────────────────                     ─────────────────────────────
  1. Outbound RPC Socket      ── TCP requests ─► _eucon_proxy._tcp :<pt_port>
                              ◄── TCP replies ── (Discovery, queries, writes)

  2. Inbound Callback Socket  ◄── TCP pushes ─── Connects back to client's
     (registered via Bonjour) ── sync ACKs ────► advertised _eucon._tcp :<cb_port>
                                                 (Value tables, live events, topology)

  3. UDP Meter Receiver       ◄── UDP ~50 Hz ─── EUBM calibrated meter datagrams
     (127.0.0.1:<udp_port>)                      (Main dBFS, Gain Reduction)
```

> **Runtime Library Note**: Pro Tools' `EuCon.bundle` dynamically loads `/usr/local/lib/libEuCon2.dylib`, which is installed by Avid's free EuControl / EUCON Workstation package (no Avid hardware or paid license required). When *Enable EUCON* is checked, `libEuCon2.dylib` launches `MC_Client.app` once during Pro Tools startup. At runtime, neither `EuControl.app` nor `MC_Client.app` needs to stay running — Pro Tools continues advertising `_eucon_proxy._tcp` directly and serves independent clients.

---

## 2. End-to-End Connection Lifecycle

A reliable standalone client moves through six stages:

### Stage 1 — Local Discovery & Callback Advertisement
1. **Find Pro Tools**: Browse `_eucon_proxy._tcp.local.` via Bonjour/mDNS to resolve Pro Tools' dynamic loopback TCP port.
2. **Expose Callback Listener**: Bind a local TCP server on `127.0.0.1:<cb_port>` and advertise an `_eucon._tcp.local.` Bonjour service carrying your client's node identity and `NET_ADDR=127.0.0.1:<cb_port>`. Pro Tools uses this record to open the reverse callback TCP channel back to you.

### Stage 2 — Handshake & Value-Table Sync
1. Connect to Pro Tools' TCP port and query its node ID (`0x0002`) and root processor handle (`0x0001`).
2. Call `AttachToNode (0x000B)`. Pro Tools immediately connects to your callback listener and pushes:
   - A surface-info request (`0x0012`) requiring a structured 56-byte reply.
   - 17 built-in value tables (`0x0007`, including the exact fader dB, pan, and automation-mode lookup tables) and readiness syncs (`0x004D`, `0x0072`, `0x0083`) — each requiring a synchronous ACK reply on the callback socket.

### Stage 3 — Standalone Feature Activation
Two lightweight activation steps are required when operating **without `EuControl` running**:

1. **Negotiate V2 Metering (`0x0013` node attrs `0x5E = 4`, `0x5F = 4`)**:
   - On a cold start without `EuControl`, Pro Tools defaults to a legacy meter visibility mode that does not allocate usable `EUBM` slots.
   - Setting `SurfaceMeterAPIVersion (0x5E) = 4` and `ProcessorMeterAPIVersion (0x5F) = 4` switches Pro Tools immediately to V2 visibility maps (`0x008D`) and calibrated UDP `EUBM` streaming.
2. **Declare Virtual Strip Visibility (`0x0014` + `0x006F attr 0x0B = 1`)**:
   - Pro Tools only broadcasts real-time automation fader pushback (`0x0046`) for tracks it believes are currently visible on a control surface strip.
   - Assigning a virtual strip via `RemoteAssignSurfaces (0x0014)` and sending processor attribute `0x0B = 1` via `0x006F` unlocks live automation pushback for **any track** — even unselected tracks outside channels 1–8.

### Stage 4 — Keepalive & Callback Health
- **Client Heartbeat (`0x0018`)**: Pro Tools stops pushing inbound callbacks after ~23–27 seconds of silence unless the client periodically sends a keepalive frame carrying its node ID. A `4.0 s` monotonic interval keeps the callback channel alive indefinitely.
- **Topology Mutation ACKs (`0x2C390D58:0x0004` & `0x967A2F2C:0x0015`)**: Whenever tracks are created/deleted or a session switches, Pro Tools sends synchronous callbacks on the inbound channel. Replying promptly with 8-byte `00000000 00000000` (`0x0004`) and 8-byte `00000001 00000000` (`0x0015`) prevents silent node eviction and polling stalls.

### Stage 5 — Runtime Operation (Queries, Subscriptions & Control)
- **Object Tree**: Pro Tools models sessions as a tree of processors (Root → Tracks → Channel-Strip Controls & Sub-Blocks such as Inserts, Pan, Sends, Input, Output).
- **Handles & Epochs**: Every object is addressed by a `(node_id, handle_id, handle_gen, flags)` handle. Handles are only valid for the current connection session and track lifecycle — track identity should always be anchored to the track's persistent **GUID**, not its display name or track index.
- **Control Binding (`0x002F`)**: Binding a control both returns its current state (cold-read) and subscribes your client to subsequent live change events (`0x0046` or `TSIL 0x0000`).

### Stage 6 — Clean Teardown
Before closing sockets:
1. Release any active hardware **Touch** states (`event_type = 1, val = 0`) so automation lanes are never left latched.
2. Clear virtual strip visibility (`0x006F attr 0x0B = 0`) for all registered strips.
3. Unregister the client's Bonjour callback advertisement.

---

## 3. Essential Engineering Invariants

To build a production-grade client that stays stable across long sessions, follow these five rules:

1. **Persistent Streaming Framing**: Never discard partial TCP frames on read timeouts; buffer incrementally across arbitrary chunk boundaries and validate frame length bounds (`16 B .. 16 MiB`).
2. **Strict RPC Pairing & Epoch Isolation**: Serialize writes on the RPC socket and verify `(reply.iface, reply.meth)` matches the request. If a mismatch or timeout occurs, treat that TCP stream as tainted and perform a clean reconnect rather than continuing on a desynchronized stream.
3. **Hardware Touch Bracketing**: Continuous controls in automation or multi-channel panning (especially 5.1 / 7.1.2 panners) require explicit Touch Down (`event_type = 1, val = 1`) before writing values and Touch Up (`val = 0`) afterward. Without Touch, Pro Tools may echo values over `0x002F` without actually moving audio or UI.
4. **No Blind Retries on Routing Timeouts**: Send-assignment RPCs (`0x0057`) can occasionally time out *after* Pro Tools has already applied the change. Recover by reconnecting cleanly and reading back the Send list rather than re-sending the increment.
5. **Respect Independent Focus Layers**: Session metadata, selected tracks, controller Attention track, and DAW UI click focus are four separate mechanisms in Pro Tools — do not conflate them (see [Capabilities & Practical Boundaries](capabilities-and-boundaries.md)).
