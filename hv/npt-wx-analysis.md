# PS5 HV NPT W^X Analysis — FW 6.02

**Date:** 2026-12-10
**Tool:** ps5-scanner v1.3.0 (standalone, no SVM init)

## Boot Parameters

| Parameter | Value |
|-----------|-------|
| kbase | `0xffffffff817d0000` |
| Guest DMAP | `0xffffe58700000000` |
| Guest CR3 | PA `0x08c14000` |
| allproc | `0xffffffff84c99d20` |
| kernel_pmap_store | `0xffffffff85714358` |

## Key Finding: NPT Enforces W^X

The PS5 hypervisor uses AMD SVM Nested Page Tables (NPT) to enforce
Write XOR Execute at 4KB granularity across the kernel's physical
memory. Guest page tables mark kernel text as RWX (flags `0x1A3`),
but the NPT overrides permissions per-section.

## NPT Permission Map

NPT leaf-level page tables (PTs) are readable from the guest at
PA `0x8c16000`–`0x8c28000+`. Upper levels (PML4/PDPT/PD) are hidden.

### NPT PTs by Section

| NPT PT PA | Target PA Range | Size | NPT Flags | Perms | Section |
|-----------|----------------|------|-----------|-------|---------|
| `0x8c16000` | `0x0000000`–`0x01FFFFF` | 2MB | `0x0103` | RW- | Low memory |
| `0x8c17000` | `0x1600000`–`0x17FFFFF` | 2MB | `0x0103` | RW- | Pre-kernel |
| `0x8c18000` | `0x1800000`–`0x19FFFFF` | 2MB | `0x0101`+bit58 | R-X | Kernel .text |
| `0x8c19000` | `0x1A00000`–`0x1BFFFFF` | 2MB | `0x0101`+bit58 | R-X | Kernel .text |
| `0x8c1a000` | `0x1C00000`–`0x1DFFFFF` | 2MB | `0x0101`+bit58 | R-X | Kernel .text |
| `0x8c1b000` | `0x1E00000`–`0x1FFFFFF` | 2MB | `0x0101`+bit58 | R-X | Kernel .text |
| `0x8c1c000` | `0x2000000`–`0x21FFFFF` | 2MB | `0x0101`+bit58 | R-X | Kernel .text |
| `0x8c1d000` | `0x2200000`–`0x23FFFFF` | 2MB | `0x0101`+bit58 | R-X | Kernel .text |
| `0x8c1e000` | `0x2400000`–`0x25FFFFF` | 2MB | mixed | **RWX→RW-** | Transition |
| `0x8c1f000` | `0x2600000`–`0x27FFFFF` | 2MB | `0x80...0101` | R-- | Kernel .rodata |
| `0x8c20000` | `0x2800000`–`0x29FFFFF` | 2MB | `0x80...0101` | R-- | Kernel .rodata |
| `0x8c21000` | `0x2A00000`–`0x2BFFFFF` | 2MB | `0x80...0101` | R-- | Kernel .rodata |
| `0x8c22000` | `0x2C00000`–`0x2DFFFFF` | 2MB | `0x80...0101` | R-- | Kernel .rodata |
| `0x8c23000` | `0x2E00000`–`0x2FFFFFF` | 2MB | `0x80...0121`→`0x80...0123` | R--→RW- | rodata/data boundary |
| `0x8c24000` | `0x3000000`–`0x31FFFFF` | 2MB | `0x80...0103` | RW- | Kernel .data |
| `0x8c25000` | `0x3200000`–`0x33FFFFF` | 2MB | `0x80...0103` | RW- | Kernel .data |
| `0x8c26000` | `0x3400000`–`0x35FFFFF` | 2MB | `0x80...0103` | RW- | Kernel .data |
| `0x8c27000` | `0x3600000`–`0x37FFFFF` | 2MB | `0x80...0103` | RW- | Kernel .data |
| `0x8c28000` | `0x3800000`–`0x39FFFFF` | 2MB | `0x80...0103` | RW- | Kernel .data |

### Transition PT Detail (0x8c1e000)

The text→data boundary PT has per-4KB mixed permissions:

- **Entries 0–47** (PA `0x2400000`–`0x242FFFF`): flags `0x0123` = **RWX**
- **Entry 48+** (PA `0x2430000`+): flags `0x80...0103` = **RW-** (NX set)

Exact boundary: **PA `0x2430000`** (48 × 4KB = 192KB into the 2MB page)

### rodata→data Boundary (0x8c23000)

- Entries 0–255 (PA `0x2E00000`–`0x2EFFFFF`): `0x80...0121` = **R--**
- Entry 256+ (PA `0x2F00000`+): `0x80...0123` = **RW-**

## 192KB RWX Gap

**Location:** PA `0x2400000`–`0x242FFFF` (48 pages)
**Content:** Filled with DMAP base pointers (`0xffffe58700000000`)
**Nature:** Data (per-CPU DMAP lookup table), not code

### Defense Layers

| Layer | PA 0x2400000–0x242FFFF | PA 0x2430000+ |
|-------|------------------------|---------------|
| NPT | **RWX** (gap) | RW- |
| Guest DMAP PTE | Unmapped (text hole) | RW- |
| Guest kernel text PTE | RWX (permissive) | RW- |
| **Net via kwrite64(DMAP+PA)** | **Blocked** | RW- |

### Exploit Path (Theoretical)

The RWX gap is reachable with a kread64/kwrite64 primitive:

1. **Remap in DMAP**: kwrite64 to DMAP PT at PA `0x8cc9000` to create
   a PTE for PA `0x2400000` (this PT page is itself in NPT-writable memory)
2. **Write shellcode**: kwrite64 to DMAP + `0x2400000` through the new mapping
3. **Execute**: Jump to kernel VA `0xFFFFFFFF82400000` — NPT allows execute

The HV trusts the guest DMAP text hole as a defense layer. Since the
guest page tables are themselves writable via DMAP (the HV doesn't
write-protect them in the NPT), this mitigation can be bypassed.

## Bit 58 (Sony-custom?)

NPT text entries have bit 58 set (`0x04...` prefix). Only present on
R-X entries, absent on R-- and RW- entries. Possibly:
- AMD VNPT execute-only page support
- Sony-custom protection/tag bit
- Reserved bit repurposed by Sony's HV

## Guest Page Table Layout

### Guest PML4 (PA 0x8c14000)
- PML4[356]: Recursive self-map → `0x8c14000`
- PML4[459]: DMAP → PDPT at `0x8c00000`
- PML4[511]: Kernel text/data → PDPT at `0x8c15000`

### Kernel Text PD (PA 0x8cc4000, within PDPT[510])

| PDE | VA Range | PA | Flags | Type |
|-----|----------|-----|-------|------|
| [0] | `0xFFFFFFFF80000000` | PT `0x8c16000` | `0x023` | Fine-grained |
| [11] | `0xFFFFFFFF81600000` | PT `0x8c17000` | `0x023` | kbase entry |
| [12-17] | `0xFFFFFFFF81800000` | `0x1800000`+ | `0x1A3` | .text (2MB, RWX) |
| [18] | `0xFFFFFFFF82400000` | PT `0x8c1e000` | `0x023` | text/data boundary |
| [19-22] | `0xFFFFFFFF82600000` | `0x2600000`+ | `0x80...1A1` | .rodata (2MB, NX+RO) |
| [23] | `0xFFFFFFFF82E00000` | PT `0x8c23000` | `0x023` | rodata/data boundary |
| [24-31] | `0xFFFFFFFF83000000` | `0x3000000`+ | `0x80...1A3/1E3` | .data/.bss (2MB, NX+RW) |

### DMAP Text Hole (PD at PA 0x8cc5000)

| PDE | PA Range | Mapping |
|-----|----------|---------|
| [0] | 0–2MB | PT `0x914e000` (fine-grained) |
| [1-10] | 2–22MB | 2MB pages (RW, identity) |
| [11] | 22–24MB | PT `0x8cc8000` (fine-grained boundary) |
| [12-17] | **24–36MB** | **ZEROS — TEXT HOLE** |
| [18] | 36–38MB | PT `0x8cc9000` (fine-grained, entries 0-47 also zero) |
| [19+] | 38MB+ | 2MB pages (RW, identity) |

The DMAP text hole (PDE[12-17]) plus fine-grained zeros in PDE[18]
entries 0-47 covers PA `0x1800000`–`0x242FFFF` exactly — matching
the NPT R-X and RWX regions.

## Physical Memory Map (from DMAP PDPT)

| PDPT Entry | PA Range | Type |
|------------|----------|------|
| [28] | 0–1GB | 2MB pages (PD at `0x8cc5000`) |
| [29] | 1–2GB | 2MB pages (PD at `0x8cc6000`) |
| [30] | 2–3GB | 2MB pages (PD at `0x915a000`, special flags) |
| [31] | 3–4GB | 2MB pages (PD at `0x914a000`, special flags) |
| [32-43] | 4–16GB | 1GB pages (identity, main RAM) |
| [44] | 16–17GB | PD at `0x8cca000` (device/GPU memory) |
| [45-63] | 17–35GB | PD tables with NX (MMIO/device) |

## VMCBs: NPT-Protected

Scanned PA 0–1GB with tight VMCB signature filters (ASID=1, EFER LME+LMA,
CR0 PE+PG, RIP in kernel range, LSTAR in kernel range, nCR3 page-aligned):
**0 valid VMCBs found**. The HV completely unmaps VMCB pages from the guest
physical address space via NPT.
