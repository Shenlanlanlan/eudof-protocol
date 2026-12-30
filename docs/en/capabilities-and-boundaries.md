# Capabilities & Practical Boundaries

**English** | [简体中文](../zh/capabilities-and-boundaries.md)

This document summarizes what Pro Tools exposes over its native `EuDOF` / `EUBM` interface, which behaviors are confirmed to work standalone, important protocol caveats to watch for, and where edition or hardware boundaries begin.

> **Reference Environment**: Verified on macOS with **Pro Tools Studio 2026.4**, including repeated cold restarts with zero `EuControl`, zero `MC_Client`, and zero Avid hardware.

---

## Capability Overview by Domain

| Domain | Standalone Support | Key Capabilities | Practical Notes & Boundaries |
|---|---|---|---|
| **Session & Tracks** | **Full** | Enumerate full track tree (no 8-track limit); GUID, type, Unicode name, color; live rename & color callbacks; Hidden vs Inactive visibility | Hidden tracks remain enumerated; Inactive tracks are removed until reactivated (handle generation increments). Prefer GUID over name to avoid duplicate-name ambiguity. |
| **Faders & Channel Strips** | **Full** | Cold-read & write volume in dB (`0..1023` via value table); 50 Hz Touch fader streams; Mute, Solo, Record Arm, Input Monitor, Select; works on tracks #9, #25+ | Mute/Solo/Select/Input Monitor act as toggle impulses (unlike Record Arm which accepts direct `0/1`). Selection LED supports cold-read via `0x002F` (`role=8, prim=1`). |
| **Automation** | **Full (Core)** | Read/write all 6 modes (Off, Read, Write, Touch, Latch, Touch/Latch); Touch curve recording; **live automation fader pushback on any unselected/off-bank track** | Live pushback requires declaring virtual strip visibility (`0x0014` + `0x006F w15=0x0B=1`). Trim / Preview / Capture require Pro Tools Ultimate licensing. |
| **Live Metering (`EUBM`)** | **Full (Main + GR)** | ~50 Hz UDP calibrated Main meter (`p23=63`, dBFS) and Dynamics Gain Reduction (`p23=73`, `legs[0]` in dB) | Requires Meter API V4 negotiation (`0x5E=4`, `0x5F=4`) on cold start. `p23=63` switches automatically between Post-Fader and Pre-Fader when *Options → Pre-Fader Metering* is toggled. `p23=111` is Ultimate/HDX PEC/Direct only (inactive on Studio). |
| **Surround & Atmos Panning** | **Full (5.1 / 7.1.2)** | 5.1 & 7.1.2 X/Y/Z panning, Front/Rear unlink, Center, LFE, Size, Divergence | Must bracket writes with hardware Touch (`event_type=1`) on the actual mode-5 axis handles. When `Size > 0`, Pro Tools locks all 3 Divergence axes. Dolby Atmos Object Renderer metadata requires a separate renderer environment. |
| **AAX Insert Plugins** | **Core** | List inserts on slots A–J; mount & unmount plugins; toggle slot bypass; adjust parameters by relative delta; request plugin window open/close | Slot bypass callback (`prim=8`) polarity is `1 = active/in`, `0 = bypassed`. Plugin window requests (`AttrShowPlugin=80`) do not return GUI-level confirmation. Preset switching and multi-page absolute writes remain unmapped. |
| **Routing & Sends** | **Core** | Assign Input, Output, and Send A–J by category delta; Touch-wrapped Send level control; Send list readback | Send assignment (`0x0057`) can time out *after* Pro Tools has applied the change — recover by reconnecting and reading back rather than blindly retrying. Creating brand-new I/O paths is not exposed natively over EuDOF. |
| **Transport & Focus** | **Full** | Cold-read `Play`, `Stop`, `Play/Stop` lamps; **4-layer Focus & Attention** (Session, Selection, Attention Track, DAW UI Click Focus) | See §2 below for how the four focus layers differ. |
| **Global Command Tree** | **Full (Discovery)** | Discover and bind 1,200+ Pro Tools menu/transport/editing commands (identical tree under `Artist` and `S6` surface classes) | Command paths cover transport, editing, automation write-enable lanes, and views; individual write-command side effects should be tested selectively. |

---

## 2. Understanding the Four Independent Focus Layers

A common pitfall when integrating with Pro Tools is assuming there is a single "focused track." Pro Tools maintains **four independent layers**:

1. **Session Metadata (`0x2C390D58 : 0x000A`)**: Identifies the open session name/path only — never track focus.
2. **Track Selection (Single & Multi-Select)**: Reflected on each track strip's `role=8` (`Select`) LED (`prim=1`). Supports both cold-read (`0x002F`) and live push (`0x0046`), accurately tracking multi-track selections.
3. **Attention Track (`Node attr 0x4D`)**: Controller-level focus used to pin a track's plugins/EQ/pan to a control surface **without changing track selection**. Can be written, cleared, and cold-read independently.
4. **DAW UI Click Focus (`Node attr 0x7F` + `Proc attr 0x80`)**: Tracks the last track and area/slot (such as the Pan or Insert window button) clicked by the user inside Pro Tools' GUI.

---

## 3. Clarification on `EUBM` Meter Roles (`63` / `73` / `111`)

Track processors expose three meter roles, whose exact semantics are often misunderstood:

- **`p23 = 63` (`meter_main`)**: Primary track meter in dBFS. **This is also the Pre-Fader meter** — toggling Pro Tools' *Options → Pre-Fader Metering* switches `p23 = 63` immediately between Post-Fader and Pre-Fader readings.
- **`p23 = 73` (`meter_gr`)**: Dynamics Gain Reduction meter (`legs[0]` tracks live compressor reduction in dB and drops to `0.0 dB` on plugin bypass; additional legs are present in the format word but unverified).
- **`p23 = 111` (`meter_pec_direct`)**: **Not** a Pre-Fader meter; it corresponds to the **PEC/Direct dual-leg meter** role used in Pro Tools Ultimate / HDX post-production workflows (bit 16 doubles the channel count). In live testing on Pro Tools Studio 2026.4, Pro Tools outputs no active meter slot data for this role regardless of Pre-Fader, Input Monitor, or Record Arm state.

---

## 4. Technical Scope & Platform Notes

- **Control & Metering Plane**: EuDOF and EUBM carry DAW control, metadata, and meter readings. Audio transport remains in CoreAudio, AAX, and bounce exports.
- **Edition-Dependent Features**: Capabilities gated to Pro Tools Ultimate / HDX (such as PEC/Direct meters, Trim/Preview/Capture automation, and Dolby Atmos Object Renderer metadata) remain controlled by the running Pro Tools license.
- **Hardware-Specific Surfaces**: Dedicated EUCON monitor controllers (Talkback, Dim, Cut, speaker switching), multi-workstation KVM focus, Avid Control tablet pages, Surface Layouts/Soft Keys, and Jog/Shuttle wheels depend on dedicated hardware or companion apps.
- **Platform Note**: Bonjour discovery and callback registration are documented on macOS; the underlying TCP/UDP wire framing is platform-independent.
