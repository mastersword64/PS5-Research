# PS5 HV Core Module Analysis — IOMMU Driver

## Overview

The "core HV module" at `kbase+0x507000–0x50B000` (~16KB) is the kernel's **IOMMU
(I/O Memory Management Unit) driver**. It manages device-to-memory DMA mappings by
communicating with the hypervisor through VMMCALL hypercalls. The HV owns the IOMMU
hardware; the guest kernel cannot modify IOMMU page tables directly.

String evidence: `iommu`, `iommu_intr`, `iommu_pci_resume`,
`iommu_add_device_table_entry`, `IOMMU no device entry obj. %d`,
`physical memory domains available`, `DOMAIN: %d`.

## IOMMU Hypercall Protocol

The module uses a **transactional protocol** — every IOMMU modification goes through
a fence/barrier (HC 0x0A) after each operation:

```
HC 0x06 (query)  →  HC 0x0A (fence)
       ↓
HC 0x07 (update) →  HC 0x0A (fence)
       ↓
HC 0x08 (enable) →  HC 0x0A (fence)
```

For batch operations, HC 0x0B replaces the query→update→enable sequence.

### Hypercall Map (IOMMU subset)

| HC# | Wrapper VA | Name | Args | Purpose |
|-----|-----------|------|------|---------|
| 0x06 | BC3560 | iommu_query | dev_id, region, out_ptr | Query current IOMMU mapping for a device region |
| 0x07 | BC3580 | iommu_update | region_id | Update an IOMMU page table entry |
| 0x08 | BC35A0 | iommu_enable | region_id, flags | Activate an IOMMU mapping |
| 0x09 | BC35C0 | iommu_disable | region_id, flags | Deactivate an IOMMU mapping |
| 0x0A | BC34A0 | iommu_fence | (complex+retry) | Transaction barrier; returns status |
| 0x0B | BC34E0 | iommu_batch | (many regs) | Batch IOMMU operation (multiple entries) |

HC 0x0A uses a **retry loop** in its wrapper — the HV may return a "not ready"
status, requiring the guest to spin until the fence completes. This confirms it's
an asynchronous commit/barrier operation.

HC 0x09 (disable) is the counterpart to HC 0x08 (enable). Both were originally
reported as "no callers" by the calltrace scan — they are called **indirectly**
through helper functions in the IOMMU module (see below).

## Function Analysis

### Function 1: `iommu_set_entries` — kbase+0x507300

**Size:** 0x3FF bytes (1023) | **Calls:** 23 | **Hypercalls:** HC 0x0B (batch)

Builds a parameter structure by calling a format function (`kbase+0x2A0C38`) 14
times, then sends it to the HV via HC 0x0B. Validates results via
`kbase+0xAC22F0` and the post-validate helpers. **Recursive** — calls itself at
offset +0x35D for multi-level IOMMU page table updates. The recursion is
bounded by IOMMU page table depth (typically 4 levels on AMD).

**No circular dependencies**: fn1 does NOT call back into the enable/disable
chain (0x506DE0/0x506FA0). Its callees are all validators or leaf functions.

**Call pattern:**
```
+046 kbase+0x4F986B       → SceTaskQ page allocator (mid-function entry at +0x23B
                             into kbase+0x4F9630; allocates IOMMU page table pages
                             via Sony's task queue → zone allocator → kthread_add)
+062 iommu_post_validate   → validate before batch
+099–1FD format_param ×14  → build IOMMU entry structure
+233 HC 0x0B               → send batch to HV
+251 kbase+0xAC22F0        → validate HV response
+268 iommu_post_validate2  → second validation
+2E4 vm_page_lock ×2       → lock backing pages
+353 iommu_post_validate    → validate before recursion
+35D SELF (recursive)       → process next page table level
+377 vm_page_unlock ×2     → unlock pages
+3E0 pmap_extract          → VA→PA for HV communication
```

**Full recursion chain** (from 0x506FA0 → fn1):
```
iommu_disable_mapping (0x506FA0)
  → iommu_post_validate (0x507700)     [leaf — no IOMMU calls]
  → iommu_set_entries (0x507300 / fn1)
      → format ×14 → HC 0x0B → validate
      → fn1 (recursive self-call)       [depth-bounded by page table levels]
          → same subtree, no call back to enable/disable
```

### Function 2: `iommu_map_region` — kbase+0x508A80

**Size:** ~1900 bytes | **Calls:** ~45 | **Hypercalls:** HC 0x06, HC 0x0A

Queries the current IOMMU mapping state (HC 0x06) then immediately begins a
transaction (HC 0x0A). Performs vm_page operations and calls into other module
functions (`kbase+0x50A240`, `kbase+0x50A580`) for the actual mapping update.

**Call pattern:**
```
setup (kbase+0x4D7230 ×5)
HC 0x06                → query current mapping
HC 0x0A                → begin transaction / fence
vm_page ops ×4         → manage backing pages
call 50A580            → delegate to page update function
```

### Function 3: `iommu_pci_resume` — kbase+0x5091E0

**Size:** ~1760 bytes | **Calls:** 52 | **Hypercalls:** HC 0x06, 0x07, 0x08, 0x0A

The **full IOMMU restoration** function (used after system suspend/resume). Executes
the complete 3-phase transactional protocol:

```
Phase 1 — Query:    pmap_extract ×3 → HC 0x06 → HC 0x0A
Phase 2 — Update:   format_param    → HC 0x07 → HC 0x0A
Phase 3 — Enable:                     HC 0x08 → HC 0x0A
```

After the IOMMU entry is restored, calls lock functions (`kbase+0x7C81D0` ×7,
`0x7C89F0` ×2, `0x7C8930` ×2, `0x7C8880` ×2) for synchronization, then debug
logging (`kbase+0xC40290` ×3).

**Orchestrator** — calls 4 other module functions:
- `kbase+0x50A240` — helper (mapping validation?)
- `kbase+0x50A580` — page update function (fn5)
- `kbase+0x50AFC0` — another module helper
- `kbase+0x50AC50` — another module helper (×2)

Also calls `kbase+0x4D5E70` (vm_page_lock ×3) and `kbase+0x4D63F0`
(vm_page_unlock ×4) for page structure protection.

### Function 4: `iommu_add_device_table_entry` — kbase+0x509CA0

**Size:** ~2200 bytes | **Calls:** 50 | **Hypercalls:** HC 0x0B (×3)

Adds an IOMMU device table entry — maps a PCI device to a DMA domain. Makes
**three separate HC 0x0B batch calls** at offsets +0x094, +0x2CB, and +0x47D,
each with different sub-commands (pre-bytes show different stack setups:
`48c745b800000000` vs `48c745c802000000` vs `48c745c800000000`).

String reference: `iommu_add_device_table_entry: device_id:%04x dev:%d func:%d  %s`

**Call pattern:**
```
allocate (kbase+0x8EE180)
vm_page_lock
HC 0x0B (sub=0)       → first batch (device table base)
format_param ×2
helper 0x507780, 0x5078D0 → internal setup
validate ×5 (kbase+0xAC22F0)
HC 0x0B (sub=2)       → second batch (interrupt remap)
vm_page ops
HC 0x0B (sub=0)       → third batch (finalize)
error_cleanup          → 0x4799B0 ×4 (cleanup on failure)
lock_ops ×3
debug_log ×2
```

Also calls `kbase+0x3603E0` (×3) — validation/assertion function used for
checking page table consistency, and `kbase+0x314CD0` for some auxiliary operation.

### Function 5: `iommu_page_update` — kbase+0x50A580

**Size:** ~3500 bytes | **Calls:** 79 | **Hypercalls:** HC 0x07, HC 0x0A

The largest function. Performs per-page IOMMU updates and can trigger batch
operations by calling fn1 (`kbase+0x507300` ×2). Heavy use of pmap functions
(`kbase+0x8B8B10`, `0x8B8AD0`, `0x8B8BB0`, `0x8B8A40`, `0x8B9650`) and the zone
allocator (`kbase+0xBB5980`, `0xBB5B20`, `0xBB5A60`, `0xBB5D40`).

String reference: `IOMMU no device entry obj. %d`

**Call pattern:**
```
vm_page_lock
pmap_ops (0x8Bxxxx ×5) → page table manipulation
zone_alloc (0xBBxxxx ×4) → allocate IOMMU page structures
HC 0x07                → update IOMMU PTE
HC 0x0A                → fence/barrier
iommu_set_entries ×2   → trigger batch for sub-tables
helper 0x506DE0        → another module function
helper 0x50B1F0 ×3     → internal helper
lock_ops ×8
debug_log ×3
```

Also calls `kbase+0x507700` (×2) and `kbase+0x507300` (fn1, ×2) — showing that
individual page updates can cascade into batch operations.

## Cross-Function Call Graph

```
iommu_map_region (fn2: 0x508A80)  [HC 0x06, 0x0A]
  ├── iommu_validate_mapping (0x50A240)
  └── iommu_page_update (fn5: 0x50A580)  [HC 0x07, 0x0A]
        ├── iommu_enable_mapping (0x506DE0)  [HC 0x08, 0x0A]
        │     └── iommu_disable_mapping (0x506FA0)  [HC 0x09, 0x0A]
        │           ├── iommu_post_validate (0x507700)
        │           └── iommu_set_entries (fn1: 0x507300)  [HC 0x0B, recursive]
        ├── iommu_set_entries (fn1: 0x507300)  [HC 0x0B]
        ├── iommu_check_bounds (0x50AFC0)
        └── iommu_subtable_walker (0x50B1F0)  [recursive, calls fn1]

iommu_pci_resume (fn3: 0x5091E0)  [HC 0x06, 0x07, 0x08, 0x0A — orchestrator]
  ├── iommu_validate_mapping (0x50A240)
  ├── iommu_page_update (fn5: 0x50A580)  → full subtree above
  ├── iommu_check_bounds (0x50AFC0)
  └── iommu_subtable_update (0x50AC50)  [calls fn1]
        ├── iommu_check_bounds (0x50AFC0)
        ├── iommu_subtable_walker (0x50B1F0)
        └── iommu_set_entries (fn1: 0x507300)  [HC 0x0B]

iommu_add_device_table_entry (fn4: 0x509CA0)  [HC 0x0B ×3]
  ├── iommu_post_validate2 (0x507780)
  └── iommu_encode_dte (0x5078D0)
```

**fn3 is the orchestrator** — it calls fn5 which calls fn1, exercising the full
hypercall set (0x06, 0x07, 0x08, 0x09, 0x0A, 0x0B). Every IOMMU HC in the
0x06–0x0B range is reachable from fn3.

## Common Callee Functions

| VA Offset | Calls | Identification | Evidence |
|-----------|-------|---------------|----------|
| 0x8A7AE0 | ~10 | **pmap_extract** (VA→PA) | Reads 2 globals, shifts by 30/39 (PML4/PDPT levels), 0xFFFF800000000000 mask |
| 0x4D5E70 | ~15 | **vm_page_lock** | Accesses `gs:[0]` (curthread), checks flags at +0x114, +0x138 |
| 0x4D63F0 | ~20 | **vm_page_unlock** | Same gs:[0] pattern, complementary to 0x4D5E70 |
| 0x7C81D0 | ~12 | **mtx_unlock** | Atomic cmpxchg via `lock` prefix on curthread pointer |
| 0x7C8120 | ~5 | **mtx_lock** | Companion to 0x7C81D0 |
| 0xBB5980 | ~4 | **uma_zalloc** | Zone allocator, saves many regs, loads zone pointer via RIP-relative |
| 0xAC22F0 | ~10 | **iommu_validate** | Called after HC 0x0B, large stack frame (0x168), assertions |
| 0xC40290 | ~10 | **printf/log** | Pre-bytes always end with `31 c0` (xor eax,eax for variadic) |
| 0x4F9630 | ~3 | **SceTaskQ page allocator** | String "SceTaskQ: %s", calls zone alloc (0xBBxxxx), kthread_add |
| 0x8ED750 | ~3 | **kthread pool manager** | Source: `kern_kthread.c`, string "WARNING: Suspend '%s'..timed out", manages thread resources via kern_thread (0xB3xxxx) |
| 0xB3D410 | — | **thread_init** | From `kern_thread.c`; initializes struct thread fields (offsets +4, +0x128, +0x4B8 → 0) |
| 0xB3DDC0 | — | **thread_alloc** | From `kern_thread.c`; calls B3DC10 (thread_free), allocates objects, sets up locks |
| 0xB3DF20 | — | **thread_fini** | From `kern_thread.c`; releases thread state, 9 calls to cleanup/unlock functions |
| 0xB3E080 | — | **thread_exit** | From `kern_thread.c`; 31 calls, strings "thread_exit: exit with %d locks held", "Last thread exiting on its own" |
| 0xB3E3D0 | — | **thread_exit helper** | Handles td_plist links, validates p_suspcount; string "Bad link in \"td_plist\"" |
| 0xB3FB30 | — | **thread_reap** | From `kern_thread.c`; 8 calls, reaps zombie threads via 0x7B0E80 |
| 0x2A0C38 | ~30 | **PLT stub** (jump table) | Contains E9 JMP instructions, not a function body |
| 0x3603E0 | ~8 | **page_table_check** | Called from fn4 and fn5, validation/assertion |
| 0x4799B0 | ~8 | **error_cleanup** | Called on failure paths |

## HC 0x0F — Page Fault Notification (`hv_startup_mp`)

**Wrapper:** kbase+0xBC3660 | **Args:** edi→edx (fault type), esi→ecx (flags), rdx→rbx (CR2 faulting VA)

**2 callers found:**

| Caller VA | Function | Context |
|-----------|----------|---------|
| 0x3C2630 | `hv_startup_mp` path 1 | 11 calls; reads CR2, calls HC 0x0F, retries with 1000ms delay on failure |
| 0x852AE0 | `hv_startup_mp` path 2 | 8 calls; reads CR2, passes byte flag in edi, error recovery path |

**Both callers:**
1. Read CR2 (`0F 20 DA` = `mov rdx, cr2`) to get faulting VA
2. Call HC 0x0F — guest tells HV: "this address faulted, fix the page tables"
3. Check return value — 0 = success, non-zero = retry
4. On failure: log `"hv_startup_mp(%d) failed!"` (LOG_ERR, level 3)

**VMM handling:** When HC 0x0F fires, the guest is saying a page fault occurred at the
VA in rbx (from CR2). The HV must resolve it — likely by updating the NPT to map the
faulting GPA. This is critical during MP core startup but may also fire during normal
operation for demand-paged memory.

## HC 0x13/0x14/0x15 — TMR Page Table Restore

These hypercalls manage **Trusted Memory Region (TMR) page table restoration** — used
during suspend/resume to restore the HV's page tables from the PSP-protected TMR.

### HC 0x14 — Configure TMR Restore (`hv_restore_pt_tmr`)

**Wrapper:** kbase+0xBC3690 | **Args:** edi→ebx (sub-cmd), esi→rcx (value) | **Returns:** status

**1 caller:** kbase+0x462650 (`hv_restore_pt_tmr`), 12 calls total:
- Calls HC 0x14 twice: sub-command 0x1E then 0x1F
- Each call checked for success; on failure logs: `"hv_restore_pt_tmr[%d] failed: %d"`
- Also calls `page_table_check` (0x3603E0) twice to validate restored page tables

### HC 0x15 — TMR Mapping/Init Steps

**Wrapper:** kbase+0xBC36B0 | **Args:** edi→ebx (step#) | **Returns:** status

**2 callers:**

| Caller VA | Function | Sub-commands | Notes |
|-----------|----------|-------------|-------|
| 0x462B60 | TMR init sequence | 0x14, 0x16, 0x17, 0x19, 0x1A | 5 sequential steps, same error string |
| 0x2FA570 | `sp_mbox_map_tmr` | (via r15d) | Secure Processor mailbox TMR mapping; also calls HC 0x14 and memcpy(64 bytes) |

String evidence: `"sp_mbox_map_tmr"` (Secure Processor mailbox map TMR),
`"hv_restore_pt_tmr[%d] failed: %d"`.

### HC 0x13 — Status Notify

**Wrapper:** kbase+0xBC36D0 | **Args:** edi→ebx (value) | **Returns:** status

**1 caller:** kbase+0x582F30, only 5 calls:
- Guarded by a global capability flag (skips if flag is zero)
- Performs bit shifting/masking on a hardware register value
- Calls HC 0x13 only when the computed value meets threshold (≥ 0x400)
- Likely: **report hardware state to HV** (thermal? power? security event?)

### VMM handling for HC 0x13/0x14/0x15

All three return status. For initial VMM: **return 0 (success)** for all calls.
The TMR restore path runs during resume — until we support suspend/resume,
these may never fire. If they do, success responses should satisfy the guest.

## HC 0x0C/0x0D — Data Queries (No Direct Callers)

**Zero direct callers** in 12MB scan — same as HC 0x04/0x05/0x10. Likely called
via indirect dispatch or during early boot init.

### HC 0x0C — Key-Value Query

**Wrapper:** kbase+0xBC35E0 | `hc_0c(edi=key1, esi=key2, rdx=&out1, rcx=&out2)`

Decoded wrapper: saves rcx→r8, moves edi→ebx, esi→ecx, does VMMCALL(0x0C),
writes rbx→[rdx] and rcx→[r8]. **2-in, 2-out query** — sends two keys, receives
two values via output pointers.

### HC 0x0D — Enumerate (Buffer Fill)

**Wrapper:** kbase+0xBC3600 | `hc_0d(rdi=buffer)`

Decoded wrapper: loops exactly **16 iterations**, each calling VMMCALL(0x0D)
with counter in ebx (0–15). Each iteration writes 3 qwords to the buffer at
offsets +0, +8, +16 within a 32-byte stride. Total: **512-byte buffer** (16 × 32).

```c
struct hc0d_entry {  // 32 bytes per entry
    uint64_t val1;   // from VMMCALL rbx
    uint64_t val2;   // from VMMCALL rdx
    uint64_t val3;   // from VMMCALL rdi
    uint64_t _pad;
};
// buffer[16] = 512 bytes total
```

Likely purpose: **enumerate devices, memory regions, or HV capabilities**.

## HC 0x04, 0x05 — CPUID Intercept Control (Confirmed from HV Code)

**HV handler analysis** (from disassembly of VMEXIT handler at PA 0x62841CE0):

- **HC 0x04**: `orb $0x4, 0x0E(%vmcb)` — **sets bit 18** (CPUID intercept) in VMCB
  Intercept Vector 1 (control area offset 0x0C–0x0F). Enables CPUID trapping.
- **HC 0x05**: `andb $0xFB, 0x0E(%vmcb)` — **clears bit 18** (CPUID intercept).
  Disables CPUID trapping.

Both return 0 in guest RAX. No callers in kernel text — called during early boot
or from bootloader to toggle CPUID virtualization.

## HC 0x10 — Set Global Flag

**HV handler**: `movl $0xFFFFFFFF, [0x62854C50]` — writes -1 to a global variable.
No function call, no return value processing. Likely a "ready" or "shutdown" signal.
No callers in kernel text.

## HV VMEXIT Handler — Complete Disassembly (PA 0x62841CE0)

Decoded from 8KB of HV code read through guest DMAP (HV code is NOT encrypted).

### Handler Flow

```
1. Prologue: push callee-saved regs, allocate 0x48 stack
2. Load stack canary from [0x6284C000]
3. Null-check argument (rdi = per-vCPU context)
4. r14 = [rdi+8] = VMCB physical pointer
5. r12 = rdi = per-vCPU context
6. rcx = [rdi+8] = VMCB pointer
7. rax = [rcx+0x70] = VMCB exitcode

   Quick-path exits (skip slow handler call):
   ├── exitcode 0x60-0x61 (INTR/NMI)
   ├── exitcode 0x77 (PAUSE)
   ├── exitcode 0x402-0x403 (AVIC_NOACCEL/VMGEXIT)
   └── exitcode 0x81 + HC# 0x17 (VMMCALL fast-path)

   Slow path: build descriptor (exitcode, RFLAGS, rdtscp), index by
   per-CPU table at 0x62850520 + (gs:0x30 << 8), call 0x62836330

8. Second dispatch: exitcode jump table at PA 0x628461FC
   ├── Table indexed by (exitcode - 0x5E), 49 entries (0x5E–0x8E)
   ├── lea rax, [rip+0x4421]  → table at 0x628461FC
   ├── movslq rcx, [rax+index*4]  → load signed 32-bit offset
   └── jmp *(rax + offset)  → dispatch

   Overflow (exitcode > 0x8E):
   ├── 0x14 (RDTSC) → dedicated handler at 0x62842283
   ├── 0x400 (NPF) → complex NPF handler at 0x62841EBC
   └── default → log unknown exit
```

### VMMCALL Handler (exitcode 0x81) — PA 0x62842206

```
1. CPL check: cmpb $0, [vmcb+0x4CB]
   └── CPL != 0 → inject #UD (event 0x80000306) and return
       THIS is why our ring-3 scanner crashes on VMMCALL!

2. ASID check: cmpl $3, [vmcb+0x58]
   └── ASID > 3 → error return (-300)
       HV supports max 4 VCPUs (ASID 0-3)

3. HC# = [vmcb+0x5F8] (guest RAX)
   Range check: (HC# - 4) must be ≤ 0x16
   └── Valid range: HC 0x04 through HC 0x1A (23 hypercalls)

4. Jump table at PA 0x628462C0, indexed by (HC# - 4)
   Each entry: 32-bit signed offset from table base
```

### Complete HC Dispatch Map (from HV Jump Table)

| HC# | HV Case Target | HV Handler Function | Purpose |
|-----|---------------|-------------------|---------|
| 0x04 | 0x62842516 | inline: set VMCB+0xE bit 2 | **CPUID intercept ON** |
| 0x05 | 0x62842C76 | inline: clear VMCB+0xE bit 2 | **CPUID intercept OFF** |
| 0x06 | 0x62842C8A | `call 0x6283D3D0(ctx)` | IOMMU query |
| 0x07 | 0x62842C97 | `call 0x6283DB80(ctx)` | IOMMU update |
| 0x08 | 0x62842CA4 | `call 0x6283E200(ctx)` | IOMMU enable |
| 0x09 | 0x62842CB1 | `call 0x6283E580(ctx)` | IOMMU disable |
| 0x0A | 0x62842CBE | `call 0x6283E890(ctx)` | IOMMU fence |
| 0x0B | 0x62842CCB | `call 0x6283E9D0(ctx)` | IOMMU batch |
| 0x0C | 0x62842CD8 | `call 0x6283ED60(ctx)` | Key-value query |
| 0x0D | 0x62842CE5 | `call 0x6283B2B0(ctx)` | Enumerate (512B) |
| 0x0E | 0x62842CF2 | `call 0x628404C0(ctx, 0, 0)` | Unknown (no kernel wrapper) |
| 0x0F | 0x62842D09 | `call 0x6283B4C0(ctx)` | Page fault (NPT) |
| 0x10 | 0x62842D19 | inline: write -1 to [0x62854C50] | Set global flag |
| 0x11 | 0x62842D28 | error path | **UNHANDLED** |
| 0x12 | 0x62842D6F | mode-dependent (checks [ctx+0x98]) | Resume/restore |
| 0x13 | 0x62842DA8 | `call 0x6283B740(ctx)` | HW status notify |
| 0x14 | 0x62842DB5 | `call 0x6283B990(ctx)` | TMR PT restore |
| 0x15 | 0x62842DC2 | `call 0x6283BFB0(ctx)` | TMR mapping/init |
| 0x16 | 0x62842DCF | `0x62840420(ctx,3)` → `0x6283C5B0(r)` | Get/process (no wrapper) |
| 0x17 | 0x62842DE9 | `call 0x628404C0(ctx, 0, 0)` | Quick NOP/ack (fast-path) |
| 0x18 | 0x62842D28 | error path | **UNHANDLED** |
| 0x19 | 0x62842E07 | multi-call: get_val(3), get_val(1), `0x62837F80`, post | Complex operation (no wrapper) |
| 0x1A | 0x62842E49 | 16× `call 0x62837FE0(0..15)` | Bulk reset all 16 slots |

### Hidden Hypercalls (no kernel wrappers)

6 HCs are handled by the HV but have NO guest kernel wrappers:
- **HC 0x0E**: Called with (ctx, 0, 0); purpose unknown
- **HC 0x12**: Mode-dependent resume handler; checks [ctx+0x98] for 0/1
- **HC 0x16**: Gets value index 3, processes via 0x6283C5B0
- **HC 0x17**: Quick acknowledge (skips slow VMEXIT path); likely heartbeat/ping
- **HC 0x19**: Multi-step: reads values at indices 3 and 1, calls 0x62837F80, then 0x6283C5B0(0xFFFF)
- **HC 0x1A**: Bulk operation — calls 0x62837FE0 for indices 0-15 (reset all 16 channels)

### Registered Handler Table

The HV also has a **dynamic handler table** at [context+0xC8]+0x88:
- Each entry: { uint32 hc_number, padding, func_ptr, ... } (24 bytes)
- Searched linearly; NULL entry = end of table
- Up to 4 valid function pointers (validated against range 0x628451D0)
- Handler prototype: `int handler(per_vcpu_ctx, hc_number, uint64_t *output)`
- On success (return 0): low 32 bits → guest RAX, high 32 bits → ctx+0x20

JMP trampolines at PA 0x628451D0:
1. → 0x6283B090
2. → 0x6283B0C0
3. → 0x6283B130
4. → 0x6283B240

### Key HV Function Addresses

| PA | Called From | Purpose |
|----|-----------|---------|
| 0x62836330 | VMEXIT slow path | General VMEXIT pre-handler |
| 0x628381F0 | Multiple | HV printf/log (variadic) |
| 0x62838EA0 | Multiple | HV log (CPU-aware) |
| 0x628323B0 | VMMCALL non-CPL0 | Helper before #UD inject |
| 0x628354B0 | VMMCALL non-CPL0 | Helper before #UD inject |
| 0x628404C0 | HC 0x0E, 0x12, 0x17 | Common handler (ctx, flags, value) |
| 0x62840420 | HC 0x16, 0x19 | Get value by index |
| 0x6283C5B0 | HC 0x16, 0x19 | Post-process / commit |
| 0x62837F80 | HC 0x19 | Compute from two values |
| 0x62837FE0 | HC 0x1A | Per-slot reset function |
| 0x6283D3D0 | HC 0x06 | IOMMU query impl |
| 0x6283DB80 | HC 0x07 | IOMMU update impl |
| 0x6283E200 | HC 0x08 | IOMMU enable impl |
| 0x6283E580 | HC 0x09 | IOMMU disable impl |
| 0x6283E890 | HC 0x0A | IOMMU fence impl |
| 0x6283E9D0 | HC 0x0B | IOMMU batch impl |
| 0x6283ED60 | HC 0x0C | Key-value query impl |
| 0x6283B2B0 | HC 0x0D | Enumerate impl |
| 0x6283B4C0 | HC 0x0F | Page fault impl |
| 0x6283B740 | HC 0x13 | HW status impl |
| 0x6283B990 | HC 0x14 | TMR PT restore impl |
| 0x6283BFB0 | HC 0x15 | TMR mapping impl |

## VMCB Analysis

**2 live VMCBs found:** PA 0x2DC08000 (nCR3=0x4000) and PA 0x36800000 (nCR3=0x4C000).

### Control Area (readable)

| Field | Value | Meaning |
|-------|-------|---------|
| INTERCEPT_CR_RD | 0x9FF8 | Guest can read CR0, CR2 freely; CR3-CR15 trapped |
| INTERCEPT_CR_WR | 0x8285 | Writes to CR0, CR2, CR7, CR9, CR15 trapped |
| INTERCEPT_DR_RD | 0xFFFF | ALL debug register reads trapped |
| INTERCEPT_DR_WR | 0xFFFF | ALL debug register writes trapped |
| MISC1/MISC2 | 0x0 / 0x0 | No explicit misc intercepts (VMMCALL always exits) |
| IOPM_BASE | 0xC000 | I/O permission map; 10,915 of 65,536 ports intercepted |
| MSRPM_BASE | 0xFFFF... | Encrypted/invalid — MSR intercepts unknown |
| GUEST_ASID | 1 | Standard ASID |
| nCR3 | 0x4C000 | NPT page table root (entries encrypted by SME) |
| VMCB_CLEAN | 0x4000 | Bit 14 (CPC) — partial VMCB caching |

### State Save Area (encrypted)

Most register values are 0xFFFFFFFF... — **AMD SME/SEV encryption** protects the VMCB
state save area. We cannot read guest register state from the VMCB dump.

**Notable exception:** GS base = 0xFFFFE58736800450 — contains the guest DMAP prefix
(0xFFFFE587), pointing to per-CPU data at PA 0x36800450.

### NPT Status

NPT entries at nCR3 are **encrypted** — PML4 entries decode to random physical addresses
in the petabyte range. Our VMM must build its own NPT from scratch; we cannot clone
Sony's existing page tables.

### Key Implications for VMM

- Guest freely reads CR0 and CR2 → no intercept needed for these
- CR3 reads are intercepted → HV controls address space switching
- All DR access intercepted → HV fully controls debug/breakpoints
- ~83% of I/O ports are allowed → guest has significant I/O access
- VMMCALL always exits (AMD SVM mandatory) → no intercept bit needed
- SME encrypts VMCB state → we can't inspect guest regs from outside

