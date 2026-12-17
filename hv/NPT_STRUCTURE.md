# PS5 NPT (Nested Page Table) Dump — FW 6.02

Dumped via mailbox GETINFO + gascan on 2026-12-10.

## VMCB State (via mailbox GETINFO cmd 3)

```
R14 (VMCB HV VA) = 0x446b95059000
R12 (handler arg) = 0x446b950020a0

VMCB fields:
  +0x000 CR_INTERCEPTS          = 0x0000000000100000
  +0x008 EXCEPT_INTERCEPTS      = 0x40000000 (#DB only)
  +0x00c MISC1_INTERCEPTS       = 0xdc480026
  +0x010 MISC2_INTERCEPTS       = 0x0000417f
  +0x040 IOPM_BASE              = 0x62a26000
  +0x048 MSRPM_BASE             = 0x62a24000
  +0x058 GUEST_ASID             = 1
  +0x070 EXITCODE               = 0x7C (MSR intercept)
  +0x078 EXITINFO1              = 1 (WRMSR)
  +0x090 NP_ENABLE              = 0x8 (NP + GMET)
  +0x0b0 NCR3 (NPT root)       = 0x62a87000
  +0x0c0 VMCB_CLEAN             = 0xFFFFFFFF
  +0x4d0 GUEST_EFER             = 0x11d01 (SVME set)
  +0x548 GUEST_CR4              = 0x340ee0
  +0x550 GUEST_CR3              = 0x08e4c000
  +0x558 GUEST_CR0              = 0x80050033
  +0x578 GUEST_RIP              = (trampoline trigger code)
  +0x608 GUEST_LSTAR            = kbase + syscall_offset
  +0x620 GUEST_KERNEL_GS        = per-CPU data
```

## NPT Structure

### PML4 (PA 0x62a87000)
- Only entry [0] populated: → PDPT @ PA 0x62a88000
- Guest address space limited to first 512 GB

### PDPT (PA 0x62a88000) — 35 entries populated

| Idx | GPA Range | Type | Target PA | Flags | Notes |
|-----|-----------|------|-----------|-------|-------|
| 0 | 0x00000000 - 0x3FFFFFFF | PD | 0x62a89000 | P RW U A | Low RAM, fine-grained |
| 1 | 0x40000000 - 0x7FFFFFFF | PD | 0x62a8d000 | P RW U A | Contains HV PA range |
| 2 | 0x80000000 - 0xBFFFFFFF | 1GB | 0x80000000 | P RW U A D PS NX | PCI MMIO hole |
| 3 | 0xC0000000 - 0xFFFFFFFF | PD | 0x62a92000 | P RW U A | Top of low memory |
| 4-15 | 0x100000000 - 0x3FFFFFFFF | 1GB each | identity | P RW U PS | 12 GB RAM (0x187 flags) |
| 16-17 | 0x400000000 - 0x47FFFFFFF | 1GB each | identity | P RW U A D PS | 2 GB (accessed+dirty) |
| 18-33 | 0x480000000 - 0x87FFFFFFF | 1GB each | identity | P RW U PS | 16 GB RAM |
| 34 | 0x880000000 - 0x8BFFFFFFF | 1GB | 0x880000000 | P RW U PS NX D | Last mapped |
| 35-511 | | | | | Not present |

### Raw PDPT entries

```
[0]  0x0010000062a89027  → PD @ 0x62a89000
[1]  0x0010000062a8d027  → PD @ 0x62a8d000
[2]  0x80100000800001ff  → 1GB page PA=0x80000000 (NX, MMIO)
[3]  0x0010000062a92027  → PD @ 0x62a92000
[4]  0x0010000100000187  → 1GB identity 0x100000000
[5]  0x0010000140000187  → 1GB identity 0x140000000
[6]  0x0010000180000187  → 1GB identity 0x180000000
[7]  0x00100001c0000187  → 1GB identity 0x1C0000000
[8]  0x0010000200000187  → 1GB identity 0x200000000
[9]  0x0010000240000187  → 1GB identity 0x240000000
[10] 0x0010000280000187  → 1GB identity 0x280000000
[11] 0x00100002c0000187  → 1GB identity 0x2C0000000
[12] 0x0010000300000187  → 1GB identity 0x300000000
[13] 0x0010000340000187  → 1GB identity 0x340000000
[14] 0x0010000380000187  → 1GB identity 0x380000000
[15] 0x00100003c0000187  → 1GB identity 0x3C0000000
[16] 0x00100004000001e7  → 1GB identity 0x400000000 (A+D)
[17] 0x00100004400001e7  → 1GB identity 0x440000000 (A+D)
[18] 0x0010000480000187  → 1GB identity 0x480000000
...
[33] 0x00100007c0000187  → 1GB identity 0x7C0000000
[34] 0x801000088000019f  → 1GB 0x880000000 (NX, last)
```

### Flag decode
- Bit 0 (P): Present
- Bit 1 (RW): Read/Write
- Bit 2 (U): User accessible
- Bit 5 (A): Accessed
- Bit 6 (D): Dirty
- Bit 7 (PS): Page Size (1GB page)
- Bit 52: GMET (Guest Mode Execute Trap) — execute-only
- Bit 63 (NX): No Execute

## Page Directory Walk: PDPT[1] — GPA 0x40000000-0x7FFFFFFF

PD at PA 0x62a8d000, 512 entries (each 2MB).

### Memory layout (PD level)

```
PD[0-255]:   GPA 0x40000000-0x5FFFFFFF  512MB  2MB identity (0x1E7: P|RW|U|A|D|PS|GMET)
PD[256-257]: GPA 0x60000000-0x603FFFFF    4MB  NOT PRESENT (pre-HV guard)
PD[258]:     GPA 0x60400000-0x605FFFFF   64KB  Fine-grained PT @ 0x62a8e000 (only top 64KB mapped, no GMET)
PD[259]:     GPA 0x60600000-0x607FFFFF    2MB  2MB identity
PD[260-261]: GPA 0x60800000-0x60BFFFFF    4MB  NOT PRESENT (pre-HV guard)
PD[262-275]: GPA 0x60C00000-0x627FFFFF   28MB  2MB identity
PD[276-291]: GPA 0x62800000-0x647FFFFF   32MB  NOT PRESENT — HYPERVISOR HOLE
PD[292-507]: GPA 0x64800000-0x7F7FFFFF  432MB  2MB identity
PD[508]:     GPA 0x7F800000-0x7F9FFFFF    ?    Fine-grained PT @ 0x62a8f000
PD[509]:     GPA 0x7FA00000-0x7FBFFFFF    2MB  2MB identity
PD[510-511]: GPA 0x7FC00000-0x7FFFFFFF    ?    Fine-grained PT @ 0x62a90000-0x62a91000 (APIC region?)
```

### The 32 MB Hypervisor Hole (PD[276-291])

All 16 PD entries are 0x0000000000000000 (NOT PRESENT).

GPA range: **0x62800000 - 0x647FFFFF** (32 MB)

Any guest access to this range triggers a nested page fault (#NPF VMEXIT 0x400),
giving the HV full control. The HV's #NPF handler uses **trap-and-emulate**:
it selectively allows reads to some structures while blocking others.

| HV Structure | Physical Address | PD Entry | Guest DMAP Access |
|---|---|---|---|
| HV code (.text) | 0x62831000 | PD[276] = 0 | Blocked (TMR + NPT hole) |
| HV BSS (.bss) | 0x62868000 | PD[276] = 0 | Blocked |
| PSP flag | 0x6286F1C0 | PD[276] = 0 | Blocked |
| Mode flag | 0x6286EE00 | PD[276] = 0 | Blocked |
| MSRPM | 0x62A24000 | PD[277] = 0 | **Allowed** (HV #NPF handler emulates) |
| IOPM | 0x62A26000 | PD[277] = 0 | **Allowed** |
| VMCB[0] | 0x62A57000 | PD[277] = 0 | Allowed (read during init) |
| NPT PML4 | 0x62A87000 | PD[277] = 0 | **Allowed** |
| NPT PDPT | 0x62A88000 | PD[277] = 0 | **Allowed** |
| NPT PDs | 0x62A89-92000 | PD[277] = 0 | **Allowed** |

**Key insight:** The NPT hole is NOT a read barrier — it is a **write/execute barrier only**.
The HV's #NPF handler allows ALL reads to the entire 32MB region, including HV code,
BSS, PSP flag, and mode flag. The NPT hole prevents guest writes and code execution
in the HV range, but all data is fully readable from guest DMAP.

### NPF Probe Results

Systematic probing confirmed: **every address in the 32MB hole is readable**.

| GPA | PD entry | What lives here | First qword | Result |
|---|---|---|---|---|
| 0x60000000 | PD[256] | Pre-HV guard | 0xffffbcc300000000 | OK |
| 0x60800000 | PD[260] | Pre-HV guard | 0xffffffffffffffff | OK |
| 0x62800000 | PD[276] | HV header | 0x53424850000000d8 | OK |
| 0x62831000 | PD[276] | HV .text code | 0xd18948f889485150 | OK |
| 0x62868000 | PD[276] | HV .bss | 0x0000080c02800000 | OK |
| 0x6286EE00 | PD[276] | HV mode flag | 0x0000000100000001 | OK |
| 0x6286F1C0 | PD[276] | PSP flag | 0x0000000000000001 | OK |
| 0x62A00000 | PD[277] | Before MSRPM | 0x0000000000000000 | OK |
| 0x62A30000 | PD[277] | Between structures | 0xffffffff00000000 | OK |
| 0x62C00000 | PD[278] | Deep in hole | 0x31ce5e303236ddc4 | OK |
| 0x64000000 | PD[288] | Near end of hole | 0xffffbcc300000000 | OK |
| 0x64600000 | PD[291] | Last hole entry | 0xffffbcc300000000 | OK |

**Implications:**
- HV code is **fully dumpable** from guest DMAP
- PSP flag (value=1) confirms PSP monitoring is active
- TMR does NOT block CPU reads from guest mode
- NPT hole only prevents guest WRITES and CODE EXECUTION in HV range

### Pre-HV Guard Holes

- PD[256-257]: GPA 0x60000000-0x603FFFFF (4MB) — readable, contains 0xffffbcc300000000
- PD[260-261]: GPA 0x60800000-0x60BFFFFF (4MB) — readable, contains 0xffffffffffffffff

### Fine-grained Page Tables

| PD Entry | GPA Range | PT PA | Purpose |
|---|---|---|---|
| PD[258] | 0x60400000-0x605FFFFF | 0x62a8e000 | 16/512 entries, PT[496-511] only, 64KB at 0x605F0000, flags 0x107 **no GMET** |
| PD[508] | 0x7F800000-0x7F9FFFFF | 0x62a8f000 | 512/512 entries, full 2MB, mixed 0x167/0x127/0x107, GMET on all |
| PD[510] | 0x7FC00000-0x7FDFFFFF | 0x62a90000 | 512/512 entries, full 2MB, mixed flags, GMET on all |
| PD[511] | 0x7FE00000-0x7FFFFFFF | 0x62a91000 | 512/512 entries, full 2MB, top 256KB never accessed (0x107) |

## Key Observations

1. **Total guest physical memory: ~8.75 GB** (35 x 1GB entries, though some use PDs for finer granularity)
2. **GMET (bit 52) is set on ALL entries** — the HV enforces execute-only on all code pages
3. **PCI MMIO hole at GPA 2-3 GB** (0x80000000-0xBFFFFFFF) — 1GB page with NX, identity mapped
4. **32 MB NPT hole at GPA 0x62800000-0x647FFFFF** — write/execute barrier, ALL reads allowed
5. **ALL HV memory is readable from guest DMAP** — code, BSS, PSP flag, VMCB, NPT, MSRPM, IOPM
6. **HV code is fully dumpable** — entire .text section at PA 0x62831000 readable via gascan
7. **TMR does not block guest CPU reads** — only the HV's own DMAP lacks mappings for its memory
8. **PD[258] is GMET-free** — only 64KB at GPA 0x605F0000 has no execute-only enforcement

