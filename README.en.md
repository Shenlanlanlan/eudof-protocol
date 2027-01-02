# Pro Tools Native EuDOF / EUBM Protocol

[简体中文](README.md) | **English**

**Direct, standalone access to Pro Tools' native control-surface protocol — without EuControl, without Avid hardware, and without HUI.**

This repository documents the architecture, capabilities, binary wire format, and reference test vectors of Pro Tools' embedded **`EuDOF` (TCP)** and **`EUBM` (UDP)** protocol, enabling engineers and researchers to build independent integrations in any language.

---

## Background: What Are EUCON, EuDOF, and EUBM?

**EUCON** (*Extended User Control*) is Avid's high-speed Ethernet control protocol for Pro Tools, originally built to surpass legacy MIDI/HUI with unlimited track counts, full Unicode track names, high-resolution faders, surround/Atmos panning, deep AAX plugin control, and real-time metering. In normal setups, users only see the outer half of EUCON: `EuControl` middleware talking to Avid hardware surfaces (S1, S3, S4, S6) or the Avid Control app.

Inside Pro Tools itself, however, lives an embedded native EUCON engine (`libEuCon2`) that communicates over local loopback (`127.0.0.1`) using two companion binary protocols:

- **`EuDOF` (EUCON Distributed Object Framework — TCP)**: The bidirectional RPC and event-push layer. It models the entire Pro Tools session as live objects (tracks, channel strips, inserts, sends, panners, transport, focus, and 1,200+ DAW commands), supporting both on-demand queries/writes and real-time state pushbacks.
- **`EUBM` (EUCON Batched Metering — UDP)**: The high-frequency (~50 Hz) UDP datagram stream (identified by the 4-byte `EUBM` magic header) that carries calibrated real-time audio level meters in dBFS alongside Dynamics gain-reduction readings.

### The Core Discovery: Accessibility & Engineering Viability

Once Avid's free EuControl / EUCON Workstation runtime library (`/usr/local/lib/libEuCon2.dylib`) is installed and **Enable EUCON** is checked in Pro Tools (*Setup → Peripherals → Ethernet Controllers*), Pro Tools exposes `EuDOF` and `EUBM` directly on `127.0.0.1` via Bonjour.

1. **Directly Accessible**: Any local process can discover Pro Tools, complete the handshake, and attach as a native control surface — **without running `EuControl.app` and without any Avid hardware attached** (and at runtime without `MC_Client` either).
2. **Engineering-Viable**: Once a client handles the connection lifecycle (streaming framing, keepalive, callback ACKs, virtual strip visibility, and V2 meter negotiation), Pro Tools delivers a complete, responsive, real-time bidirectional control plane ready for real-world software and hardware products.

| Interface | Strengths | Structural Limitations |
|---|---|---|
| **HUI (MIDI)** | Universal, zero extra software | 8-track bank ceiling, coarse faders, 4-char names, minimal plugin/surround/meter support |
| **PTSL (Scripting SDK)** | Official API for session, edit, clip & bounce workflows | Request/response scripting model — not designed for real-time faders, Touch gestures, or 50 Hz metering |
| **EUCON via EuControl** | Full native DAW control | Tied to `EuControl` middleware and Avid hardware/apps |
| **Direct EuDOF / EUBM** | **Native real-time bidirectional control + ~50 Hz calibrated metering directly against Pro Tools** | Loopback-only (`127.0.0.1`), control & metering plane only (no audio DSP stream) |

```text
  Conventional EUCON Stack                    Direct EuDOF / EUBM Access
  ────────────────────────                    ──────────────────────────
  [ Avid Hardware / App ]                     [ Any Independent Local Process ]
             │                                  (SDK, Bridge, Agent, Surface)
      [ EuControl ]                                           │
             │                                     Loopback 127.0.0.1
      [ Pro Tools ]                              EuDOF (TCP) + EUBM (UDP)
                                                              │
                                                        [ Pro Tools ]
                                                   (Enable EUCON = ON only)
```

---

## What You Can Build With This

Opening up Pro Tools' native control plane unlocks a wide spectrum of applications across audio engineering, hardware, and automation:

- **Protocol Bridges for Existing Hardware**: Translate third-party control surfaces, MIDI/OSC controllers, or studio consoles directly into native Pro Tools control — replacing cramped 8-channel HUI with unlimited tracks, full Unicode labels, track colors, and native plugin/panning access.
- **Custom Hardware Control Surfaces**: Build motorized-fader consoles, tactile surround/Atmos 3D joysticks, dedicated EQ/compressor knob boxes, or custom studio meter bridges backed by a lightweight host bridge daemon.
- **AI Agents & Intelligent Mixing Assistants**: Give AI agents real-time visibility into track trees, live dBFS/GR meters, plugin parameters, routing, and transport — enabling closed-loop assisted mixing, gain staging, session setup, and conversational DAW control.
- **Cross-Language SDKs & Custom UIs**: Implement native Pro Tools libraries in C++, Rust, Go, Python, Swift, or TypeScript to power web/tablet mixers, Stream Deck integrations, post-production workflows, or accessibility interfaces for visually impaired engineers.
- **Broadcast, Live Show Control & Studio Telemetry**: Connect Pro Tools to OSC/DMX/show-control rigs, live tally & record-arm indicators, external studio displays, and automated QA or monitoring pipelines.

---

## Core Capabilities & Technical Scope

- **Session & Track Tree**: Unlimited tracks with stable GUIDs, types, Unicode names, colors, and live rename/color/topology updates.
- **Real-Time Mixing & Automation**: High-resolution dB faders, Touch gestures, Mute/Solo/Record Arm/Input Monitor, 6 automation modes, and live automation fader pushback on any track (including unselected tracks past channel 8).
- **Live ~50 Hz Metering (`EUBM`)**: Calibrated main track meters in dBFS (automatically tracking Pro Tools' *Pre-Fader Metering* setting) plus Dynamics gain reduction.
- **Surround & Atmos Panning**: 5.1 and 7.1.2 panning (`Front`, `Front/Rear`, `Height`, `LFE`, `Size`, `Divergence`) with hardware Touch and parameter-lock semantics.
- **AAX Inserts, Routing & Commands**: Insert mounting/unmounting/bypass/parameter control, Input/Output/Send A–J routing & Send levels, transport cold-read, 4-layer Focus & Attention, and 1,200+ global DAW commands.
- **Technical Scope**: Tested on macOS with Pro Tools Studio 2026.4. Covers the control, metadata, and metering plane (not audio streams); features gated by Pro Tools Ultimate/HDX (such as PEC/Direct meters or Trim/Preview/Capture) or dedicated hardware (such as external monitor controllers) remain governed by Pro Tools itself.

---

## Repository Layout & Reading Guide

This repository uses a clean **"one README + one complete master specification + machine-readable data"** layout — no fragmented multi-doc trees. Any developer or AI agent can implement an independent client from scratch in any language using `PROTOCOL.en.md` and the datasets below:

| File / Directory | Description |
|---|---|
| **[`PROTOCOL.en.md`](PROTOCOL.en.md)** ([简体中文](PROTOCOL.md)) | **Single complete master specification**: structured bottom-up from Architecture & Object Tree → Discovery & Primitives → Handshake & 7 Mandatory Callbacks → Tree Enumeration → Controls & `0x0046`/`TSIL` Events → Dynamic Subblocks (Plugins/Routing/3D Pan) → Standalone Activation & `EUBM` Metering → 10 Production Invariants → 35-Opcode Registry & 22-Vector Index |
| **Reference Implementation: [`open-ptcon`](https://github.com/Shenlanlanlan/open-ptcon)** | Zero-dependency C++20 production bridge engine built on this spec (OSC, Surround/Atmos Panner, Open MCU MIDI consoles, and live Avid S1 / `EuControl` coexistence) |
| [`schema/constants.json`](schema/constants.json) · [`schema/opcodes.csv`](schema/opcodes.csv) | All 35 verified opcodes, interface constants, attribute IDs, `p23`/`0x0067` role tables, and the 32-entry `EUBM` bucket table |
| [`catalog/global_commands_pt2026_4.json`](catalog/global_commands_pt2026_4.json) · [`.csv`](catalog/global_commands_pt2026_4.csv) | Complete **1,211** Pro Tools Studio 2026.4 global commands across 24 root categories |
| [`vectors/reference_vectors.json`](vectors/reference_vectors.json) | **22** code-verified, sanitized end-to-end hex wire vectors (handshake, value table, PropertyBag, child enumeration, bind/cold-read, fader, subblock & `0x0041` param-block/inline I/O lists, TSIL, strip assignment, visibility, meter map, and `EUBM` UDP) for unit-testing encoders/decoders in any language |

---

## Methodology, Compliance & License

- **Research & Testing Statement**: The protocol documentation and live verification testing in this repository were completed using **Gemini Neon** and **GPT 6.3 Astra**, with the goal of enabling **interoperability** between third-party software/hardware and Pro Tools.
- **Scope & Compliance**:
  - This work is based on **local loopback communication observation and live behavioral testing**; it does **not** modify, decompile, crack, or bypass Pro Tools or any licensing mechanism.
  - This repository contains and distributes **no** proprietary Avid / Pro Tools source code, binaries (such as `libEuCon2.dylib`), official configuration files, or copyrighted software assets. All documented interactions rely solely on a legally installed environment where the user explicitly enables `Enable EUCON`.
- **License & Trademarks**: Released under the [MIT License](LICENSE). This project documents independent protocol research and is not affiliated with Avid Technology, Inc. *Avid*, *Pro Tools*, and *EUCON* are registered trademarks of Avid Technology, Inc.
