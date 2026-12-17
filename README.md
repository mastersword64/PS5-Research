# PS5 Security Architecture Research — PSP, ICC & Hypervisor (FW 6.02)

Original reverse engineering documentation of the PlayStation 5's security architecture, focusing on the Platform Security Processor (PSP), Inter-Chip Communication (ICC) protocol, Belize southbridge, and the HyLonome hypervisor.

All findings are from firmware 6.02 on retail hardware (disc edition).

---

## PSP (Platform Security Processor)

The PS5 uses an AMD Platform Security Processor (Cortex-A5 based) as its hardware root of trust.

### Key Findings

- **PSP Memory Map** — Complete physical address map with ~805 pages mapped via ARM LPAE page tables. TMR #6 (page tables) is CPU-readable; TMR #7 (firmware) is not. PSP DMA reaches kernel memory.
  - [`psp/PSP_MEMORY_MAP.md`](psp/PSP_MEMORY_MAP.md)

- **PSP ↔ HV Communication** — The PSP communicates with the hypervisor through a shared memory region (HPSM protocol) using 4 C2P command opcodes:
  - `0x00` MAP_SHARED_MEMORY — Maps shared pages during init
  - `0x20` VERIFY_HV_INTEGRITY — Registers HV header for integrity monitoring
  - `0x21` IVM_CRASH_DUMP — Sends crash context for secure logging
  - `0xFF` TEST_MESSAGE — Echo test during PSP init
  - [`psp/PSP_HV_DRIVER.md`](psp/PSP_HV_DRIVER.md)

- **PSP Monitoring Model** — Three-layer protection:
  1. **Continuous**: 60 Hz heartbeat counters for core liveness (14 channels, all synchronized)
  2. **Event-driven**: P2C ring messages for security violations
  3. **Periodic**: VERIFY_HV_INTEGRITY hash checks of HV binary

- **PSP MMIO** — Hardware-protected at PA `0x638A2000` (16KB). Both qword and dword reads cause instant system freeze from any privilege level, including HV host context. The PSP's bus fabric blocks all x86-side access.

- **MSRPM Integrity Monitoring** — The PSP monitors the MSRPM (MSR Permission Map) in real-time. Any modification to the intercept bit for MSR `0xC0010020` (microcode patch loader) triggers an immediate system reset, even when restored within microseconds.

### TMR (Trusted Memory Regions)

8 active TMR entries protecting ~99 MB of physical memory:

| # | Start PA | End PA | Size | Perm | Description |
|---|----------|--------|------|------|-------------|
| 01 | `0x0C930000` | `0x0E9D0000` | 32.6 MB | 0x7 (RWX) | PSP code/data |
| 06 | `0x0EC00000` | `0x10C10000` | 32.1 MB | 0x3 (RW) | PSP scratch/heap |
| 07 | `0x05500000` | `0x06170000` | 12.4 MB | 0x1 (R) | Read-only PSP data |
| 10 | `0x7F990000` | `0x7F9A0000` | 64 KB | 0x3 (RW) | High MMIO / critical region |
| 11 | `0x64000000` | `0x64800000` | 8.0 MB | 0x0 | Above PSP MMIO |
| 12 | `0x60000000` | `0x605F0000` | 5.9 MB | 0x0 | PSP firmware region |
| 13 | `0x60800000` | `0x60C00000` | 4.0 MB | 0x0 | PSP firmware region |
| 24 | `0x62A80000` | `0x62E80000` | 4.0 MB | 0x0 | Near PSP shared mem |

TMR permissions control PSP-side access, not CPU access. TMR #1 (perm 0x7) is cache-coherent since page tables are set up cooperatively by HV/PSP. Perm 0x0-0x3 regions return stale CPU cache (PSP writes via DMA without cache invalidation).

- [`tmr/`](tmr/) — TMR1 memory map, PSP firmware disassembly, event logs

### PSP Page Tables (TMR #1)

Sparse page table pool at 256KB alignment. Four distinct table types discovered:

| Table PA | Entry Type | Maps To | Flags | Description |
|----------|-----------|---------|-------|-------------|
| `0x0C940000` | 2MB large pages | PA `0x800000000`+ | 0x1E3 | GPU GDDR6 mapping |
| `0x0C950000` | 4KB pages | PA `0x06600000` | 0x0101 | PSP firmware data (NX) |
| `0x0D000000` | 4KB pages | PA `0x4E2F0000` | 0x0405 | IO/agent space |
| `0x0D800000` | 4KB pages | PA `0x03BE/0x0387/0x437E` | 0x0447 | PSP runtime buffers |

### PSP Firmware Disassembly

PSP Cortex-A5 (Thumb-2) firmware extracted from TMR #1:
- **Main region**: PA `0x0CA64000`-`0x0CA98000` — 208 KB, 97 functions, 46 SVC calls, 297 coprocessor ops
- **Scattered regions**: 20 fragments, 608 KB, 96 SVC calls
- [`tmr/tmr1-psp-disasm-main.txt`](tmr/tmr1-psp-disasm-main.txt)
- [`tmr/tmr1-psp-disasm-scattered.txt`](tmr/tmr1-psp-disasm-scattered.txt)

---

## ICC (Inter-Chip Communication) — Belize Southbridge

The PS5's Belize southbridge (CXD90061GG) contains a Cortex-M0+ microcontroller that handles system management, NVS storage, sensor monitoring, and power management. It communicates with the host CPU via the ICC protocol over PCI.

### Key Findings

- **PCI Topology**: Bridge `00:01.1`, Sony device `0x9107`
- **BAR Layout**: BAR0=16KB registers, BAR2=2MB MMIO/doorbell, BAR4=SPM mailbox
- **ICC Message Format**: 32-byte messages — magic `0x42`, major/minor command codes, cookie, length, XOR checksum, payload
- **ICC Doorbell**: BAR2+0x108004 (discovered by disassembling kernel ICC send)
- **Complete command map** with working commands, auth-required commands (error 0x04), and crash-causing commands documented
- [`icc/ICC_PROTOCOL.md`](icc/ICC_PROTOCOL.md)

### Belize M0+ Firmware

Complete reverse engineering of the ~14KB Cortex-M0+ boot firmware:
- 2KB SRAM, flash at `0x00000000`, mailbox controller at `0x40005000`
- 21+ mailbox controller registers mapped
- 36-state primary state machine, 30+ secondary command handlers
- 84-state channel management engine
- 62 functions inventoried
- [`icc/MAILBOX_COMMANDS.md`](icc/MAILBOX_COMMANDS.md)

### ICC Authentication

- **Auth flag** at SRAM `0x200000F7` (bit-band alias `0x22001EE0`) controls all ICC command access
- Only 2 write sites in entire M0+ firmware (function `0x3530`)
- Auth flag is initialized externally by the PSP, not by M0+ itself
- State `0x11` clears the flag (logout/reset)
- NVS accessible via `/dev/iccnvs*` kernel device nodes, bypassing auth
- 30+ confirmed dead ends for host-side auth bypass documented
- [`icc/ICC_AUTH_ANALYSIS.md`](icc/ICC_AUTH_ANALYSIS.md)

---

## Hypervisor — HyLonome (FW 6.02)

Sony's PS5 hypervisor ("HyLonome") uses AMD SVM to virtualize the kernel ("GameOS"). Binary: 480KB at PA `0x62800000`-`0x62878000`, header format PHBS.

### Architecture

- **218 functions** in code section
- **5 VMRUN sites** — 2 full register save/restore + 3 simpler calls
- **Two-VMRUN architecture**: Outer VMRUN (full guest GPR save/restore) and Inner VMRUN (VMGEXIT/PSP communication only)
- **VMEXIT dispatch** via 49-entry jump table indexed by `(exit_code - 0x5E)`
- **Build system**: Jenkins at `D:/PSDEV/jenkins/workspace/ppr-hv/`
- [`hv/`](hv/) — Full disassembly analysis, architecture docs, calltrace analysis

### Reconstructed Source Tree (from debug strings)

```
ppr-hv/
├── boot/      (loader.c, boot.cpp, bsp.c, paging.c, util.c, page_pool.c)
├── src/
│   ├── svm/   (vmcb.cpp, iommu.cpp, paging.cpp)
│   ├── emul/  (msr.cpp)
│   ├── gameos/ (gameos.cpp, msr.cpp)
│   ├── ivm/   (ivm.cpp, msr.cpp, ivm_buffer.cpp)
│   ├── drivers/ (apic.cpp, fcram.cpp, pci.cpp, psp.cpp)
│   └── sys/   (main.cpp, cpu.cpp, lock.cpp, page_pool.cpp, debug_fs.cpp, vm.cpp, io.cpp)
```

### VMCB Configuration

| Field | Value | Meaning |
|-------|-------|---------|
| misc1 | `0xdc480026` | NMI, SMI, RSM, INVD, INVLPGA, IOIO_PROT, MSR_PROT intercepted |
| misc2 | `0x0000417f` | VMRUN, VMMCALL, VMLOAD, VMSAVE, STGI, CLGI, SKINIT, ICEBP, RDPRU intercepted |
| except_bmp | `0x40000000` | Only #SX (bit 30) intercepted |
| VMCB base PA | `0x62a57000` | Stride 0x2000, 16 cores |

CPUID (bit 18) NOT intercepted by default. HLT (bit 24) also NOT intercepted.

### Hypercall API (23 HCs: 0x04-0x1A)

| HC# | Purpose | Notes |
|-----|---------|-------|
| 0x04/0x05 | CPUID intercept ON/OFF | Toggle CPUID filtering |
| 0x06-0x0C | IOMMU operations | Buffer setup, DTE read, enable, PASID bind/unbind, cmd check, event log |
| 0x0D | Enumerate | 16-entry query |
| 0x0F | Page fault notify | Forwards guest page faults to HV with CR2 |
| 0x12/0x16 | SET/UNSET NPT TMR HOLING | NPT hole management |
| 0x14/0x15 | TMR PT restore / TMR init | TMR page table configuration |
| 0x19/0x1A | IPC + yield / All-cores op | Multi-core management |

PSP block flag at `VMCB+0x4CB` — when set by the PSP, all VMMCALLs are killed with `#UD` injection.

- [`hv/HYPERCALL_API.md`](hv/HYPERCALL_API.md)
- [`hv/HV_IOMMU_DRIVER.md`](hv/HV_IOMMU_DRIVER.md)

### NPT W^X Enforcement

The HV enforces Write XOR Execute at 4KB granularity via Nested Page Tables:
- Guest text: RX (no write)
- Guest data: RW (no execute)
- 3 RWX gaps in low physical memory
- Bit 58 set on text entries (Sony-custom, unknown purpose)
- NPT upper levels (PML4/PDPT/PD) hidden from guest DMAP
- [`hv/NPT_PERMISSIONS.md`](hv/NPT_PERMISSIONS.md)
- [`hv/npt-wx-analysis.md`](hv/npt-wx-analysis.md)

### Stealth Hypervisor

| Check | Result |
|-------|--------|
| CPUID.1 ECX.31 (HV bit) | CLEAR — guest sees no hypervisor |
| CPUID.40000000 | No HV signature |
| SVM capabilities (0x8000000A) | Fully visible |
| SME/SEV (0x8000001F) | SME, SEV, SEV-ES visible |

### PSP Shared Memory Pages

| Page | PA | Contents |
|------|-------|---------|
| A | `0x62A20000` | Reserved for P2C data payloads |
| B | `0x62A21000` | TEST_MESSAGE echo (data=`0x12345678`) |
| C | `0x62A22000` | HPSM mailbox: magic, ring config, TMR table, heartbeat |
| D | `0x62A23000` | Last C2P command: VERIFY_HV_INTEGRITY payload |
| E | `0x62A24000` | Permission bitmap 1: 6/512 bits denied |
| F | `0x62A25000` | Permission bitmap 2: 11/512 bits denied |

---

## Diagrams

| Diagram | Description |
|---------|-------------|
| [`psp-command-protocol.svg`](diagrams/psp-command-protocol.svg) | PSP C2P command opcodes and MMIO doorbell protocol |
| [`psp-memory-map.svg`](diagrams/psp-memory-map.svg) | PSP physical address space layout |
| [`psp-shared-memory-map.svg`](diagrams/psp-shared-memory-map.svg) | PSP shared memory pages and heartbeat discovery |
| [`hv-hypercall-map.svg`](diagrams/hv-hypercall-map.svg) | Hypercall architecture and dispatch flow |
| [`hv-vmmcall-dispatch.svg`](diagrams/hv-vmmcall-dispatch.svg) | VMMCALL handler chain and PSP block flag |
| [`npt-wx-map.svg`](diagrams/npt-wx-map.svg) | NPT permission visualization |

---

## Security Architecture Summary

| Layer | Mechanism | Purpose |
|-------|-----------|---------|
| NPT | W^X page permissions (4KB) | Code integrity, data isolation |
| VMMCALL | 23-HC hypercall API | Guest requests memory changes through HV |
| MSRPM | MSR interception bitmap | TSC, EFER, microcode load, sensitive MSRs |
| IOPM | I/O port interception | Device access control (~17% of ports intercepted) |
| PSP | Hardware monitoring | 60 Hz heartbeat, MSRPM integrity, VMMCALL/VMRUN monitoring |
| SME | AMD Secure Memory Encryption | VMCB state save + NPT entries encrypted |
| Stealth | Hidden ECX.31 | Guest doesn't know HV exists |

---

## CPU & Microcode

| Property | Value |
|----------|-------|
| CPU | Zen 2 "Oberon" — Family 17h Model 48h Stepping 0 |
| CPUID | `0840F080` (unique to PS5, no public microcode exists) |
| Brand | `100-000000891` (Sony OPN) |
| Microcode revision | `0x08408003` (Sony custom) |
| VM_CR | `0x0A` — SVM_LOCK=YES, SVM_DIS=NO |

### EntrySign (CVE-2024-56161) Applicability

PS5 Zen 2 is confirmed vulnerable to EntrySign's cryptographic bypass. A validly signed NOP patch was crafted and verified. However, the PSP's real-time MSRPM integrity monitoring prevents delivery of custom microcode from any x86 context — the microcode load path (MSR `0xC0010020`) is explicitly hardened beyond standard SVM intercept mechanisms.

---

## Hardware

- PS5 (disc edition), FW 6.02
- 16-core AMD Zen 2 (Oberon)
- Belize southbridge (CXD90061GG) — Cortex-M0+

## Contributors

- **[mastersword64](https://github.com/mastersword64)** — Primary researcher, reverse engineering, firmware analysis
- **Claude** (Anthropic) — Research assistance, documentation, analysis

## License

MIT — See [LICENSE](LICENSE)
