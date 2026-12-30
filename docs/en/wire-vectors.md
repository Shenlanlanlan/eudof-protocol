# Annotated Reference Wire Vectors

**English** | [简体中文](../zh/wire-vectors.md)

This document provides sanitized, byte-accurate wire vectors for validating independent EuDOF / EUBM encoders and decoders in any language. Machine-readable hex fixtures are stored in [`vectors/reference_vectors.json`](../../vectors/reference_vectors.json).

---

## 1. Client Keepalive Frame (`0x967A2F2C : 0x0018`, 24 bytes total)

Full TCP frame carrying `our_node_id = 0x77AA1234`:
```text
00000014 000002cd 967a2f2c 00000000 0018 0002 77aa1234
```
- `00000014`: `frame_len = 20` (`16B header tail + 4B payload`)
- `000002cd`: `OBJ_NODE`
- `967a2f2c`: `IFACE_NODE`
- `00000000`: `flags = 0`
- `0018 0002`: `meth = 0x0018`, `kind = 2`
- `77aa1234`: `our_node_id` (big-endian `uint32`)

---

## 2. Meter API Version 4 Negotiation Payload (`0x967A2F2C : 0x0013`, 68 bytes)

Sets node integer attribute `0x5E (94) = 4` (`SurfaceMeterAPIVersion`). Replace `0000005e` with `0000005f` for `ProcessorMeterAPIVersion`.
```text
0000000a 0000000a 00000001 00000000 00000000
00534551 00000002 00000000 00000000
00534551 00000002 0000005e 00000004
00534551 00000000
00534551 00000000
```
- Second `\x00SEQ` (`offset 36`): `count = 2`, `attr_id = 0x0000005E`, `value = 0x00000004`.

---

## 3. Virtual Strip Visibility ON Payload (`0xC4BD3600 : 0x006F`, 116 bytes)

29 big-endian `uint32` words marking track `(pt_node=0x11223344, hid=0x043A, gen=1)` visible on virtual strip `(local_proc_id=0x0AA4, local_proc_gen=4)` owned by `our_node=0x55667788`:
```text
w[0..2]:   11223344 0000043a 00000001   (target track handle)
w[3..7]:   55667788 00000001 00000000 00000000 00000003
w[8..14]:  00000000 00000000 55667788 00000001 00000000 00000000 00000001
w[15..18]: 0000000b 00000001 00000aa4 00000004   (attr=0x0B, val=1, proc_id, proc_gen)
w[19..28]: 10 × 00000000
```
To release visibility cleanly on disconnect, set `w[16] = 00000000`.

---

## 4. `RemoteGetSurfaceInfo` Callback Reply Payload (`0x967A2F2C : 0x0012`, 56 bytes)

```text
00000000 00000000 00000000 00000000 00000000
00534551 00000000
00534551 00000000
00534551 00000000
00534551 00000000
00000000
```

---

## 5. `0x002F` Transport Lamp ON Record (92 bytes)

`handle_id = 571 (0x023B)`, `val = 1 (ON)`, UTF-16LE UUID `AB821A4A-EDFB-4402-B87E-4D7E0F4B9561`:
```text
00534551   "\x00SEQ" marker
00000054   block size = 84 (big-endian uint32)
0200       tag = 2 (little-endian uint16)
0100       val = 1 / True (little-endian uint16)
3b020000   owner = 571 (little-endian uint32)
24000000   nchars = 36 (little-endian uint32)
<72 bytes> UTF-16LE encoded UUID string
```

---

## 6. 1-Slot `EUBM` UDP Datagram (57 bytes)

`bucket = 1`, `node_id = 0x11223344`, `first_slot = 2`, `last_slot = 2`, `seq = 10`, `frame = 1`, mono main reading = `-30.0 dBFS`, `updated = 1`:
```text
Header (24B, <4sBBHIHHII):
  4555424d 01 01 0000 44332211 0200 0200 0a000000 01000000

Slot 2 (32B, 8 × float32 LE = -30.0, -30.0, -30.0, 0.0, 0.0, 0.0, 0.0, 0.0):
  0000f0c1 0000f0c1 0000f0c1 00000000 00000000 00000000 00000000 00000000

Updated Flag (1B):
  01
```
