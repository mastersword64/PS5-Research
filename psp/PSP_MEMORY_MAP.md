# PS5 PSP Physical Address Map (FW 6.02)

Extracted by walking LPAE 64-bit page tables in TMR #6 via `psppt` and `pspdump` commands.

## TMR Access Model

TMR permissions are 16-bit LE at PA `0x62A22008` (32 entries × 16 bits).
**Bit 1 (0x2) is the CPU-access gate:**

| TMR | Perm | CPU Read | Size   | Content |
|-----|------|----------|--------|---------|
| #1  | 0x7 (RWX) | YES | ~32MB | HV page tables, NPT |
| #6  | 0x3 (RW-) | YES | ~32MB | PSP page tables + data |
| #7  | 0x1 (R--) | POISON | ~12MB | PSP firmware code |
| #10 | 0x3 (RW-) | YES | 64KB  | Zeros (unused?) |
| #11 | 0x0 (---) | POISON | 8MB   | Unknown |
| #12 | 0x0 (---) | POISON | ~6MB  | Unknown |
| #13 | 0x0 (---) | 0xFFFF  | 4MB   | Unknown (MMIO?) |

Poison value: `0x000000020037706E` (hardware enforced by PSP TMR controller).

## PSP LPAE Page Table Format

- 64-bit entries (ARM LPAE, NOT ARM32 short-descriptor)
- L3 page entries: bits[1:0]=11, PA in bits[39:12]
- L2 block entries: bits[1:0]=01, PA in bits[39:21] (2MB blocks)
- Attributes: hi = bits[63:50], lo = bits[11:2]

Two attribute sets observed:
- `lo=0x05D` (AttrIndx=5, outer-shareable): normal cached memory
- `lo=0x13D` (AttrIndx=7, inner-shareable): device/strongly-ordered memory

## PSP Physical Address Map

Scan of first 32KB of TMR #6 found **805 pages + 122 blocks + 0 table pointers**.

### PA Range Summary (per boot — base addresses change)

| PA Range | Entries | Type | Content |
|----------|---------|------|---------|
| 0x01570000-0x01798000 | ~50 | 4KB pages (cached) | PSP command ring buffer |
| 0x017A0000-0x017C6000 | ~20 | 4KB pages (cached) | DMA buffers |
| TMR #6 base | 122 | 2MB blocks (lo=0x001) | Page tables themselves (self-map) |
| 0x05E338000-0x05EB46000 | ~366 | 4KB pages (cached) | SMU/MMIO config descriptors |
| 0x060600000-0x061000000 | ~6 | 2MB blocks (device) | Encrypted data / crypto material |
| 0x061600000-0x06A600000 | ~300+ | 4KB pages (cached) | Kernel DMA area (see below) |

## Discovered Data Structures

### 1. SLB2 Firmware Container (PA 0x064800000)

```
Magic: "SLB2", version 3, 2 entries
Entry 0: name "80091000", offset 0x3000
Entry 1: name "80091001", offset 0x3000
```

SLB2 is the PS5 firmware container format. Module IDs 80091000/80091001
are PSP firmware blob identifiers.

### 2. PHBS Boot Header (PA 0x062800000)

```
Size: 0xD8, Magic: "PHBS"
Firmware load addresses:
  0x63800000 — x86 bootstrap code (size 0x2000)
  0x63804000 — IVBP validation params (size 0x368)
  0x6381C000 — IDT/descriptor stubs
  0x638A2000 — boot verification checksums
  0x638A6000 — additional boot data
```

### 3. x86 Secure Boot Bootstrap (PA 0x63800000)

The BIOS/UEFI replacement loaded by PSP for x86 CPU boot:

```asm
0x000: CLI                        ; disable interrupts
0x001: MOV EAX, 1
0x006: CPUID                      ; identify CPU core
0x008: SHR RBX, 24                ; extract APIC ID
0x00C: LEA EAX, [EBX+1]
0x00F: IMUL EAX, EAX, 0x1000     ; compute core offset
...
0x020: LGDT [...]                 ; load GDT
0x030: MOV DS/ES/SS/FS/GS, AX    ; set segment registers
...
0x168: AESKEYGENASSIST xmm1, xmm4, 0x01  ; AES key expansion
       ; (Secure Boot firmware decryption)
```

Includes CPU initialization, GDT/segment setup, and AES key expansion
for decrypting the next boot stage.

### 4. IVBP Structure (PA 0x63804000)

```
Magic: "IVBP" (Initial Validation Boot Parameters), version 1
Contains cryptographic signatures for boot chain validation.
```

### 5. PSP Command Ring Buffer (PA 0x01754000+)

32-byte entries recording PSP operations:

```
+0x00: [4B timestamp] [4B command_flags]
+0x08: [8B boot_sequence_number]  (increments each boot: 4→9→...)
+0x10: [8B result/data]
+0x18: [8B zero]
```

Command flag types observed:
- `0x80001f04` / `0x80001e04`: memory read/write operations
- `0x80004f04` / `0x80004204` / `0x80004304`: device register access
- `0x0301b514`: special operations (DMA config?)
- `0x0400001a`: device register operations

Header page (PA+0x0000) contains write pointer and 0x55 fill pattern.

### 6. PlayStation Telemetry (PA 0x065000000+)

JSON-formatted system telemetry in DRAM visible to PSP via DMA:

```json
{
  "consoleType": "PS5",
  "consoleSessionId": "00001c0",
  "clockType": "networkClock",
  "eventId": "native:TelemetryProcessingError"
}
```

Telemetry endpoint: `s.aem.playstation.com/b/ss/segameplay-prod/1/gctxhr-4.9.0`
(Adobe Analytics / AEM)

Event rate limit configuration found:
- `native:PriceError`: 1000
- `native:PeripheralConnection`: 1000
- `native:PlayGoApiStats`: 1
- `native:PlusRightsChecksInvalid`: 1000
- `native:PowerUsage`: 1000
- `native:PlayFirstTrial`: 1000
- `native:PlayAreaEditor`: 1000

### 7. Kernel Pointers (PA 0x061600000+)

FreeBSD kernel virtual addresses visible via PSP DMA:
```
0xffffa03a5db0aa40, 0xffffa03a52743300, ...
```

### 8. MMIO Register Descriptors (PA 0x064E00000)

```
+0x00: 0039C000 C0023F00  — MMIO C0023F00 (MP1/SMU FW version)
+0x10: 00000003 C0021100  — MMIO C0021100 (MP1/SMU message regs)
+0x20: 00000504 C0064900  — MMIO C0064900 (NBIO/PCIe config)
```

## Key Conclusions

1. **PSP firmware (TMR #7) is NOT readable from CPU** — hardware poison enforced
2. **PSP page tables (TMR #6) ARE readable** — full LPAE walk extracts complete PA map
3. **PSP's DMA reaches kernel memory** — telemetry, kernel pointers, and x86 code visible
4. **x86 Secure Boot chain fully readable** — bootstrap code, IVBP, AES key expansion
5. **SLB2 + PHBS headers expose firmware layout** — module IDs and load addresses
6. **Command ring buffer records PSP operations** with timestamps and boot sequence
7. **Telemetry JSON reveals Sony's analytics infrastructure** — Adobe AEM endpoint, event types, rate limits
8. All TMR base addresses change per boot — must re-read TMR table each time
