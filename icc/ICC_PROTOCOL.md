# PS5 Belize ICC Protocol — Reverse Engineering Findings

## Hardware Topology

- **Belize southbridge**: CXD90061GG with Cortex-M0+ microcontroller
- **PCI location**: Bridge 00:01.1 (AMD 0x13DF), secondary bus 0x40
- **Device**: Bus 0x40, vendor 0x104D (Sony), device 0x9107
- **ECAM base**: 0xF0000000; bus 0x40 maps to ECAM PA 0xF4000000

### PCI BARs (stable across boots)

| BAR | Physical Address | Size | Function |
|-----|-----------------|------|----------|
| BAR0 (fn5) | 0x8500C000 | 16KB | Register map |
| BAR2 (fn5) | 0x85200000 | 2MB | MMIO / ICC doorbell |
| BAR4 (fn5) | 0x85400000 | 8KB+ | SPM (Scratchpad Memory) — mailbox buffer |

## ICC Doorbell Discovery

**The key breakthrough**: the ICC doorbell register is at **BAR2 + 0x108004**.

Found by disassembling the kernel ICC send function at ktext+0xA006C0:
```
mov edx, [rel ktext+0x71F6F60]   ; global_offset = 0x108000
mov rax, [r15+0x18]               ; BAR2 device struct
add edx, 4                        ; doorbell = global_offset + 4
add rdx, [rax+0x10]               ; rdx = BAR2_VA + 0x108004
mov dword [rdx], 0x1              ; RING DOORBELL (write 1 = send)
```

### Doorbell Register Map

| Register | Address | Function |
|----------|---------|----------|
| global_offset | ktext+0x71F6F60 | Stores 0x108000 |
| Doorbell (send) | BAR2+0x108004 | Write 0x1 to trigger ICC send |
| Reply notification | BAR2+0x108014 | Non-zero when reply ready |
| Status clear | BAR2+0x108024 | Write to clear status |
| Doorbell (ACK) | BAR2+0x108004 | Write 0x2 to ACK reply |

## ICC Message Format (32 bytes)

```
Offset  Size  Field       Description
0x00    1     magic       Always 0x42
0x01    1     major       Command group (0x01-0x15)
0x02    2     minor       Command number (u16 LE)
0x04    2     unk         Always 0x0003
0x06    2     cookie      Sequence number (u16 LE, auto-incremented)
0x08    2     length      Message length (always 0x0020 = 32)
0x0A    2     checksum    Byte sum of ALL bytes except 0x0A-0x0B
0x0C    20    payload     Command-specific data
```

### Checksum Algorithm (from kernel ktext+0xA007C6)

The checksum is the **byte sum of the ENTIRE message excluding the checksum field**:
```
checksum = sum(bytes[0..9]) + sum(bytes[12..31])
```

**Critical**: The checksum includes payload bytes. Computing it over only the header (bytes 0-9) causes error 0x09 on any message with non-zero payload.

### Reply Format

Replies use the same 32-byte format with:
- minor has bit 14 set: `reply_minor = 0x4000 | original_minor`
- cookie matches the request cookie
- payload contains response data or error code

## ICC Send Protocol (kernel ktext+0xA006C0)

```
1. Acquire mutex at device+0x1070
2. Set magic=0x42 at msg[0]
3. Set unk=0x0003 at msg[4-5]
4. Auto-assign cookie from global counter at ktext+0x24196A0
5. Ensure length >= 0x20 (32 bytes minimum)
6. Compute checksum over ALL bytes except bytes 10-11
7. Clear BUF_EMPTY=0 at SPM+0x7F4         (claim buffer)
8. Copy 32 bytes to SPM+0x000 in chunks    (with flow ctrl poll at SPM+0x3600)
9. Set BUF_FULL=1 at SPM+0x7F0            (message ready)
10. Write 0x1 to doorbell BAR2+0x108004    (THE TRIGGER)
```

## ICC Reply Protocol (kernel ktext+0xA018A8)

```
1. Poll BAR2+0x108014 for non-zero OR check SPM+0x800 cookie match
2. Copy 32-byte reply from SPM+0x800
3. Clear REPLY_BUF_FULL=0 at SPM+0xFF0
4. Set REPLY_BUF_EMPTY=1 at SPM+0xFF4
5. Write 0x2 to doorbell BAR2+0x108004     (ACK reply)
```

## SPM Memory Layout (single channel)

| Offset | Function |
|--------|----------|
| +0x000 | Command buffer (32 bytes, host->device) |
| +0x7F0 | BUF_FULL flag (1=message waiting) |
| +0x7F4 | BUF_EMPTY flag (1=buffer free) |
| +0x800 | Reply buffer (32 bytes, device->host) |
| +0xFF0 | REPLY_BUF_FULL flag |
| +0xFF4 | REPLY_BUF_EMPTY flag |
| +0x1000 | All zeros (no second channel) |
| +0x2000 | All 0xFF (unmapped) |
| +0x3600 | Flow control area (last sent/reply, counters) |

## ICC Command Map

### Working Commands (no auth required)

| Major | Minor | Response | Function |
|-------|-------|----------|----------|
| 0x01 | 0x0001 | `00000101` | Device info |
| 0x02 | 0x0001 | `02000000...4956C2AB 03001018` | System/HW info |
| 0x02 | 0x0005 | `02300000 01010103 00000105` | HW config |
| 0x02 | 0x0006 | `00010000 000A0000 00020000 1D3C0000 00200000` | Register data |
| 0x02 | 0x0007 | `07E00000 C0020303 1C1FE98F 120000E5 10010000` | Calibration |
| 0x02 | 0x0009 | `00000000 00002000` | Config |
| 0x02 | 0x000D | `00FF0000` | Unknown |
| 0x03 | 0x0001 | `00000304` | FW version 3.04 |
| 0x04 | 0x000D | all zeros | Thermal status |
| 0x07 | 0x0001 | `00000000` (all zeros) | Unknown (succeeds) |
| 0x08 | 0x0001 | `00000000` (all zeros) | Unknown (succeeds) |
| 0x0A | 0x0001 | `00670000` | Heartbeat |
| 0x0B | 0x0001 | varies per boot | Counter/uptime |
| 0x0B | 0x0005 | `00000000 02006000 00006100` | Config |

### Auth-Required Commands (error 0x04 — access denied)

| Major | Function | Notes |
|-------|----------|-------|
| 0x06 | Unknown sensitive | All minors return 0x04 |
| 0x0C | Storage/peripheral | All minors return 0x04 |
| 0x0D | NVS/SFlash | All minors return 0x04 |
| 0x0E | Power/EAP | All minors return 0x04 |
| 0x0F | Unknown sensitive | All minors return 0x04 |

**Workaround**: Read NVS via `/dev/iccnvs*` kernel device nodes which handle auth internally.

### Dangerous Commands (DO NOT SEND)

| Major | Minor | Effect |
|-------|-------|--------|
| 0x09 | 0x0001 | **CRASHES PS5** (UART command) |
| 0x04 | >= 0x0006 | **CRASHES PS5** |

### Error Codes

| Code | Format | Meaning |
|------|--------|---------|
| 0x00000000 | — | Success |
| 0x0000MM01 | Major-prefixed | Unsupported minor for valid major MM |
| 0x0000MM02 | Major-prefixed | Unsupported/disabled major MM |
| 0x00000004 | No prefix | **Access denied / authentication required** |
| 0x00000009 | No prefix | Checksum validation failure |

**Error 0x04 analysis**: ALL majors 0x06, 0x0C-0x0F return 0x04 regardless of
minor number or payload content. This is NOT a payload format error — it means
the sender has not performed the ICC authentication handshake. The kernel
authenticates during boot; direct SPM writes bypass this.

Evidence:
- 0x07/minor=0x0005 → 0x0701 (known major, bad minor — different error class)
- 0x08/minor=0x0005 → 0x0801 (same pattern)
- 0x0D/any minor/any payload → always 0x0004 (access denied)

## NVS Access via Kernel Device Nodes

**Bypass for error 0x04**: Read NVS through `/dev/iccnvs*` device nodes.
The kernel ICC driver handles authentication internally. Use `open()/read()`.

### Available NVS Partitions

| Device | Size | Contents |
|--------|------|----------|
| /dev/iccnvs0 | — | ENOENT |
| /dev/iccnvs1 | 512B | System config (HW revision, FW info) |
| /dev/iccnvs2 | 512B | Console identity (serial, model, MACs) |
| /dev/iccnvs3 | — | ENOENT |
| /dev/iccnvs4 | 64B | DDD state flags |
| /dev/iccnvs5 | — | ENOENT |
| /dev/iccnvs6 | 512B | NVS partition table + config blob |

### NVS6 Partition Table

Header magic: `74 72 74 77 68 48` ("trtwhH")
11 entries × 8 bytes: `index(u16LE) offset(u16LE) size(u16LE) flags(u16LE)`

| Index | Flash Offset | Size |
|-------|-------------|------|
| 0 | 0x0000 | 0x0148 (328B) |
| 1 | 0x0148 | 0x0148 (328B) |
| 2 | 0x0290 | 0x05D8 (1496B) |
| 3-10 | +0x0800 each | 0x0800 (2048B) each |

Total NVS flash: ~18.5KB

### NVS2 Identity Layout

| Offset | Content |
|--------|---------|
| 0x00 | 16-byte unique token (hex string) |
| 0x10 | Serial number suffix (17 chars) |
| 0x30 | Model string (CFI-NNNN SKU) |
| 0x50 | Manufacturing code (13 chars) |
| 0x60 | 16B unknown (crypto/calibration?) |
| 0x70 | Counters (boot count, hours, etc.) |
| 0x1C0 | 3× MAC addresses (Sony OUI 70:66:2A) |
| 0x1E0 | Package reference (PKG-NNNN) |
| 0x1F0 | 6 feature flag bytes |

## BAR2 to M0+ APB Mapping

BAR2+0x180000 maps to M0+ peripheral address 0x40005000:
- BAR2+0x180800 = M0+ 0x40005800 (PERIPH_ENABLE) — writable from x86
- BAR2+0x18052C = M0+ 0x4000552C (MBOX_RX_DATA) — NOT writable from x86

## ICC Authentication Mechanism (M0+ Firmware)

Error 0x04 (access denied) for sensitive ICC majors (0x06, 0x0C-0x0F) originates
from the **Belize M0+ firmware**, NOT the kernel. The kernel ICC driver passes all
commands identically — no auth tokens, no filtering, no handshake.

### Auth Flag Location

| Property | Value |
|----------|-------|
| SRAM byte | `0x200000F7` |
| Bit | 0 (LSB) |
| Bit-band alias | `0x22001EE0` |
| Accessed via | `LDR R0, [R5, #0x20]` where R5=`0x22001EC0` |
| When set (1) | Access DENIED — error 0x04 returned |
| When clear (0) | Access GRANTED — command proceeds |

### Auth Check Points (6+ locations)

Each check loads the flag, compares to 0, returns error 0x04 if non-zero:

| Address | State | Code Pattern |
|---------|-------|-------------|
| 0x0484 | 0x1C | `LDR R0,[R5,#0x20]; CMP R0,#0; BEQ pass; MOVS R0,#4; BL send_error` |
| 0x04BC | 0x26 | Same pattern |
| 0x0554 | 0x31 | Same pattern |
| 0x061A | — | Same pattern |
| 0x069A | — | Same pattern (loads to R1) |
| 0x226A | — | Same pattern |

### Auth Flag Lifecycle

**Setting (→ 1, denying access):** No M0+ instruction sets this flag. Exhaustive
search confirms no literal pool entry targets `0x22001EE0` or `0x200000F7`, no
STRB/STRH covers the byte, and the only STR to `[R5,#0x20]` are in the SysTick
handler where R5=`0x22007E80` (a different SRAM address: `0x200003F5`).
**Conclusion: PSP initializes the auth flag externally during secure boot.**

**Clearing (→ 0, granting access):** State 0x11 handler at `0x03F0`:
```
03F0: LDR R0, [R4, #0x0]        ; read word at 0x200000F4
03F2: LDR R2, [PC, ...] ; mask  ; R2 = 0xEE37FFFF
03F4: ANDS R0, R2                ; bit 24 (auth flag) CLEARED by mask
03F6: STR R0, [R4, #0x0]        ; write back — auth flag now 0
```

### Kernel ICC Driver — No Auth

- Driver attach (`ktext+0xA00FC0`): No auth handshake
- ICC send (`ktext+0xA006C0`): No auth tokens added
- ALL ICC sends funnel through one ioctl dispatcher at `ktext+0xA02EA0`
- Only 3 callers of ICC send exist — `/dev/iccnvs` is NOT one (uses non-ICC path)

### PSP as Auth Gatekeeper

The M0+ calls a **PSP function** via `BLX R1` where R1 = `[0x4004]` (PSP-loaded
function pointer table beyond firmware at 0x3788). The PSP determines command routing:

```
State 0x02 → BLX [0x4004] (PSP decides next state)
  → State 0x15 → BLX [0x4004] → checks flags[3:0]:
    → 0x01 or 0x04: → State 0x11 (CLEARS auth) → State 0x1C (passes)
    → Other value:  → State 0x11 SKIPPED → State 0x1C (error 0x04)
```

For restricted majors (0x0C-0x0F), PSP sets flags that bypass state 0x11.

### Exclusive ICC Send (/exclicc endpoint) — WORKING

Patches 4 kernel ICC functions to RET (0xC3), sends command via SPM, restores kernel.
Full protocol:
1. Patch: ktext+0xA006C0, +0xA01630, +0x9FF580, +0x9FFDC0 → 0xC3
2. Set reply flags: REPLY_BUF_FULL=0, REPLY_BUF_EMPTY=1
3. Set request flags: BUF_FULL=0, BUF_EMPTY=1
4. Clear BUF_EMPTY to 0
5. Write 32-byte message to SPM+0x000
6. Set BUF_FULL to 1 (WORD write)
7. Ring doorbell: write 1 (DWORD) to BAR2+0x108004
8. Poll REPLY_BUF_FULL (SPM+0xFF0) for reply
9. Read 32-byte reply from SPM+0x800
10. Restore all 4 kernel functions

**Results**: Major 0x07 replies in 5ms with our cookie. Majors 0x06, 0x0C return error 0x04
(auth denied). Majors 0x0D-0x0F timeout (no reply). Auth flag is firmware-enforced.

**Key discoveries**: DMAP must use g_dmap (not g_mbox.dmap which requires /mbox init).
Doorbell global at kernel data VA TEXT_BASE+0xA00930+0x067F6630 stores offset 0x108000.

### Minor Scan Results (via /iccscan, all minors 0x0000-0x003F)

| Major | Result | Notes |
|-------|--------|-------|
| 0x06  | ALL err=0x04 | Auth denied on every minor |
| 0x0C  | ALL err=0x04 | Auth denied on every minor |
| 0x0D  | ALL TIMEOUT  | M0+ consumes but never replies — unimplemented |
| 0x0E  | ALL err=0x04 | Auth denied on every minor |
| 0x0F  | ALL err=0x04 | Auth denied on every minor |

**Conclusion**: Auth check is at the MAJOR level, before minor dispatch.
No minor number bypasses the auth flag. The M0+ firmware applies the auth
check uniformly across all minors for restricted majors.

**Doorbell ACK protocol**: After reading a reply, write 0x2 (DWORD) to
BAR2+0x108004 to acknowledge. Without ACK, M0+ won't process the next request.

### Auth Bypass Strategies

1. ~~**PCI BAR SRAM write**~~ — BAR0 registers are read-only from PCI
2. ~~**Minor-level bypass**~~ — Auth is per-major, no minor escapes it
3. **Firmware patch** — change BEQ→B at 0x0488 (`0xD00B` → `0xE00B`)
4. **PSP function table hijack** — replace pointer at `0x4004` to force state 0x11

## Safety Rules

- **5ms minimum** between MMIO reads
- **32 reads max** per HTTP request
- **DO NOT** read from PCI bus 0x20 CCP/PSP MMIO (PAs 0xE0400000-0xE0700000)
- **DO NOT** rapidly read BAR2+0x18080C through +0x180818
- **DO NOT** probe SMN 0x03B10500-0x03B10580
- **DO NOT** send ICC major=0x09 (UART) or major=0x04 minor>=0x0006
- **DO NOT** deploy sflash ELF after hvpatch (crashes PS5)
- All MMIO access via DMAP: `kread(dmap + PA)` / `kwrite(dmap + PA)`
- DMAP changes each reboot — always read current value first
