# PS5 PSP Architecture — HV Driver & Shared Memory Analysis

**Firmware:** 6.02
**Source:** Reverse engineering of HV binary (HyLonome) PSP driver code

Extracted from comprehensive HV disassembly analysis. Documents the PSP (Platform Security Processor)
driver functions, communication protocol, shared memory layout, TMR (Trusted Memory Region) contents,
and heartbeat monitoring system.

---

## HV Source Structure (PSP-related files)

Debug strings in the HV binary reveal the following PSP-related source files:

| Address | Filename |
|---------|----------|
| `0x62858704` | `D:/PSDEV/jenkins/workspace/ppr-hv/src/drivers/psp.cpp` |
| `0x62858784` | `D:/PSDEV/jenkins/workspace/ppr-hv/src/drivers/psp.cpp` |
| `0x6285647c` | `D:/PSDEV/jenkins/workspace/ppr-hv/src/sys/files/encryption_key.cpp` |
| `0x6285694c` | `D:/PSDEV/jenkins/workspace/ppr-hv/src/sys/files/ivm_buffer.cpp` |
| `0x62857ecc` | `D:/PSDEV/jenkins/workspace/ppr-hv/src/sys/files/ivm_history.cpp` |
| `0x6285856c` | `D:/PSDEV/jenkins/workspace/ppr-hv/src/drivers/fcram.cpp` |

The HV is built from `D:/PSDEV/jenkins/workspace/ppr-hv/` — Sony's internal build path.

---

## PSP Driver Functions (psp.cpp)

The PSP driver communicates with the AMD Platform Security Processor via MMIO doorbell registers at `PSP_MMIO_BASE + 0x10000`. Exhaustive scan found exactly 4 C2P (CPU→PSP) command opcodes.

### psp_send_command (`0x6283AD80`)

Core PSP communication function. Calling convention: `psp_send_command(opcode, data_ptr, data_size)`.

Protocol:
1. Writes scratch buffer PA to `MMIO+0x10540` (low 32b) and `MMIO+0x10544` (high 32b)
2. Reads doorbell at `MMIO+0x1053C`, masks with `0x7F00FFFF` (clears bits 16-23 and bit 31)
3. ORs opcode shifted left by 16 into bits 23:16
4. Writes doorbell — triggers PSP processing
5. Polls doorbell bit 31 until PSP sets completion flag

Only 2 `shl edx, 0x10` patterns in the entire binary — one inside this function (0x6283AE2D), one in the TEST_MESSAGE direct doorbell (0x6283AADD).

### C2P Command Opcodes

| Opcode | Name | Size | Call Site | Caller Function |
|--------|------|------|-----------|-----------------|
| `0x00` | MAP_SHARED_MEMORY | 32 | `0x6283AC0A` | hpsm_init (`0x6283AB5E`) |
| `0x20` | VERIFY_HV_INTEGRITY | 16 | `0x62844A0F` | psp_verify_hv (`0x628449A0`) |
| `0x21` | IVM_CRASH_DUMP | 152 | `0x6283FBE5` | ivm_crash_send (`0x6283FA50`) |
| `0xFF` | TEST_MESSAGE | 12 | `0x6283AADD` | psp_init (`0x6283A970`, direct doorbell) |

### PSP Driver Function Map

| VA | Description | Evidence |
|----|-------------|----------|
| `0x6283A670` | PCI device scanner — enumerates bus for PSP (vendor 0x1022 AMD, device 0x13E0) | PCI config space reads |
| `0x6283A7E0` | PCI BAR lookup — finds PSP MMIO BAR | Logs "PSP BAR is not locked", "PSP BAR seems legit: 0x%lx" |
| `0x6283A840` | BAR configuration — enables and validates PSP MMIO BAR | memmap_mmio log from psp.cpp |
| `0x6283A970` | PSP init — allocates scratch pages, sends TEST_MESSAGE (0xFF) | Logs "PSP at %p is ready" |
| `0x6283AB5E` | HPSM init — writes "HPSM" magic, allocates Pages C/D, sends MAP_SHARED_MEM (0x00) | Logs "PSP shared mem: addr=%p, mtxId=0x%x" |
| `0x6283AD80` | psp_send_command(opcode, data_ptr, data_size) — MMIO doorbell protocol | Logs "PSP comm: scratch=%p, ret=0x%x, status=0x%x" |
| `0x6283FA50` | IVM crash dump sender — sends opcode 0x21 with 152 bytes | Logs "Writing IVM crash dump..." |
| `0x6283FD90` | psp_set_active — configures per-guest PSP monitoring state | Called after VERIFY succeeds with edi=1 |
| `0x628449A0` | PSP verify HV — sends VERIFY_HV_INTEGRITY (0x20) with PA 0x62800088 | Logs "mailbox returned %d" on failure |

### HPSM Mailbox Structure (Page C)

Init loop at `0x6283AC77` iterates 64 TMR (Trusted Memory Region) entries:
- Offset +0x290, stride 0x18, max 64 entries (`cmp $0x40,%r12` at 0x3ACB7)
- Format string: `TMR #%02d perm 0x%x: [%p, %p)` (at rodata 0x4B3E8)
- Each entry: `[+0x00] region_PA (qword)`, `[+0x08] region_end (qword)`, `[+0x10] flags`
- 16-bit permission flags at Page C +0x08, indexed by entry number (`movzwl 0x8(%rax,%r12,2),%r10d`)
- Skips entries where region_PA == 0 (`test %r8,%r8; je`)

Header at +0x40 (`0x0006000200010000`): ring buffer config — total=6 slots (3 C2P + 3 P2C), active=2, head=1.

### Live TMR Dump (via gascan)

Read from PA 0x62A22290, entry layout: `[+0x00] start_PA`, `[+0x08] size`, `[+0x10] flags` (each qword). Permission flags in separate 16-bit array at Page C +0x08.

8 active entries out of 64 slots:

| # | Start PA | Size | End PA | Flags | Perm | Notes |
|---|----------|------|--------|-------|------|-------|
| 01 | 0x0C930000 | 0x020A0000 | 0x0E9D0000 | 0 | 0x7 | PSP code/data (RWX) |
| 06 | 0x0EC00000 | 0x02010000 | 0x10C10000 | 1 | 0x3 | PSP scratch (RW) |
| 07 | 0x05500000 | 0x00C70000 | 0x06170000 | 0 | 0x1 | Read-only data |
| 10 | 0x7F990000 | 0x00010000 | 0x7F9A0000 | 1 | 0x3 | High MMIO (RW) |
| 11 | 0x64000000 | 0x00800000 | 0x64800000 | 1 | 0x0 | Above PSP MMIO |
| 12 | 0x60000000 | 0x005F0000 | 0x605F0000 | 1 | 0x0 | PSP firmware |
| 13 | 0x60800000 | 0x00400000 | 0x60C00000 | 0 | 0x0 | PSP firmware |
| 24 | 0x62A80000 | 0x00400000 | 0x62E80000 | 0 | 0x0 | Near shared mem |

Empty slots (0, 5, 9) have field_2=3 (available marker). Slots 14-63 are zeroed (unused).

HV binary [0x62800000, 0x62878000) is NOT in any TMR — protected by VERIFY_HV_INTEGRITY (opcode 0x20) instead. PSP MMIO at PA 0x638A2000 sits between TMR #13 (ends 0x60C00000) and #11 (starts 0x64000000) — hardware-enforced protection, instant system reset on CPU read.

Page C header dump (first 10 qwords at PA 0x62A22000):
```
+0x00: 000000004d535048  HPSM magic
+0x08: 0000000000070000  perm array [0]=0x0000, [1]=0x0007...
+0x10: 0001000300000000  perm array [6]=0x0003, [7]=0x0001
+0x18: 0000000300000000  perm array [10]=0x0003
+0x20: 0000000000000000
+0x28: 0001000000000000  perm array [19]=0x0001
+0x30: 0000000100000001  perm array [20]=0x0001, [22]=0x0001
+0x38: 0000000000000000
+0x40: 0006000200010000  ring: total=6, active=2, head=1
+0x48: 0000000000010000
```

### PSP Shared Memory Survey (Live)

All 6 PSP shared pages (A–F) surveyed via `gascan` through guest DMAP:

| Page | PA | Size | Contents |
|------|-------|------|---------|
| A | `0x62A20000` | 4KB | All zeros — reserved P2C data buffer (unused during idle) |
| B | `0x62A21000` | 4KB | TEST_MESSAGE (opcode 0xFF) echo data: `+0x00`=0x0C (size=12), `+0x08`=0x12345678 |
| C | `0x62A22000` | 4KB | HPSM mailbox: header, ring config, memory layout, TMR table, heartbeat counters |
| D | `0x62A23000` | 4KB | C2P command data: last cmd VERIFY_HV_INTEGRITY payload |
| E | `0x62A24000` | 4KB | Permission bitmap 1 (physical page access control) |
| F | `0x62A25000` | 4KB | Permission bitmap 2 (physical page access control) |

Page D residue from last C2P command:
```
+0x00: 0000000000000010  data_size = 16 bytes (matches VERIFY_HV_INTEGRITY)
+0x08: 0000000062800088  HV ELF header PA
+0x10: 0000000000001000  size = 0x1000 (4KB)
+0x18: aaaaaaaa00000002  MAP_SHARED_MEMORY sentinel + count
```

Page E/F permission bitmaps (first 64 bytes of each 4KB page):
- Page E: 6 bits denied / 512 total — denied at bits 32, 466-469, 508
- Page F: 11 bits denied / 512 total — denied at bits 52, 58, 170 + alternating 0xAAAA pattern at +0x18 (bits 200-222 even)
- 17 total restrictions in first 128 bytes across both pages; remaining 7936 bytes not yet surveyed

### PSP Heartbeat Counters (Live Discovery)

At Page C offset +0x888 (past the TMR table), 14 live counters increment at exactly **60.1 Hz**:

```
Snapshot 1 → 2 → 3 (3 seconds apart):
  Ch  Snap1   Snap2   Snap3   delta   Hz
   0  0xC1F9  0xC2AC  0xC361   ~180   60.0
   1  0xC208  0xC2BD  0xC371   ~181   60.2
   2  0xC1FB  0xC2AF  0xC364   ~180   60.2
   3  0xC202  0xC2B7  0xC36B   ~181   60.2
   4  0xC1FD  0xC2B2  0xC367   ~181   60.3
   5  0xC1F4  0xC2A8  0xC35C   ~180   60.0
   6  0xC1FC  0xC2B0  0xC365   ~180   60.2
   7  0xC1FA  0xC2AF  0xC362   ~181   60.0
   8  0xC1FB  0xC2AF  0xC363   ~180   60.0
   9  0xC205  0xC2B9  0xC36E   ~180   60.2
  10  0xC1FF  0xC2B3  0xC367   ~180   60.0
  11  0xC1FC  0xC2B0  0xC365   ~180   60.2
  12  0xC1FD  0xC2B2  0xC366   ~181   60.2
  13  0xC1F6  0xC2AA  0xC35E   ~180   60.0
```

14 counters as 32-bit pairs within 7 qwords at +0x888–+0x8BF. All channels synchronized within ±10 ticks. 14 channels likely maps to per-core pairs for 7 of 8 Zen 2 cores (8th core may be PSP-reserved or uses separate monitoring).

This is the PSP's core liveness monitor — if any counter stops incrementing, the PSP would detect a hung or compromised core and trigger a security response.

### P2C Ring Monitoring (Live)

Monitored all P2C-relevant areas for 90 seconds (10 snapshots, 5s apart):
- Ring config at +0x40: **no changes** (head=1, active=2 throughout)
- P2C ring slots (indices 3-5): **all zeros** throughout
- Page A (potential P2C data): **all zeros** throughout
- Page D (command data): **unchanged** (VERIFY_HV_INTEGRITY residue)

The PSP sends **no P2C ring messages during idle operation**. P2C communication is event-driven — triggered only by:
- Security violation detection
- Integrity check failure
- IVM crash dump requests
- Hardware error conditions

PSP monitoring model summary:
1. **Continuous (60 Hz)**: Heartbeat counters for core liveness — always active
2. **Event-driven**: P2C ring for security notifications — fires on anomalies only
3. **On-demand**: VERIFY_HV_INTEGRITY hash checks — called by HV, not periodic

Page C memory layout (between ring config and TMR table):
```
+0x138: 0000000006800000  region: 108 MB
+0x140: 0000000004400000  region: 68 MB
+0x148: 0000000200000000  boundary: 8 GB (DRAM total?)
+0x150: 0000000000400000  region: 4 MB
+0x158: 0000000000c00000  region: 12 MB
+0x170: 00000001c0000000  boundary: 7 GB
+0x178: 00000001a0000000  boundary: 6.5 GB
+0x180: 0000000160000000  boundary: 5.5 GB
+0x188: 00000000e0000000  boundary: 3.5 GB
+0x190: 0000000001000000  region: 16 MB
```

These appear to be DRAM region boundaries and sizes — possibly the PS5's GDDR6 memory map as seen by the PSP, with boundaries at 3.5/5.5/6.5/7/8 GB.

### TMR Memory Probe (Live)

Probed all 8 active TMR regions from CPU via `gascan`. TMR does NOT block CPU reads — all regions readable without crash. TMR perm bits control PSP-side access, not CPU access.

Probe results:

| TMR | PA | Size | Perm | CPU Read |
|-----|-------|------|------|----------|
| #1 | `0x0C930000` | 32.6 MB | 0x7 | **Real data** — page tables |
| #6 | `0x0EC00000` | 32.1 MB | 0x3 | Stale: `0x0040000000000000` |
| #7 | `0x05500000` | 12.4 MB | 0x1 | Stale: `0xFFFF83DF00000000` (DMAP base) |
| #10 | `0x7F990000` | 64 KB | 0x3 | Zeros |
| #11 | `0x64000000` | 8.0 MB | 0x0 | Stale: DMAP base |
| #12 | `0x60000000` | 5.9 MB | 0x0 | Stale: DMAP base |
| #13 | `0x60800000` | 4.0 MB | 0x0 | Stale: DMAP base |
| #24 | `0x62A80000` | 4.0 MB | 0x0 | **Real data** — command queue |

Cache coherency model: Perm 0x7 regions are written through the CPU (page tables set up cooperatively by HV/PSP), so CPU cache is coherent. Perm 0x0–0x3 regions are written by PSP DMA engine — CPU cache was never invalidated, so reads return pre-initialization values.

### PSP Page Table Pool (TMR #1, Live)

TMR #1 (PA 0x0C930000, 32.6 MB, perm 0x7 RWX) contains a sparse page table pool. Surveyed at 256KB intervals; ~12 data blocks found with 4 distinct table types:

**Type 1 — 2MB large pages mapping GPU GDDR6** (at PA 0x0C940000):
```
00c940000: 00000008000001e3  → PA 0x800000000, flags: Present+RW+Accessed+Dirty+2MB+Global
00c940008: 00000008002001e3  → PA 0x800200000
00c940010: 00000008004001e3  → PA 0x800400000
  ... 32 sequential entries, stride 2MB
```
Maps GPU visible memory (GDDR6 above 4GB) as supervisor R/W 2MB pages.

**Type 2 — 4KB NX pages mapping PSP firmware** (at PA 0x0C950000):
```
00c950000: 8000000006600101  → NX, PA 0x06600000, flags: Present+Global
00c950008: 8000000006601101  → NX, PA 0x06601000
00c950010: 8000000006602101  → NX, PA 0x06602000
  ... 32 sequential entries, stride 4KB
```
PSP firmware data region mapped non-executable. PA 0x06600000 falls within the PSP's own address space.

**Type 3 — User-mode IO pages** (at PA 0x0D000000):
```
00d000000: 040000004e2f0405  → PA 0x4E2F0000, flags: Present+User+bit58
00d000008: 040000004e2f1405  → PA 0x4E2F1000
  ... 24 entries then zeros
```
Maps ~96KB at PA 0x4E2F0000 as user-accessible. Bit 58 set (custom PSP flag?). Likely IO agent or system agent space.

**Type 4 — NX R/W runtime buffers** (at PA 0x0D800000):
```
00d800000: 8000000003be4467  → NX, PA 0x03BE4000, flags: Present+RW+User+Accessed+Dirty
00d800020: 8000000003878447  → NX, PA 0x03878000
00d800080: 8000000437e04467  → NX, PA 0x437E04000 (17.1 GB — deep GDDR6!)
```
Scattered PA ranges across low memory and GDDR6. Maps PSP runtime buffers with read-write access.

Additional data blocks found at PAs: 0x0C970000, 0x0CA70000, 0x0CEB0000, 0x0CF30000, 0x0CFF0000, 0x0D2B0000, 0x0D430000, 0x0D630000, 0x0D6F0000, 0x0D770000, 0x0D7F0000, 0x0D930000.

### TMR #24 Command Queue (Live)

TMR #24 (PA 0x62A80000, 4 MB, perm 0x0) contains structured command descriptors despite having perm 0x0. Located immediately after PSP shared pages (0x62A20000–0x62A26000).

32-byte descriptor structure at 0x62A80000:
```
+0x00: 8000000000000000  command header (bit 63 = valid)
+0x08: 0000000000000000
+0x10: 1000000000000006  type field = 6
+0x18: 0000000000000000
+0x20: 2000000000004000  data/index (incrementing: 0x4000, 0x4002, 0x4004, 0x2000)
+0x28: 0000000000000000
+0x30: 1000000000000006  type field = 6 (repeated)
+0x38: 0000000000000000
```

At deeper offsets (0x62B00000, 0x62C00000), simpler pattern:
```
+0x00: 0000000000000001  valid flag
+0x08: 0000000000000000
+0x10: 1000000000000000  type marker
+0x18: 0000000000000000
```

Likely IOMMU command buffer entries or PSP↔northbridge queue. The incrementing index field and consistent type=6 suggest a ring buffer of hardware commands.

### PSP OOB / Bounds Checking Analysis (Live — v0.12.24)

Added `gaswrite <pa> <value>` command to test PSP input validation on shared memory structures.

**Ring Head OOB (Page C +0x40)**

Ring config is `{head=1, active=2, total=6}` as 16-bit LE fields in one qword:
```
062a22040: 0006000200010000  →  total=6, active=2, head=1, reserved=0
```

Wrote head=7 (one past total):
```
gaswrite 0x62A22040 0006000200070000  →  OK
PSP heartbeat before: 0x498E  →  after (1s): 0x49CD  →  still ticking
Ring readback: head=7 persisted, PSP did NOT sanitize
Active did NOT advance: ring is doorbell-driven, not polled
```

Also tested: ring flag at +0x48 (changed 0x10000 → 0x20000), accepted without reaction.

**OOB Slot Overlap**

If PSP indexed slot 6 (OOB) at stride 0x40: `+0x100 + 6*0x40 = +0x280`. This area overlaps the TMR table:
```
062a22280: 0000000000000000 0000000000000000
062a22290: 0000000000000000 0000000000000000
062a222a0: 0000000000000003 0000000011de0000  ← TMR entry data!
062a222b0: 00000000020a0000 0000000000000000
```

The PSP would interpret TMR metadata as a command slot header — classic type confusion.

**Page D Command Buffer**

Boot-time residue from VERIFY_HV_INTEGRITY:
```
062a23000: 0000000000000010  →  data_size = 16 bytes
062a23008: 0000000062800088  →  data_ptr → HV ELF header (PA 0x62800088)
062a23010: 0000000000001000  →  buffer_capacity = 4KB
062a23018: aaaaaaaa00000002  →  completion marker
```

No periodic re-reads observed (monitored 15 seconds). The HV sends commands only during boot.

**TMR #1 Page Table Write Test**

Wrote to unused page in PSP page table pool:
```
gaswrite 0x0C960000 CAFEBABE12345678  →  verify: OK
PSP heartbeat: 0x8A08 → 0x8A0E  →  no crash, no detection
Restored to zero: OK
```

PSP page tables are fully CPU-writable without integrity detection. Combined with page table root derivation from known mappings, this enables PSP virtual memory remapping from the CPU.

**Page Table Entry Write Test (v0.12.24)**

Wrote 6 valid page table entries into unused TMR #1 page at PA 0x0C960000:

```
gaswrite 0x0C960000 0000000062A22063  →  x86 IOMMU PTE: PA 0x62A22000 (Page C), Present+RW+Accessed+Dirty
gaswrite 0x0C960008 0000000062A22727  →  ARM64 L3 page: PA 0x62A22000, AF=1, SH=Inner, AP=RW, NS=1
gaswrite 0x0C960010 0000000062A23063  →  x86 PTE: Page D (0x62A23000)
gaswrite 0x0C960018 0000000062A24063  →  x86 PTE: Page E (0x62A24000)
gaswrite 0x0C960020 0000000062A25063  →  x86 PTE: Page F (0x62A25000)
gaswrite 0x0C960028 0000000062A26063  →  x86 PTE: perm bitmap (0x62A26000)
```

Readback confirmed all 6 entries:
```
00c960000: 0000000062a22063 0000000062a22727
00c960010: 0000000062a23063 0000000062a24063
00c960020: 0000000062a25063 0000000062a26063
```

PSP heartbeat before/after: 0x10596 → still ticking. **Zero detection, zero integrity check.**
Entries cleaned up (zeroed) after test. The PSP does not monitor its page table pool for unauthorized writes.

**TMR #1 Firmware Discovery**

Wide scan of TMR #1 (32.6 MB) at 256KB intervals found non-zero data at 8 regions:

| PA | Content | Type |
|----|---------|------|
| 0x0CA70000 | `0xffffffff8ca6ffe0` | Stale kernel VAs (CPU cache) |
| 0x0CA83000-0x0CA86000 | `0xc413ec11ccc3ec10...` | **ARM64 (AArch64) code** — PSP firmware! |
| 0x0D030000 | `0x1a9c0022cd8131e7` | ARM64 instructions |
| 0x0D6F0000 | `0xffffffff8d6efdf8` | Stale kernel VAs |
| 0x0E370000 | `0x0000000080000015` (repeating, stride 0x20) | PSP descriptor table (incrementing sequence IDs: 0xDA45...) |
| 0x0E3B0000 | `0x826efe526d7fc502` | Encrypted/random data |
| 0x0E3F0000 | ASCII strings | **SceShellCore debug log** (FMEM process memory table) |
| 0x0E4F0000 | `0x000000fa0000000a` | Allocation table (PAs in 0x3D510000 range) |

**ARM64 Code Confirmation (0x0CA83000)**

The PSP is ARM Cortex-A based. Decoded instruction patterns at 0x0CA86000: `0x90000000` = ADRP x0, 0 (page-relative address); `0x950ffffa` = BL -0x18 (branch with link). TMR #1 contains live PSP firmware code and data, not just page tables.

**SceShellCore Process Memory Table (0x0E3F0000)**

Decoded ASCII from PSP-accessible TMR memory — full FMEM (free memory) report for all running PS5 system processes:

```
[SceShellCore] FMEM  10.3/  46.3 NPXS40142 SceGameLiveStreaming
[SceShellCore] FMEM  39.0/ 109.5 NPXS40109 ScePartyDaemon
[SceShellCore] FMEM   6.2/  43.9 NPXS40039 SceMediaCoreServer
[SceShellCore] FMEM   6.9/  34.1 NPXS40153 ScePsNowClientDaemon
[SceShellCore] FMEM   3.9/  20.0 NPXS40112 SceSpZeroConf
[SceShellCore] FMEM   3.4/  19.8 NPXS40101 SceSocialScreenMgr
[SceShellCore] FMEM  19.0/  83.8 NPXS40094 SceVoiceAndAgent
[SceShellCore] FMEM   6.0/  30.9 NPXS40028 SceRedisServer
[SceShellCore] FMEM  80.8/ 220.4 NPXS40000 SceJSCd
[SceShellCore] FMEM  10.8/  45.6 NPXS40085 SceSystemLogger2
[SceShellCore] FMEM   3.8/  24.7 NPXS40173 SceVrTrackerDaemon
[SceShellCore] FMEM   2.3/  13.1 NPXS45093 fs_cleaner.elf
[SceShellCore] FMEM  15.3/ 171.4 NPXS40109 webrtc_daemon.self
[SceShellCore] FMEM  20.4/ 487.2 NPXS40039 SceVideoCore2K
[SceShellCore] FMEM 151.9/ 228.6 NPXS40087 SceNKUIProcess
[SceShellCore] FMEM  58.7/ 134.6 NPXS40087 SceNKNetworkProcess
[SceShellCore] FMEM   8.5/  28.5 pldmgr.elf
```

FMEM format: `used_MB / total_MB NPXS_ID process_name`. Shows all 17 running daemons including pldmgr.elf (our payload loader, 8.5/28.5 MB).

**TMR #1 Full Firmware Dump (v0.12.24)**

Scanned entire TMR #1 (32.6 MB, PA 0x0C930000-0x0EB30000) at 16KB intervals. Found **306 non-zero pages** in 55 regions. Data categories:

| Category | Regions | Description |
|----------|---------|-------------|
| ARM64 firmware code | 0x0CA64000-0x0CA98000 (208KB), 0x0CB-0x0D3 (scattered) | PSP (Cortex-A) instructions — ADRP, BL, STR patterns |
| Stale kernel VAs | 0x0CA6C000, 0x0CD9C000, 0x0D450000, etc. | CPU cache: `0xffffffff8...` kernel addresses, DMAP pointers |
| PSP event log | 0x0E33C000-0x0E37C000 (256KB) | 32-byte entries: type 0x80000023, monotonic seq (0x16045+), timestamps |
| Encrypted firmware | 0x0E960000-0x0EB30000 (1.8MB) | Repeating 192KB blocks, likely encrypted PSP code or key schedule |
| SCEEVENT system log | 0x0DD40000-0x0DD50000 | Persistent shutdown/crash/suspend history (1318 entries, Nov 15 — Dec 11) |
| SceShellUI debug log | 0x0E3B8000-0x0E410000 (~350KB) | 3817 lines of live boot/runtime log |
| SceShellCore FMEM | 0x0E3F0000 | Process memory table (17 daemons) |
| Allocation tables | 0x0E4C8000-0x0E540000 | Structured entries with GDDR6 PAs (0x3D510000 range) |

**SCEEVENT Log** (PA 0x0DD40000, header "SONY COMPUTER ENTERTAINMENT INC.SCEEVENTHBB"):

Persistent system event log with Unix timestamps:
- 934 END NORMAL SHUTDOWN events
- 177 KERNEL CRASH events (from our research sessions!)
- 113 END SYSTEM SUSPEND / 95 BEGIN SYSTEM RESUME
- Spans Nov 15 — Dec 11, 2026

**SceShellUI Debug Log** (PA 0x0E3B8000, 3817 lines):

Boot/runtime trace showing PS5 internal architecture:
- **React Native PlayStation (RNPS)** framework: bundle decryption with cert verification (4ms), TwinTurbo JS pool management
- **App codenames**: NPXS40009="millennium-falcon" (login), NPXS40033="rnps-game-hub", NPXS40036="rnps-action-cards"
- **Process spawning**: NKUIProcess (pid 0x4B), NKNetworkProcess (pid 0x4C), NKWebProcess (pid 0x4D) under NPXS40087
- **Kernel exploit trace**: `[kexp] payload_args { master_pipe: [10,11] victim_pipe: [12,13] allproc: 0xffffffff8de79d20 elfldr { ptr: 0x20160c000 size: 0x604f0 } }`
- **PSVR updater**, voice agent (VnaUI, language=Japanese), UIConsole debug commands

Raw data files: [`docs/tmr1-debug-log.txt`](docs/tmr1-debug-log.txt), [`docs/tmr1-event-log.txt`](docs/tmr1-event-log.txt), [`docs/tmr1-memory-map.txt`](docs/tmr1-memory-map.txt)

**PSP Driver Area (HV BSS, via hvscan)**

Read at ELF VA 0x62A241A0 (13 qwords, ASLR-adjusted):
```
+0x00: DMAP → PA 0x62A26000  (perm bitmap page — bits 0,1 cleared in first dword)
+0x08: 0                      (unused)
+0x10: DMAP → PA 0x62A29000  (perm bitmap — all 0xFF, fully permissive)
+0x18: HV VA 0x62823C38       (callback 1 — in ELF data section, NOT code!)
+0x20: 1                      (PSP active flag)
+0x28: DMAP → PA 0x62A22000  (Page C, HPSM mailbox)
+0x30: DMAP → PA 0x62A23000  (Page D, command data)
+0x38: 0x0000000200000000    (config/capability)
+0x40: PA 0x638A2000          (PSP MMIO base — CPU-read crashes!)
+0x48: 0x4000                 (MMIO size = 16KB)
+0x50: HV DMAP base           (this boot: 0x476a3a600000)
+0x58: HV VA 0x6281ABE0       (callback 2 — also data section)
+0x60: DMAP → PA 0x62A2C000  (perm bitmap page — all 0xFF)
```

Both callbacks at ELF VAs `0x62823C38` and `0x6281ABE0` are in the HV data section (below code at 0x62831000). Reading these VAs via hvscan crashed the PS5 — the data section appears to have restricted guest access despite being in the HV's address space.


## PSP Firmware Disassembly (TMR #1 — Cortex-A5 Thumb-2)

The PSP firmware in TMR #1 was identified as ARM Cortex-A5 (ARMv7-A) Thumb-2 code, NOT
AArch64 as initially assumed. The AMD PSP in Zen 2 (Oberon) uses a Cortex-A5 core.

Disassembly was performed with capstone 5.0.9 in Thumb mode, which achieved 97% decode
rate vs 48% for AArch64 mode.

### Architecture Evidence

| Test | AArch64 | ARM32 | Thumb-2 |
|------|---------|-------|---------|
| Decode rate | 48% | 84% | **97%** |
| Branch insns | 266 | 79 | **97** |
| Load/Store | 159 | 1380 | **2895** |
| Arithmetic | 60 | 0 | **508** |
| Functions | — | — | **97** |
| SVCs | — | — | **142** |
| Coproc access | — | — | **310** |

### Entropy Analysis (Main 208KB Region)

No pages had entropy > 7.5 (encrypted) — all data is plaintext/code:

| PA Range | Entropy | Classification |
|----------|---------|----------------|
| 0x0CA64000 | 4.06 | Code-like |
| 0x0CA68000-0x0CA70000 | 3.17-3.34 | Low entropy (data/tables) |
| 0x0CA74000 | 6.46 | Mixed data |
| 0x0CA78000-0x0CA90000 | 2.93-5.71 | Code + sparse data |
| 0x0CA8C000-0x0CA94000 | 1.95-2.05 | Low entropy (mostly zeros) |

### Main Region Summary (208 KB)

- **79,794 instructions** across 47 pages
- **97 functions** (detected by `push {.., lr}` prologue)
- **46 SVC system calls** with numbers: 0x24, 0x27, 0x2D, 0x30, 0x3F, 0x40, 0x52, 0x58, 0x5D, 0x6F, 0x88, 0x91, 0xB2, 0xBD, 0xCB, 0xD3, 0xE5, 0xEA
- **297 coprocessor accesses** (MRC/MCR to p15 System Control, p12, p13, p6, p5, p3)
- **234 BL/BLX calls** to 230 unique targets

### Scattered Regions Summary (608 KB, 20 fragments)

- **229,603 instructions** across 116 pages
- **96 SVC calls** including SVC #0 (reset/halt), #0x40, #0x80, #0xC0
- **13 coprocessor accesses**
- **23 BL/BLX calls**

### Key Coprocessor Access Patterns

ARM p15 (System Control Coprocessor) sequences suggest MMU/cache management:
```
  0x0ca65158: mrc2  p15, #3, r7, c6, c15, #7   ; read implementation-specific reg
  0x0ca65218: mrc2  p15, #3, r7, c4, c15, #7
  0x0ca65278: mrc2  p15, #3, r7, c3, c15, #7
  0x0ca65328: mrc2  p15, #3, r7, c2, c15, #7   ; TTBR region
  0x0ca65498: mrc2  p15, #3, r7, c1, c15, #7   ; SCTLR region
  0x0ca654f8: mrc2  p15, #3, r7, c0, c15, #7   ; MIDR region
```

### Output Files

| File | Size | Description |
|------|------|-------------|
| `tmr1-psp-disasm-main.txt` | 80K lines | Main region (97 funcs, 46 SVCs) |
| `tmr1-psp-disasm-scattered.txt` | 230K lines | 20 scattered fragments (96 SVCs) |


## PSP Encrypted Firmware Container (TMR #1 — PA 0x0E960000)

The 1.8MB block at PA 0x0E960000-0x0EB30000 is a **multi-slot encrypted firmware container**
holding 12 encrypted copies of PSP firmware, one per hardware/security slot.

### Container Layout

```
Offset    PA          Size    Description
─────────────────────────────────────────────────────────
0x000000  0x0E960000  64 KB   Preamble (unique encrypted data)
0x010000  0x0E970000  192 KB  Slot 0
0x040000  0x0E9A0000  128 KB  Slot 1
0x060000  0x0E9C0000  128 KB  Slot 2
0x080000  0x0E9E0000  192 KB  Slot 3
0x0B0000  0x0EA10000  192 KB  Slot 4
0x0E0000  0x0EA40000  192 KB  Slot 5
0x110000  0x0EA70000   64 KB  Slot 6
0x120000  0x0EA80000  192 KB  Slot 7
0x150000  0x0EAB0000  128 KB  Slot 8
0x170000  0x0EAD0000  192 KB  Slot 9
0x1A0000  0x0EB00000   64 KB  Slot 10
0x1B0000  0x0EB10000  128 KB  Slot 11
```

### Crypto Properties

- **Entropy**: 7.95-7.97 per 4KB page (near-perfect randomness = strong cipher, likely AES)
- **Signature**: `0x5611d9c3255316cd` appears 12× — once per slot at offset 0x0000
- **Shared header**: 10,272 bytes (0x2820) identical across ALL 12 slots (100% byte match)
- **Per-slot IV/nonce**: 32 bytes unique to each slot at payload offsets +0x2820, +0x7320, +0x7920, +0xA720
- **Sub-block structure**: Each slot contains multiple sub-blocks, each with:
  - 32 bytes UNIQUE (per-slot IV/nonce)
  - 160 bytes SHARED (identical ciphertext across all slots)
  - Variable-length SHARED encrypted body

### Sub-block Pattern (typical slot)

```
+0x0000  10,272 bytes  SHARED header (magic + encrypted key/cert chain)
+0x2820     32 bytes  UNIQUE per-slot IV/nonce #0
+0x2840    160 bytes  SHARED sub-block header
+0x28E0  18,992 bytes  SHARED encrypted body
+0x7320     32 bytes  UNIQUE per-slot IV/nonce #1
+0x7340    160 bytes  SHARED sub-block header
+0x73E0   1,328 bytes  SHARED encrypted body
+0x7920     32 bytes  UNIQUE per-slot IV/nonce #2
+0x7940    160 bytes  SHARED sub-block header
+0x79E0  11,568 bytes  SHARED encrypted body
+0xA720     32 bytes  UNIQUE per-slot IV/nonce #3
  ... (varies per slot size)
```

### Key Observations

1. **Multi-key scheme**: 12 slots = 12 different encryption keys (likely per hardware revision,
   security fuse configuration, or region). PSP selects the correct slot at boot based on fuses.
2. **Slots 8 & 9 are 43KB identical**: Same key/IV for extended region — same HW variant?
3. **Slot sizes vary** (64KB, 128KB, 192KB): Different firmware module sizes per slot, or same
   firmware with different amounts of slot-specific configuration data.
4. **ECB-like weakness**: Identical ciphertext blocks across slots suggest the shared portions
   use the same key+IV (the per-slot key only protects the 32-byte IV regions).
5. **No plaintext headers**: Even the container signature (0x5611d9c3255316cd) could be encrypted;
   the entire block including the preamble has entropy > 7.9.

---


### PSP Virtual Address Map (confirmed)

| VA Range        | Description              | PA Base       | Evidence                |
|-----------------|--------------------------|---------------|-------------------------|
| `0x001xxxxx`    | Firmware code/data       | `0x0CA64000`  | 324 code pointers       |
| `0x01xxxxxx`    | MMIO / mailbox           | unknown       | 505 MMIO pointers       |
| `0x20xxxxxx`    | SRAM (on-chip)           | unknown       | 3 SRAM pointers         |
| `0xFFFFxxxx`    | Exception vectors/handlers | unknown     | 24 vector addresses     |

Mapping: `PA = VA - 0x00100000 + 0x0CA64000` (firmware region only).


## PSP Cache Architecture

### Root Cause: D-cache Coherency Barrier

The AMD PSP (Cortex-A5) has an **independent cache hierarchy not snooped by the x86 CPU**:

```
CPU ──DMAP──→ Physical Memory ←──D-cache──→ PSP
     (uncached)                    (cached)
```

- **CPU→PSP direction**: gaswrite puts data in physical memory via uncached DMAP,
  but the PSP's L1 D-cache (32KB, 4-way, Cortex-A5) retains stale data for cached pages.
  Our vtable modification sits in physical memory but the PSP reads the old cached value.

- **PSP→CPU direction**: PSP writes to cached TMR pages stay in its D-cache writeback
  buffer. CPU reads via DMAP see only the stale physical memory. This explains why
  heartbeat counters show all-FFs (physical memory initial state, never flushed).

- **Shared pages**: The HPSM shared pages at PA `0x62A20000`-`0x62A25000` are likely
  mapped as Device (uncached) in the PSP's MMU, but the PSP only reads them on doorbell
  interrupt — not by polling. Without ringing the doorbell, our injected command sat
  unprocessed.


### HPSM Mailbox Protocol Structure

Decoded from live shared pages:

| Page PA        | Role                     | Key Data                                |
|----------------|--------------------------|---------------------------------------- |
| `0x62A20000`   | C2P slot (empty)         | All zeros                               |
| `0x62A21000`   | C2P slot 0               | cmd=`0x0C`, param=`0x12345678`          |
| `0x62A22000`   | **HPSM control page**    | Magic `"HPSM"`, ring indices, flags     |
| `0x62A23000`   | C2P slot 1               | cmd=`0x10`, PA=`0x62800088`, sz=`0x1000`|
| `0x62A24000`   | P2C / status bitmap      | Mostly `0xFF`, specific bits cleared    |
| `0x62A25000`   | P2C / status bitmap      | Mostly `0xFF`, specific bits cleared    |

Control page layout (PA `0x62A22000`):
```
+0x00: 4D535048 "HPSM" magic
+0x08: 00070000  version/flags
+0x14: 00010003  C2P: write_index=1, ring_size=3
+0x1C: 00000003  C2P: read_index or P2C size
+0x30: 00000001  flag A
+0x34: 00000001  flag B
+0x40: 00010000  additional index
+0x44: 00060002  additional metadata
```

