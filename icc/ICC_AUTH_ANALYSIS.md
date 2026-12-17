# ICC Authentication Architecture — M0+ Firmware Analysis

## Key Conclusion: PSP Controls All Authentication

The M0+ is currently in a degraded state (only major 0x01 responds). Reboot needed to continue.

## KEY FINDINGS

### 1. Kernel ICC Send Has NO Hidden Auth
Full disassembly of kernel ICC send at ktext+0xA006C0 (350+ bytes) confirmed:
- Validates length ≤ 0x7F0, major ≤ 0x15
- Jump table dispatch by major code
- Builds message: magic=0x42, protocol=0x03, cookie from global counter
- Two code paths: memory-mapped (MMIO) and port I/O (`in`/`out`)
- Writes msg to SPM, sets REQ_BUF_FULL=1, rings doorbell
- **NO authentication step, NO crypto, NO special registers written**
- The auth flag must be set/cleared by PSP, not by any kernel ICC command
- This confirms: on exploited PS5, PSP intentionally does NOT clear the auth flag

### 2. BAR0 Peripheral Registers ARE WRITABLE from PCI
**This is the most important new finding.** We confirmed:
- BAR0+0x094 (initially 0x0522): Write-to-clear register. Writing ANY value zeros the bits. M0+ restores the value on its own cycle.
- BAR0+0x918 (initially 0x00030000): Writable, stays at written value. Zeroing this register permanently changes M0+ state.
- BAR0+0x93C (0x5F000000): Read-only from PCI
- BAR0+0x950 (0x00000013): Not tested for write (M0+ state register)
- **Writing to 0x094 and 0x918 disrupted M0+ command processing** — only major 0x01 (simple ping) still works, all other commands timeout

### 3. Bridge Base Address Is Decorative
Changing BAR2+0x100004 from 0x40000000 to 0x40005000 showed identical register values. The bridge always maps the same fixed register set regardless of configured base address.

### 4. BAR0 Register Map (Complete)
Two independent register groups, each with 2 mirrored sets:

**Group 1 (config, offset +0x000 and +0x400):**
| Offset | Value | Writable | Notes |
|--------|-------|----------|-------|
| +0x004 | 0x08 | ? | |
| +0x008 | 0xFF | ? | |
| +0x00C | 0xFF | ? | |
| +0x010 | 0x01 | ? | |
| +0x014 | 0xF0 | ? | |
| +0x018 | 0x1C | ? | |
| +0x030 | 0x03 | ? | |
| +0x034 | 0xE9 | ? | |
| +0x038-05C | 0xFF each | ? | GPIO/pin config? |
| +0x060 | 0x40 | ? | |
| +0x068 | 0xFF | ? | |
| +0x06C | 0x08 | ? | |
| +0x070-07C | 0x3101F107 | ? | PLL/clock config? |
| +0x080 | 0x50000043 | ? | Control register? |
| +0x084 | 0xF0088100 | ? | |
| +0x094 | 0x0522 | YES (W1C) | Status/interrupt, self-restoring |
| +0x0A4 | 0x10 | ? | |
| +0x0A8 | 0x07 | ? | |
| +0x0C4 | 0x30 | ? | |

**Group 2 (status, offset +0x800/+0x900, mirrored at +0x80 within each):**
| Offset | Value | Writable |
|--------|-------|----------|
| +0x818/898/918/998 | 0x00030000 | YES (stays zeroed) |
| +0x83C/8BC/93C/9BC | 0x5F000000 | NO |
| +0x850/8D0/950/9D0 | 0x00000013 | Untested |

### 5. M0+ Firmware Peripheral References
From literal pool extraction, the M0+ uses:
- 0x40001000, 0x40002000, 0x40003000: Unknown peripherals
- 0x40004000: Unknown
- 0x40005000-0x40005800: SPM and related
- 0x40008000, 0x40010000: Unknown peripherals
None of these are accessible through the bridge (always shows the same fixed register set).

### 6. DEAD ENDS Added
- Bridge base change: decorative only, doesn't expose new registers
- DMA via bridge: no DMA controller found in accessible registers
- Kernel auth handshake: doesn't exist — PSP handles auth independently


## UPDATE: Session 2 Findings (after reboot)

### 7. Doorbell ACK Protocol — CRITICAL DISCOVERY
The M0+ requires a **doorbell ACK** (write 0x2 to BAR2+0x108004) after reading a reply, BEFORE it will accept new non-ping commands. When we patch the kernel ISR to RET, we must ACK manually. Without ACK, only major 0x01 (simple ping) responds — all other commands timeout. **This was the root cause of the "degraded M0+ state" observed previously — it wasn't degraded, just waiting for ACK.**

### 8. /authtest Standalone Endpoint
Created a function that patches kernel once, runs multiple register write + auth tests in one session, then restores kernel. Avoids race conditions from consecutive /exclicc calls. Uses ICC_SEND_GET_ERR macro.

### 9. Exhaustive BAR0 Register Scan — NO AUTH BYPASS
Scanned ALL BAR0 writable registers (Group 1: 0x000-0x0C4, Group 2: 0x800-0x9D0) with zero writes. Every single register write returned auth=0x04 (denied). **BAR0 register manipulation is a confirmed dead end for auth bypass.**

### 10. ICC Large Message Length Triggers Auth
Tested sending messages with length > 0x20 (normal 32 bytes) up to 0x7F0 (max 2032 bytes):
- len=0x20: command processes normally
- len>0x20: **immediately returns err=0x04 (auth denied)**
The M0+ has TWO auth checks: per-command (major/minor gating) AND per-length (rejects large messages). Both gated by same SRAM 0x200000F7 flag.

### 11. ICC 0x0A/0x0007 — Indexed Read Command
This is an **indexed sensor/config read**:
- p0=0x00: returns 64 bytes of sensor data (temp/voltage?)
- p0=0x01: returns DIFFERENT 64 bytes
- p0=0x02, 0x03: also valid indices
- p0=0x04-0x10: err=0x02 (invalid index)
- p0=0x11: valid
- p0≥0x12: err=0x02
Data changes between calls (live sensor readings). The WRITE counterpart is likely 0x0A/0x0006 (auth-gated).

### 12. ICC 0x0A/0x000F — 1726-byte Data Dump
Returns a massive 1726-byte response. Repeating pattern of "00 04 67". Likely a full NVS or sensor config table dump. The write counterpart is 0x0A/0x000E (auth-gated).

### 13. ICC Minor Scan Results (No-Auth Commands)
| Major | Successful Minors | Err=0x01 Minors | Notes |
|-------|------------------|-----------------|-------|
| 0x07 | 0x0001, 0x0002 | 0x0003-0x000F | 0x0000=err0x02 |
| 0x08 | 0x0000, 0x0001 | 0x0002-0x0010 | Thermal |
| 0x0B | 0x0000-0x0005 | 0x0006-0x000A | |
| 0x10 | 0x0000-0x0005 | 0x0006-0x000A | |

### 14. Payload Fuzzing — All Dead Ends
Tested structured payloads on 0x02/0x0004, 0x02/0x000E, 0x02/0x0014, 0x07/0x0003, 0x0B/0x0006:
- Single byte (0x00-0xFF): always err=0x01
- Multi-byte length+data patterns: always err=0x01
- Address patterns ([addr_lo, addr_hi, value]): always err=0x01
Without knowing the firmware's exact expected format, blind fuzzing cannot find the right payload.

### 15. SAFETY: Bridge Read at 0x85300000 Returned All 0xFF
After ICC overflow testing, the PCI-to-AHB bridge config register at BAR2+0x100000 returned all 0xFF (should be 0xF570C001). This indicates the bridge was in a bad state. Subsequent MMIO read crashed the PS5. **Multiple dead sflash processes may have caused resource exhaustion or PCIe link instability.**

### DEAD ENDS (CUMULATIVE: 30+)
All 25 from before, plus:
26. BAR0 Group 1 register zero-write scan — no auth bypass
27. BAR0 Group 2 register zero-write scan — no auth bypass
28. ICC large message overflow — length>0x20 triggers auth check
29. ICC payload fuzzing on err=0x01 commands — format unknown
30. Bridge peripheral space read (0x85300000+) — returns 0xFF, then crashes

---

## UPDATE: Session 3 — Full M0+ Firmware Reverse Engineering from PUP

### 16. M0+ Firmware Extracted from Decrypted PUP
Extracted 14KB M0+ boot firmware from `~/Pictures/PS5UPDATE1.PUP.dec`:
- PUP path: Entry 10 → SLB2 "C0050002" → inner SLB2 "C0050100"
- Absolute PUP offset: 0xC5BBEC, size: 14336 bytes
- Saved to: `/home/sam/ps5-psp-research/sflash/belize_m0p_fw.bin`
- Vector table: SP=0x20000800, Reset=0x319, NMI=0x319, HardFault=0x31B
- **Reset handler is dead loop (B 0x0318)** — this is a BOOT LOADER, not main firmware
- PSP loads main firmware separately (113K/121K signed blobs C0040001/C0040002, encrypted)

### 17. Complete Auth Check Flow (from firmware RE)
```
ICC dispatch (0x033C):
  R4=0x200000F4 (state struct), R5=0x22001EC0 (bit-band base)
  → command loaded from [0x200000F8]
  → auth-gated commands reach 0x046E
  → 0x046E: check bit-band 0x22007E80+0x38 (SRAM 0x200003F5 bit 6) — if set, error 1
  → 0x047C: call 0x24B6 — checks SRAM 0x200003F4/F5 bits for command recognition
  → 0x0484: LDR R0, [R5, #0x20] = read 0x22001EE0 = AUTH FLAG
  → 0x0488: BEQ 0x04A0 → if flag=0, process command (auth GRANTED)
  → if flag≠0: MOV R0, #0x04 → BL 0x36B6 (return error 4, auth DENIED)
```

### 18. Auth Flag Write Locations — ONLY TWO in Firmware
Both in function 0x3530, which uses internal switch table (BL 0x3766):
- **0x3564: STR R5, [R7, #0x20]** — Case 0 (R0=0 from caller). R5=0 → **CLEARS auth flag**
- **0x3586: STR R5, [R7, #0x20]** — Case 11 (R0=11 from caller). R5 value from memory

**Case 0 path (0x354E):**
```
Writes 1 to 0x40005504, 0x40005508, 0x40005534 (peripheral W1C)
Writes 0x2207 to 0x40005100 (TCPWM counter config)
Writes 0 to 0x420AA000 (peripheral 0x40005500 bit 0)
Writes 0 to 0x22001EE0 (AUTH FLAG = CLEAR!)
Writes 0 to 0x22001EDC
Branches to 0x363E
```

### 19. M0+ Main Loop Structure
```
0x09C4: BL 0x26AC     ; handler A
0x09C8: BL 0x195A     ; handler B
0x09CC: BL 0x06C2     ; PSP command dispatch
0x09D0: BL 0x033C     ; ICC command dispatch (from HOST!)
0x09D4: BL 0x1E9E     ; State machine (auth flag management)
0x09D8: LDR R0, [R4, #0x60]
0x09DA: BLX R0        ; Function pointer call
0x09DC: B 0x09C4      ; INFINITE LOOP
```

### 20. Auth State Machine (0x1E9E) — 51 States
Dispatches on state byte at SRAM 0x200003FC. Key states:
- **States 0, 8-15, 24-31**: All go to 0x1F00 → call BL 0x3530 with R0=0 → **AUTH FLAG CLEAR**
- After clearing: state transitions to 1 (STRB R7=1 at 0x1F0E)
- States 16-23, 32-50: Loop backwards (re-execute prologue, re-dispatch = wait states)
- States 1, 2, 3, 4, 5, 6, 7: Different hardware configuration paths

Callers of BL 0x3530 and their case mapping:
| Call site | R0 | Inner case | Auth write? |
|-----------|----|-----------:|-------------|
| 0x1F06 | 0 | case 0 | **YES — CLEAR** |
| 0x221C | 11 | case 11 | **YES** |
| 0x2486 | 11 | case 11 | **YES** |
| 0x215A | 2 | case 2 | No |
| 0x228E | 2 | case 2 | No |
| 0x22EA | 2 | case 2 | No |
| 0x231A | 3 | case 3 | No |
| 0x235C | 4 | case 4 | No |
| 0x2380 | 5 | case 5 | No |
| 0x23AA | 6 | case 6 | No |
| 0x2410 | 7 | case 7 | No |
| 0x2436 | 8 | case 8 | No |
| 0x245E | 9 | case 9 | No |

### 21. Function 0x1E00 — State Reset to 0 (PSP-only)
```
0x1E00: PUSH {R4, LR}
0x1E02: LDR R0, =0x200003F4
0x1E04: MOV R4, #0x00
0x1E06: STRB R4, [R0, #0x8]      ; STATE BYTE = 0 !
0x1E08-...: Calls 0x1CA0(0x0A, 0x03) and 0x24CA(0x0A)
```
**No BL callers anywhere in firmware. Called via SRAM function pointer table (0x4000+), populated by PSP main firmware at boot.** This confirms the PSP is the SOLE controller of auth state reset.

### 22. M0+ Peripheral Register Map
Auth-related peripherals used in firmware:
| Address | Purpose | Notes |
|---------|---------|-------|
| 0x40005000 | TCPWM base | Timer/Counter/PWM block |
| 0x40005100 | TCPWM counter 0 | Auth clear writes 0x2207 here |
| 0x40005500 | TCPWM counter 4 | Auth clear clears bit 0 |
| 0x40005504/508/534 | Counter status | Auth clear W1C these |
| 0x40005600 | TCPWM counter 5 | Used in state 2 |
| 0xE000E180 | NVIC ICER | Interrupt disable |
| 0xE000E280 | NVIC ICPR | Interrupt clear pending |

**None of these M0+ peripherals are accessible from the host** — BAR0 maps to a fixed PCI bridge register set, not to the M0+ AHB peripheral bus.

### 23. CONCLUSIONS FROM FIRMWARE RE

**The auth flag bypass is architecturally impossible from the host alone.**

The auth mechanism is a closed loop:
1. PSP initializes M0+ SRAM function pointer table at boot
2. M0+ state machine starts at state 0 → clears auth flag → transitions to state 1
3. PSP sends command through function pointer table → state machine advances → auth flag eventually SET
4. Only the PSP can reset state to 0 (via function 0x1E00, called through SRAM function pointers)
5. Host ICC commands go through the same dispatch as PSP commands but are auth-gated
6. No host-accessible register maps to M0+ SRAM or peripheral space

**The auth mechanism is a closed system**: the PSP is the only entity that can initiate or reset the authentication state. No host-accessible register or command provides direct control over the M0+ auth flag.

### 24. SysTick ISR Does NOT Touch Auth Flag (Verified)
Decoded the SysTick ISR at 0x1CDC (vector table offset 0x3C). Found `STR R0, [R5, #0x20]` at 0x1D86 and 0x1D92 — initially appeared to write to the auth flag bit-band. However, **SysTick uses different register bases**:
- SysTick: R4=0x200003F4, R5=**0x22007E80** (from literal pool at 0x20C4)
- Dispatch: R4=0x200000F4, R5=0x22001EC0

So `[R5+0x20]` in SysTick = 0x22007EA0 = **SRAM 0x200003F5 bit 0** (a different flag), NOT auth flag 0x200000F7.

Exhaustive byte-pattern search confirmed: NO instruction in the entire 14KB firmware writes to bit-band 0x22001EE0 (the auth flag) except through function 0x3530 (finding 18). The auth flag is PSP-initialized and only modified through the state machine (finding 20).

