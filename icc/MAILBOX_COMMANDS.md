# Belize Southbridge Mailbox Command Protocol

Reverse-engineered from PS5 sflash dump, Cortex-M0+ firmware at offset 0x100200.

## Architecture Overview

The Belize southbridge contains a **Cortex-M0+** microcontroller with:
- **2KB SRAM** (0x20000000 - 0x200007FF)
- **Flash** mapped at 0x00000000 (vector table + code, ~14KB)
- **Mailbox controller** at MMIO 0x40005000
- **Secondary peripheral** at MMIO 0x40003000
- **GPIO/status** at MMIO 0x40010004

Communication with the PSP uses a **mailbox interrupt-driven protocol** through the controller at 0x40005000.

## Mailbox Controller Register Map (0x40005000)

| Offset | Name | Description |
|--------|------|-------------|
| +0x000 | CTRL_STATUS | Base control register (SysTick reads) |
| +0x008 | ADC_BASE | ADC/sensor sample base (12 channels, 32-bit each) |
| +0x00C | FIFO_LEVEL | FIFO fill level (watchdog threshold: 0xF4=244) |
| +0x010 | SECONDARY_STATUS | Secondary status/counter |
| +0x03C | IRQ_CLEAR | Write to clear mailbox IRQ |
| +0x100 | SUB1_CTRL | Sub-controller 1 (bit-band accessed) |
| +0x300 | SUB3_CTRL | Sub-controller 3 (GPIO/flag control) |
| +0x308 | SUB3_DATA | Sub-controller 3 data |
| +0x310 | SUB3_AUX | Sub-controller 3 auxiliary |
| +0x400 | SUB4_CTRL | Sub-controller 4 (atomic bit set/clear via bit-band) |
| +0x404 | SUB4_STATUS | Sub-controller 4 status |
| +0x500 | MBOX_CMD | Mailbox command register |
| +0x508 | MBOX_DATA_LO | Mailbox data low word |
| +0x52C | MBOX_RX_DATA | Mailbox receive data (IRQ10 reads this) |
| +0x534 | MBOX_TX_DATA | Mailbox transmit data |
| +0x600 | DMA_CTRL | DMA/data transfer control base |
| +0x604 | DMA_DATA | DMA data register (sub_0DDC reads) |
| +0x60C | DMA_STATUS | DMA status (read and ack'd per transfer) |
| +0x800 | PERIPH_ENABLE | Written with 0x09 during init (mailbox enable?) |

## Boot Sequence (sub_0980)

```
1. sub_0972:  Write config word to MMIO 0x40008000
2. FTBL+0x04: Configure with params (0x130, 0x124)
3. FTBL+0x10: Secondary peripheral init
4. sub_1942:  SRAM struct initialization
5. Write 0x09 to 0x40005800 (enable mailbox)
6. sub_1E00:  Extended peripheral setup
7. sub_0CF8:  Disable IRQ9 via NVIC (0xE000E180), clear IRQ, read 11 ADC calibration
              values from 0x18040, process gain/offset for 12+2 channels
8. FTBL+0x00: Primary init function
9. FTBL(2,0,2): Configure operating mode
```

## Main Loop

After boot, firmware enters an infinite loop calling these functions in order:

```
  sub_12A8  →  Peripheral status check
  sub_26AC  →  Main processing (largest function, ~1500 bytes)
  sub_195A  →  Buffer/FIFO management
  sub_06C2  →  Secondary state machine (high-level commands)
  sub_033C  →  Primary state machine (transport-level)
  sub_1E9E  →  Post-processing / housekeeping
```

## Interrupt Handlers

| IRQ | Vector Offset | Handler | Function |
|-----|---------------|---------|----------|
| IRQ1 | 0x0048 | sub_19A2 | Secondary peripheral (0x40003000) - reads status, acks, feeds bit into 0x40010004.0 |
| IRQ3 | 0x0050 | sub_0CF8 | ADC/sensor data processing - 12 channels from 0x40005008 |
| IRQ9 | 0x0058 | sub_36B6 | Reset handler - clears MMIO 0x40005500 regs, resets state flags |
| IRQ10 | 0x005C | sub_36F4 | **Mailbox RX** - reads 0x4000552C, ORs into RAM_03F8, sets "new data" flag |
| SysTick | 0x003C | sub_1CDC | Watchdog - monitors FIFO level, timeout counter. Soft reset at FIFO>244 for 3+ ticks, hard reset at counter>37 |

## Primary State Machine (sub_033C)

Dispatches on state byte at **SRAM 0x200000F8** (RAM_00F4+4).

This is the **transport layer** — handles framing, acknowledgement, and data transfer direction.

| State | Name | Description |
|-------|------|-------------|
| 0x00 | IDLE | No active transaction |
| 0x02 | INIT | Link establishment. Checks SBB flags, calls function pointer table, sets up comms via sub_0DDC |
| 0x11 | SEND_RESPONSE | Transmit response via sub_0DDC, transition to next state |
| 0x12 | PROCESS_CMD | Main command intake. Reads mailbox data, calls sub_0A24 (comms handler), sends response |
| 0x15 | READ_DATA | Read from mailbox. Checks data-ready flag, calls sub_0A24, returns data via sub_0DDC |
| 0x19 | WRITE_DATA | Write to mailbox. Calls sub_0A24, sends via sub_0DDC |
| 0x1A | STATUS_QUERY | Quick status check. Reads flags, formats response |
| 0x1C | CONFIG_READ | Read Belize configuration from SRAM structs |
| 0x1D | CONFIG_WRITE | Write configuration values with validation |
| 0x26 | EXTENDED_CMD | Bridge to secondary state machine (sub_06C2) |
| 0x27 | BULK_READ | Bulk data transfer (read direction, DMA-like) |
| 0x28 | BULK_WRITE | Bulk data transfer (write direction) |
| 0x29 | ACK_COMPLETE | Acknowledge / completion. Clears state or sets next |
| 0x2A | COMMS_SETUP | Extended: communication link setup |
| 0x2B | ERROR_IDLE | Error state — forced when comms flag=0 but state≠0 |
| 0x2C | COMMS_TEARDOWN | Extended: orderly link shutdown |
| 0x2D | COMMS_RESET | Extended: forced link reset |
| 0x2E-0x2F | WAIT_STATE | Idle wait states (shared handler at 0x04F5) |
| 0x30 | TRANSFER_SETUP | Multi-stage transfer: setup phase |
| 0x31 | TRANSFER_EXEC | Multi-stage transfer: execution phase |
| 0x32 | TRANSFER_COMPLETE | Multi-stage transfer: completion |
| 0x33 | TRANSFER_VERIFY | Multi-stage transfer: verification |
| 0x34 | TRANSFER_ACK | Multi-stage transfer: acknowledge |
| 0x35 | BULK_OPERATION | Extended bulk operation handler |
| 0x36 | WAIT_STATE_C | Wait state (shared handler) |

States ≥0x2A are dispatched via **sub_3766** computed branch table.

### sub_3766 Dispatch Mechanism

Uses an inline byte table following the BL instruction:
```
sub_3766:
  r4 = LR - 1          ; byte BEFORE return address = max index
  r5 = [r4]            ; max_index
  r4 = r4 + 1          ; points to index table start
  r5 = min(r3, r5)     ; clamp command index
  r3 = [r4 + r5]       ; read offset byte from table
  target = r4 + r3*2   ; compute target address
  BX r3                 ; jump to handler
```

## Secondary State Machine (sub_06C2)

Dispatches on command byte at **SRAM 0x20000088** (RAM_007C+0x0C).

This is the **application layer** — handles power management, authentication, protocol negotiation.

### Direct Command Handlers (< 0x50)

| Cmd | Name | Handler | Description |
|-----|------|---------|-------------|
| 0x04 | GPIO_CLEAR_A | 0x07BC | Clear GPIO flag: SBB(0x20000062)+0x28 = 0 |
| 0x05 | GPIO_CLEAR_B | 0x07BC | Same as 0x04 |
| 0x06 | GPIO_SET_NOTIFY | 0x085E | Call function table, set SBB(0x20000062)+0x18=1, return code 0x07 |
| 0x0A | WAKEUP_CHECK | 0x07DA | Check SBB(0x200000F6)+0x20; if clear, call func(5, data_byte) |
| 0x18 | TIMER_CHECK | 0x086E | Check SBB(0x200003F4)+0x38 (IRQ pending flag), return 0x4F if set |
| 0x1B | EXEC_VERIFY | 0x07C2 | Call function table+0x14, verify cmd unchanged, clear SBB flag |
| 0x3E | AUTH_CHECK | 0x0944 | Check SBB(0x20000040)+0x34; if set → return 0x3B |
| 0x4F | SUSPEND_NOTIFY | 0x0892 | Set RAM_0428+0x24=1, check SBB(0x20000468)+0x24, clear BB(0x42200080)+0x2C |
| 0x59 | RESUME_SEQUENCE | 0x08D6 | If SBB(0x2000008C) set: call FTBL[0x4104], clear flags, call func(5), return 0x5C |
| 0x5B | POWER_EVENT | 0x08FA | Set RAM_0428+0x20=1, check SBB, call FTBL+0x20 with arg 0x0E |
| 0x60 | WAKEUP_INIT | 0x091A | Check active flag, call sub_13EC + sub_36B6, return 0x61 |
| 0x61 | WAKEUP_WAIT | 0x093A | Wait for SBB(0x200003F4)+0x38 (new mailbox data) |
| 0xA1 | IDLE_RESET | 0x0878 | Check RAM_0028+0x2C; if 0, set cmd=1 (idle) |
| 0xAD | FLAG_SET | 0x0968 | Set SBB(0x20000062)+0x28 = 1 |
| 0xB0 | PROTOCOL_EXEC | 0x07F0 | Call function table+0x14, check if cmd transitions to 0xB3, set SBB flag |
| 0xB1 | PROTOCOL_COND | 0x0800 | Check RAM+0x2C, call function table, verify cmd==5, set SBB flag |
| 0xB2 | PROTOCOL_HANDLER_A | 0x081A | Call sub_1634 (protocol handler); on success return 5 |
| 0xB3 | PROTOCOL_HANDLER_B | 0x0828 | Call sub_1634; on success return 4 |
| 0xC9 | PROTOCOL_EXT | 0x0836 | Call sub_1634, check bit15 and bits[4:0]==5, set SBB flags, return 0x56 |
| 0xCA | VERSION_CHECK | 0x0884 | Call function table, read RAM_005C+0x1E, compare to 6, return 0x4F |
| 0xCB | POWER_STATUS | 0x08A2 | Read RAM_00CC+4, check bit15, call func(5, 0x2D), return 0x3E |
| 0xE2 | AUTH_VERIFY | 0x094C | Check SBB(0x20000040)+0x34, return 0x3B |

### Extended Command Handlers (≥ 0x50, via sub_3766)

| Cmd | Name | Target | Description |
|-----|------|--------|-------------|
| 0x50 | SUSPEND_BEGIN | 0x0893 | Suspend initiation (shared with 0x53, 0x54) |
| 0x51 | PASSTHROUGH_A | 0x07C1 | Generic passthrough (shared with 0x52, 0x55, 0x59) |
| 0x52 | PASSTHROUGH_B | 0x07C1 | Same handler as 0x51 |
| 0x53 | SUSPEND_PHASE2 | 0x0893 | Same handler as 0x50 |
| 0x54 | SUSPEND_PHASE3 | 0x0893 | Same handler as 0x50 |
| 0x55 | PASSTHROUGH_C | 0x07C1 | Same handler as 0x51 |
| 0x56 | POWER_MGMT_A | 0x08A5 | Power management (shared with 0x57, 0x58) |
| 0x57 | POWER_MGMT_B | 0x08A5 | Same handler as 0x56 |
| 0x58 | POWER_MGMT_C | 0x08A5 | Same handler as 0x56 |
| 0x59 | PASSTHROUGH_D | 0x07C1 | Same handler as 0x51 (also direct handler at 0x08D6) |

## Communications Handler (sub_0A24)

Also uses sub_3766 dispatch table. Handles the actual data framing for mailbox reads/writes.

Key operations:
- Writes to MMIO 0x40005300 (sub-controller 3) for data transfer control
- Reads channel status from BB(0x420A6000) and BB(0x420E0000) (bit-band GPIO)
- Maintains sequence counter at RAM_0428+0x10 (2-bit counter, clamped to 0-2)
- Tracks transfer state at RAM_00F4+6/+7

## Data Transfer (sub_0DDC)

Handles DMA-like transfers through 0x40005600:

```
1. Read DMA status from [0x40005600+0x0C], store to RAM_003C
2. If SBB(0x20000416)+0x24 set → set SBB(0x200003F4)+0x30 (transfer pending)
3. If SBB(0x2000003C)+0x18 set → call function table+0x34
4. Check SBB(0x2000002C)+0x04 (data available):
   a. If SBB(0x2000002C) set AND SBB(0x2000006C)+4 set:
      - Read command from RAM_0034+0x0C
      - If cmd == 0xC2: special handling
      - Otherwise: read byte from [0x40005604], store to buffer
      - Increment transfer counter at RAM_0414+0x12
      - After 4 bytes: apply mask from RAM buffer to destination
5. Loop until transfer complete or timeout
```

## Function Pointer Table (FTBL at 0x4000)

The firmware uses an indirect function table loaded from flash offset 0x4000. This table is populated by the PSP during Belize initialization and contains callbacks for:

| Offset | Typical Usage |
|--------|---------------|
| +0x00 | Primary init function |
| +0x04 | Configuration function (called with 0x130, 0x124) |
| +0x10 | Secondary init |
| +0x14 | Execute command (most frequently called) |
| +0x20 | Power event handler (called with arg 0x0E for power events) |
| +0x34 | DMA completion callback |

Since this table is at flash 0x4000 (which maps to sflash offset 0x104200, inside the encrypted SLB2 blob), the actual function addresses are not directly recoverable from the dump. They are likely populated at runtime by PSP boot code.

## Command Flow Sequences

### Normal Command Processing
```
PSP → Mailbox 0x4000552C (data) → IRQ10 fires
  IRQ10: OR data into RAM_03F8, set RAM_03F4+0x38=1
  Main loop: sub_033C sees state 0x12
    → sub_0A24 (comms handler) processes command
    → sub_0DDC transfers response via 0x40005600
    → State transitions to 0x11 (send response) or 0x29 (ack)
```

### Suspend/Resume Sequence
```
CMD 0x4F: SUSPEND_NOTIFY
  → Set RAM_0428+0x24=1
  → Clear BB(0x42200080)+0x2C
  → Enter suspend states 0x50-0x54

CMD 0x60: WAKEUP_INIT
  → Call sub_13EC (peripheral re-init)
  → Call sub_36B6 (clear mailbox state)
  → Transition to 0x61 (WAKEUP_WAIT)

CMD 0x61: WAKEUP_WAIT
  → Wait for new mailbox data (SBB flag)
  → Resume normal operation

CMD 0x59: RESUME_SEQUENCE
  → Call function table 0x4104
  → Return 0x5C
```

### Protocol Negotiation (0xB0-0xB3)
```
CMD 0xB0: PROTOCOL_EXEC
  → Call function table+0x14
  → If cmd transitions to 0xB3 → set flag, continue
  
CMD 0xB2: PROTOCOL_HANDLER_A
  → Call sub_1634 (protocol handler)
  → On success → return 5

CMD 0xB3: PROTOCOL_HANDLER_B  
  → Call sub_1634
  → On success → return 4

CMD 0xC9: PROTOCOL_EXT
  → Call sub_1634
  → Check bit 15 set AND bits[4:0]==5
  → Set SBB(0x20000150)+0x30 → return 0x56
```

### Authentication Check
```
CMD 0x3E: AUTH_CHECK
  → Read SBB(0x20000040)+0x34
  → If clear → NOP (pass through)
  → If set → return 0x3B (auth required)

CMD 0xE2: AUTH_VERIFY
  → Same check, always returns 0x3B
```

## Watchdog / Timeout (SysTick Handler)

```
Every SysTick:
  Read FIFO level from [0x40005000+0x0C]
  If level > 0xF4 (244):
    Increment overflow counter
    If counter >= 3:
      Soft reset: clear link state
  Increment global timeout counter
  If counter > 0x25 (37):
    Hard reset: clear all state, abort comms
    Call sub_36B6 (full mailbox reset)
```

## SRAM Memory Map

| Address | Size | Name | Purpose |
|---------|------|------|---------|
| 0x20000000 | 4 | RAM_0000 | General purpose / base pointer |
| 0x2000002C | 32 | RAM_002C | DMA transfer control struct |
| 0x20000040 | 16 | RAM_0040 | Auth state flags |
| 0x2000005C | 32 | RAM_005C | Protocol state / version info |
| 0x20000062 | 8 | RAM_0062 | GPIO/comm flags (heavily bit-band accessed) |
| 0x2000007C | 16 | RAM_007C | Secondary SM control (cmd byte at +0x0C) |
| 0x2000008C | 8 | RAM_008C | Resume control flags |
| 0x200000CC | 16 | RAM_00CC | Power status struct |
| 0x200000F4 | 12 | RAM_00F4 | Primary SM control (state byte at +0x04) |
| 0x200000FC | 32 | RAM_00FC | ADC processed values (12 channels × 16-bit) |
| 0x20000118 | 8 | RAM_0118 | Transfer count |
| 0x20000130 | 16 | RAM_0130 | Protocol config |
| 0x20000148 | 8 | RAM_0148 | Helper state |
| 0x200003DC | 32 | RAM_03DC | ADC raw/filtered values |
| 0x200003F4 | 16 | RAM_03F4 | IRQ pending flags (+4=pending, +0x38=new data) |
| 0x20000414 | 16 | RAM_0414 | Transfer statistics |
| 0x20000428 | 16 | RAM_0428 | Power management state |
| 0x20000468 | 8 | RAM_0468 | Suspend check flags |
| 0x200004A8 | 8 | RAM_04A8 | Comms handler scratch |
| 0x200005EC | 32 | RAM_05EC | ADC calibration data (from 0x18040) |

## Peripheral Summary

| Base Address | Bit-Band Alias | Purpose |
|--------------|----------------|---------|
| 0x40003000 | 0x42060000 | Secondary comm peripheral (IRQ1) |
| 0x40005000 | 0x420A0000 | Main mailbox controller |
| 0x40005100 | 0x420A2000 | Mailbox sub-controller 1 |
| 0x40005300 | 0x420A6000 | Mailbox sub-controller 3 (GPIO) |
| 0x40005400 | 0x420A8000 | Mailbox sub-controller 4 |
| 0x40005500 | 0x420AA000 | Mailbox command/data interface |
| 0x40005600 | 0x420AC000 | DMA/transfer engine |
| 0x40005800 | 0x420B0000 | Peripheral enable |
| 0x40008000 | — | Config write target (init only) |
| 0x40010004 | 0x42200080 | GPIO/status register (bit 0 = secondary comm result) |
| 0xE000E180 | — | NVIC ICER (IRQ disable) |

## ADC/Sensor Processing

Sub_0C98 and sub_0CF8 process **12+2 analog channels** from MMIO 0x40005008:
- 12 primary channels (32-bit samples at +0x00 through +0x28, one at +0x2C)
- 2 auxiliary channels (from 0x18080)
- Calibration data loaded from ROM at 0x18040 during init
- Each channel has gain (7-bit signed) and offset (7-bit signed) correction
- Output clamped to 0-1023 (10-bit range)
- IIR filter: `out = (3*prev + sample) / 4`

This likely monitors power rails, temperatures, or fan speeds on the southbridge.

---

## Deep Analysis: Channel Management Engine (sub_26AC)

The largest function in the firmware (~2.5KB). An **84-state machine** called every main loop iteration, managing the physical communication channel between Belize and the PSP.

### Architecture

- **State byte** at SRAM 0x20000418 (RAM_0414+4)
- **84 states** (0x00-0x53), 35 of which are unused/reserved (NOP)
- **49 active handlers** dispatched via sub_3766 computed branch table
- Compact encoding: states 0x15-0x51 use 2-byte Thumb branch trampolines at 0x288C-0x28DC jumping to handlers in the 0x2954-0x3088 range

### State Flow: Initialization

```
State 0x00: PERIPH_INIT
  Write 0x09 → MMIO 0x40005800 (enable mailbox)
  Write 0x2207 → MMIO 0x40005100 (config sub-controller 1)
  Call sub_2518 (secondary init)
  Clear timers, set state → 0x01

State 0x01: WAIT_READY
  Wait for counter ≥ 100 ticks (~100ms)
  Write 7 → MMIO 0x40005228
  Enable BB(0x40005100) bit
  Read channel mode from RAM_0428+2
  → state 0x02

State 0x02: LINK_SETUP
  Read config from ROM 0x18000+0x3C
  Write channel bytes to MMIO 0x40005600 (DMA)
  Distribute across 3 sub-channels via BB(0x40005228)
  Call FTBL+0x38 (link setup callback)
  Call sub_262E (helper)
  Poll mailbox 0x4000552C for response
  → state 0x03

State 0x03: VERIFY_CHANNEL
  Compare current channel mode vs saved value
  If changed → reconfigure
  Dispatch on channel mode byte:
    Mode 2 → state 0x14 (AM/PSK chain)
    Mode 3 → state 0x1B (FM chain)
    Mode 4 → state 0x20 (high-speed chain)
    Mode 5 → state 0x05 (direct mode)
  → state 0x04

State 0x04: RESET_AND_RELOAD
  Clear SBB flags
  Call sub_09DE (reset secondary SM state)
  → state 0x52

State 0x52: CHANNEL_DISPATCH
  Sub-dispatches on channel mode (2/3/4/5)
  Calls sub_0A24 (comms handler) with mode-specific parameters
  Sets up protocol-specific state chain:
    Mode 2 → state 0x14
    Mode 3 → state 0x1B
    Mode 4 → state 0x20
    Mode 5 → state 0x05/0x13
```

### Channel Mode State Chains

**Mode 2 (AM/PSK — longest chain):**
```
0x14 → 0x15 → 0x1A → 0x1B → 0x1D → 0x1E → 0x20 → 0x21 → 0x22 → 0x23
→ 0x24 → 0x25 → 0x27 → 0x28 → 0x2A → 0x2B → 0x2C → 0x2E → 0x2F
→ 0x31 → 0x32 → 0x33 → 0x35 → 0x36 → 0x37 → 0x39 → 0x3B → ...
```

**Mode 3 (FM):** 0x1B → 0x1D → ... (joins Mode 2 mid-chain)

**Mode 4 (High-speed):** 0x20 → 0x21 → ... (joins Mode 2 later)

**Mode 5 (Direct):** 0x05 → calls FTBL+0x74 or FTBL+0x80 directly

### Secondary Peripheral Communication

State 0x3B reads from the **secondary peripheral at MMIO 0x40003000**:
- Reads BB(0x42200080) for status flags
- Reads 0x40003000 controller registers
- Result feeds into GPIO bit at 0x40010004.0

### Error/Reset States

States 0x3D, 0x3E, 0x41 call `sub_09DE` (reset secondary state machine) and restart the channel setup.

---

## Deep Analysis: Protocol Handlers (sub_150E / sub_1634)

These two functions configure the communication protocol parameters by parsing a **packed 16-bit command word** and loading configuration templates from ROM.

### Command Word Bit Fields

```
Bit 15:     Valid/active flag (must be 1 for processing)
Bits 12-10: Sub-channel selector (0-7)
Bits 9-8:   Mode (0=default, 1=extended, 2=alt, 3=reset)
Bits 4-0:   Protocol ID
```

### Protocol ID → ROM Config Mapping

| ID | ROM Addr | Value | Name |
|----|----------|-------|------|
| 1 | 0x01FC | 0xFF008001 | BASE — basic protocol config |
| 2 | 0x0200 | 0xFF008002 | ALT — alternate timing |
| 3 | 0x0204 | 0xFF018003 | EXTENDED — extended protocol |
| 4 | 0x0208 | 0xFF018104 | SUBCHAN_A — sub-channel with merged bits |
| 5 | 0x020C | 0xFF018105 | SUBCHAN_B — sub-channel variant |
| 16 | 0x0210 | 0xFF018110 | SPECIAL — special mode (sets extra flag) |
| 17 | 0x0214 | 0xFF018111 | COMPLEX — dynamic timing adjustment |

### Config Word Format (32-bit)

```
Byte 3 [31:24]: 0xFF — validity/mask marker
Byte 2 [23:16]: 0x00 or 0x01 — high config (extended features)
Byte 1 [15:8]:  0x80 or 0x81 — medium config (sub-channel enable)
Byte 0 [7:0]:   Protocol ID echo
```

### sub_1634 Processing Flow

```
1. Check SBB(0x200000E6)+0x28 (link active flag)
   If 0 → set state=1 (idle), return

2. Read RAM_00CC+0 (halfword), extract bits[14:12]
   Call sub_13FC (memcpy) to copy channel context

3. Check bit 15 of command word
   If clear → return (no action)

4. Extract mode bits[9:8]:
   Mode 3 → set state=1, clear link flag, return (reset)

5. Extract protocol ID bits[4:0]:
   Mode 1 OR ID==6 → continue
   Otherwise → set state=1, return

6. Load ROM config template by protocol ID
   For IDs 4,5: merge sub-channel bits from RAM_0148+0x10

7. For ID 17 (COMPLEX): dynamic timing adjustment
   - Check SBB(0x20000416)+0x14 for channel type
   - Read RAM_0468+0x18 bits[4:2] for timing sub-mode:
     Sub-mode 0: Default timing (no adjustment)
     Sub-mode 1: If SBB(0x20000150)+0x2C set → add 0x1000, else add 0x400
     Sub-mode 2: Add 0x800 (extended timing)
   - Apply mask 0xFF0000FF to preserve ID and validity bytes

8. Post-processing: Read RAM_005C+0x0A bits[14:13]
   If bits == 2: add 0x2000 to config (override mode)
   Otherwise: clear bits 13-14

9. Write final config to RAM_008C+0x14
```

### sub_150E Processing Flow

Similar to sub_1634 but with an additional step:
1. Calls FTBL+0x08 with arg 0x100F (likely "get version/status")
2. Updates RAM_008C+0x10 flags: clears bits[14:12], sets bit[12]=1
3. Same protocol ID dispatch as sub_1634
4. Returns 1 (success) or 4 (unknown protocol ID)

### Helper: sub_13FC (memcpy)

Simple word-copy loop:
```c
void sub_13FC(uint32_t *dst, uint32_t *src, uint16_t count) {
    for (uint16_t i = 0; i <= count; i++)
        *dst++ = *src++;
}
```

---

## Complete Function Inventory

62 total functions identified (BL targets + vector table entries). 17 analyzed, 5 partially analyzed, ~20 un-analyzed utility functions, 7 IRQ stubs.

### IRQ Handlers

| IRQ | Address | Type | Description |
|-----|---------|------|-------------|
| IRQ0 | 0x1104 | Real (36B) | FTBL+0x30 indirect call — PSP callback trampoline |
| IRQ1 | 0x110A | Real (30B) | Secondary peripheral 0x40003000 — reads status, copies to output, sets GPIO |
| IRQ2 | 0x1128 | Real (8B) | FTBL+0x2C indirect call |
| IRQ3 | 0x1130 | Real (8B) | FTBL+0x28 indirect call |
| IRQ4 | 0x1138 | Stub | Unused |
| IRQ5 | 0x113A | Real (30B) | GPIO 0x40010004 bit manipulation |
| IRQ6 | 0x1158 | Real (46B) | Main data handler — loops calling FTBL+0x20 until state stabilizes. Processes RAM_008C+0x20 buffer, counts at +0x60 |
| IRQ7 | 0x119C | Stub | Unused |
| IRQ8 | 0x119E | Real (8B) | Short handler (likely timer) |
| IRQ9 | 0x0DB6 | Stub | Unused |
| IRQ10 | 0x36F4 | Real (28B) | **Mailbox interrupt** — ORs mailbox 0x40005500+0x2C status into RAM_03F4+4, sets pending flags at SBB(0x200003F4)+0x38/0x3C |
| IRQ11-15 | 0x11A6-0x11AE | Stub | All unused |

### Exception Handlers

| Exception | Address | Description |
|-----------|---------|-------------|
| Reset | 0x0318 | Jump to main init at 0x0080 |
| NMI | 0x0318 | Same as Reset (reboot on NMI) |
| HardFault | 0x031A | Infinite loop (hang on fault) |
| SVCall | 0x031C | BX LR (no supervisor calls) |
| PendSV | 0x031E | BX LR (no OS/task switching) |
| SysTick | 0x1CDC | **Watchdog timer** (218 bytes, see below) |

### SysTick Watchdog (sub_1CDC)

The SysTick handler is a periodic watchdog that:
1. Increments tick counter at RAM_03F4+0x0A
2. Checks pending mailbox flag SBB(0x200003F4)+0x38
3. Increments 16-bit general timer at RAM_0414+0x0A (capped at 0xFFFE)
4. Calls FTBL+0x50 (PSP periodic callback)
5. Decrements countdown at RAM_03F4+0x0C (if non-zero)
6. **Communication watchdog**: reads MMIO 0x40005000+0x0C/+0x10
   - If value exceeds threshold 0xF4 (244): increment error counter at RAM_03F4+0x15
   - If error count > 2: clear SBB flag, set BB(0x40005100) recovery bit
   - If phase counter RAM_03F4+0x14 > 5: set SBB(0x20000482)+0x24 error flag, force restart
   - If phase counter > 0x25 (secondary path): set SBB error, force full restart with SBB(0x20000062)+0x18

### NVIC Utilities

**sub_24CA** — NVIC enable: extracts IRQ number bits[4:0], writes to NVIC_ISER (0xE000E100)

**sub_1CA0** — NVIC priority set: computes SHPR register offset from exception/IRQ number, applies 8-bit priority with masking

### Utility Functions

**sub_36B6** (called 10x) — State transition dispatcher with timeout. Uses sub_3766 computed branch. Sets up timers: 0x1388 (5000) ticks primary timeout, 0xBB8 (3000) secondary. Checks timer against 0x1770 (6000) max.

**sub_265E** (called 6x) — Channel status update. Reads RAM_0428+0x58 (halfword), stores to RAM_0414+0x0C. Sets SBB(0x20000428)+4. If SBB(0x20000464)+0x84 non-zero: clears BB(0x40010004)+0x2C.

**sub_0C64** (called 5x) — ADC calibration apply. Reads gain (signed 8-bit) and offset (signed 8-bit) from stack params, applies: `result = (sample * (gain + 256)) >> 8 + offset`, clamps to 0-1023 (10-bit). Stores at RAM_05EC+0x1C.

**sub_24CA** (called 4x) — NVIC interrupt enable. See above.

**sub_11FC** (called 3x) — Signal level classifier. Reads MMIO 0x40005000+0x0C signal level, compares against two threshold tables at ROM 0x3780 and 0x02A0 (indexed by channel at RAM_00F4+6). Returns 2-bit classification in RAM_00F4 bits[1:0] (low/med/high) and 2-bit secondary in bits[3:2]. Also compares RAM_00FC against RAM_03F4+0x1E for over-range flag at SBB(0x200000F6).

**sub_12CC** (called 3x) — Power state manager. Reads RAM_0468+0x48 bits[2:0] for power mode. Mode 6: set flag +2 in status byte. Mode 7: inverts SBB(0x200000F4)+0x28, copies to SBB(0x20000478)+0x0C, enables BB(0x40005404)+4. Other modes: inverts flag, copies, disables +4. Calls sub_2680.

**sub_1CA0** (called 3x) — NVIC priority set. See above.

**sub_1DDE** (called 3x) — Timeout checker. Compares RAM_03F4+0x18 timer against RAM_0428+0x32 threshold. If exceeded: sets BB(0x40010004)+4 GPIO. Also checks timer against 0xFFFE max.

**sub_2646** (called 3x) — Transmit ready flag. Sets SBB(0x20000428)+0x0C = 1. If SBB(0x20000464)+0x8C non-zero: clears BB(0x40010004)+0x2C.

**sub_3642** (called 3x) — Link restart controller. Arg 0=reset link, 1=restart with status check. For arg 1: checks SBB(0x20000066)+0x14, reads SBB(0x200000B4)+0x28, manipulates BB(0x40005400), reads MMIO 0x40005300+8, writes 0x40005500+0x34, sets SBB recovery flags.

**sub_0972** (called 1x) — Watchdog timer init. Loads config from ROM at 0x02B8, writes to MMIO 0x40008000, sets mode=3 at +8.

**sub_13EC** (called 1x) — Link status read. Sets SBB(0x20000150)+0x28 = 1, reads SBB(0x200000F4)+0x54, returns lower 16 bits.

**sub_1E46** (called 2x) — Channel mode validator. Complex bit-field checks on SBB(0x20000416)+0x20 and RAM_00F4 bits. Returns 1 if mode is valid, 0 otherwise.

**sub_24B6** (called 2x) — Pending check. Reads SBB(0x20000378)+0x38 — returns 1 if non-zero (operation pending).

**sub_257E** (called 2x) — Buffer clear. Zeros 13 words at RAM_0428+0x70 through RAM_04A8+0x20. Used during initialization/reset.

**sub_259E** (called 2x) — Transfer state save. Copies SBB(0x20000278) fields (+0x20, +0x1C, +0x10) to SBB(0x20000480). Clears SBB(0x20000416)+0x14. Checks RAM_0248+0x30 bit pattern for special mode flag.

**sub_2680** (called 2x) — Transmit complete flag. Sets SBB(0x20000428)+0x14 = 1. If SBB(0x20000464)+0x94 non-zero: clears BB(0x40010004)+0x2C.

### Threshold Tables (ROM)

**Signal thresholds at 0x3780** (used by sub_11FC):
| Index | Value | Purpose |
|-------|-------|---------|
| 0 | 266 | Channel 0 high threshold |
| 1 | 266 | Channel 1 high threshold |
| 2 | 433 | Channel 2 high threshold |
| 3 | 433 | Channel 3 high threshold |

**Secondary thresholds at 0x02A0**:
| Index | Value | Purpose |
|-------|-------|---------|
| 0 | 33 | Low threshold ch0 |
| 1 | 66 | Low threshold ch1 |
| 2 | 133 | Low threshold ch2 |
| 3 | 133 | Low threshold ch3 |
| 4 | 55 | Mid threshold |
| 5 | 300 | High threshold |
| 6 | 3000 | Timeout threshold |
| 7 | 60 | Minimum threshold |

### GPIO Bit-Band Map (0x40010004)

The GPIO register at MMIO 0x40010004 is accessed extensively via bit-band:
| BB Address | Bit | Used By | Purpose |
|------------|-----|---------|---------|
| BB+0x04 | 1 | sub_1DDE, timeout | Timeout indicator |
| BB+0x08 | 2 | IRQ1 | Secondary peripheral status |
| BB+0x20 | 8 | IRQ1 | Data ready flag |
| BB+0x2C | 11 | sub_265E, sub_2646, sub_2680 | Channel active/clear flag |
