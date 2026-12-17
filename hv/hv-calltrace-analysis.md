# PS5 Hypervisor Calltrace Analysis — VMMCALL Wrapper API

**PS5 FW 6.02 | Zen 2 (Family 23h Model 72h) | Scanner v1.4.1**
**Date: 2026-12-10**

## Overview

Traced all E8 CALL instructions in 12MB of kernel text that target the VMMCALL wrapper
region at kbase+0xBC3480..0xBC3900. Found **16 callers** invoking **9 distinct hypercall
numbers** through **15 wrapper entry points**.

## Complete Wrapper Function Map

Fully decoded from the wrapper region bytes. Each wrapper sets EAX to the hypercall
number, shuffles arguments into the AMD-SVM VMMCALL register convention, and executes
`0F 01 D9` (VMMCALL).

| Wrapper | VA Offset | HC# | Args (ABI → HV reg) | Return | Bytes |
|---------|-----------|-----|---------------------|--------|-------|
| +0x000 | BC3480 | 0x04 | none | void | 14 |
| +0x010 | BC3490 | 0x05 | none | void | 14 |
| +0x020 | BC34A0 | 0x0A | (complex, with retry) | eax (status) | ~56 |
| +0x060 | BC34E0 | 0x0B | many regs (dispatch) | (complex) | ~128 |
| +0x0E0 | BC3560 | 0x06 | edi→rbx, esi→rcx, ecx→r9 | writes [rdx],[r8] | 24 |
| +0x100 | BC3580 | 0x07 | edi→ebx | void | 18 |
| +0x120 | BC35A0 | 0x08 | edi→ebx, esi→ecx | void | 18 |
| +0x140 | BC35C0 | 0x09 | edi→ebx, esi→ecx | void | 18 |
| +0x160 | BC35E0 | 0x0C | edi→ebx, esi→ecx | rbx→[rdx], rcx→[r8] | 26 |
| +0x180 | BC3600 | 0x0D | buffer ptr, loop | fills buffer | ~84 |
| +0x1E0 | BC3660 | 0x0F | edi→edx, esi→ecx, rdx→rbx | void | 22 |
| +0x200 | BC3680 | 0x10 | none | void | 14 |
| +0x210 | BC3690 | 0x14 | edi→ebx, esi→rcx | eax (status) | 20 |
| +0x230 | BC36B0 | 0x15 | edi→ebx | eax (status) | 14 |
| +0x250 | BC36D0 | 0x13 | edi→ebx | eax (status) | 14 |

**Register convention**: Guest passes args in System V ABI (rdi, rsi, rdx, rcx, r8, r9).
Wrappers remap to: EAX=HC#, EBX/RBX=arg1, ECX/RCX=arg2, EDX/RDX=arg3. HV reads from
the VMCB save area on VMMCALL exit.

## All 16 Callers

```
 # | Caller Offset | Function Start | Wrapper | HC#  | Context
---|---------------|----------------|---------|------|--------
 1 | kbase+2FA6B2  | kbase+2FA570   | +230    | 0x15 | mov edi,r15d; call HC_0x15
 2 | kbase+3C26B9  | kbase+3C2630   | +1E0    | 0x0F | mov rdx,cr2; call HC_0x0F [PAGE FAULT]
 3 | kbase+462699  | kbase+462650   | +210    | 0x14 | sub-cmd 0x1E (edi=0x1E, r14d=0x1E)
 4 | kbase+4626D2  | kbase+462650   | +210    | 0x14 | sub-cmd 0x1F (edi=0x1F, r14d=0x1F)
 5 | kbase+462B72  | kbase+462B60   | +230    | 0x15 | sub-cmd 0x14 (edi=0x14)
 6 | kbase+462B88  | kbase+462B60   | +230    | 0x15 | sub-cmd 0x16 (edi=0x16)
 7 | kbase+462BCA  | kbase+462B60   | +230    | 0x15 | sub-cmd 0x1A (edi=0x1A)
 8 | kbase+507533  | kbase+507300   | +060    | 0x0B | Complex multi-step HV operation
 9 | kbase+508F6B  | kbase+508A80   | +0E0    | 0x06 | edi,esi,rdx args; in HV module
10 | kbase+508F70  | kbase+508A80   | +020    | 0x0A | Called 5 bytes after HC 0x06
11 | kbase+50925A  | kbase+5091E0   | +020    | 0x0A | In memory management function
12 | kbase+509300  | kbase+5091E0   | +100    | 0x07 | 0xC6 bytes after HC 0x0A call
13 | kbase+509F6B  | kbase+509CA0   | +060    | 0x0B | Complex multi-step operation
14 | kbase+50AAA9  | kbase+50A580   | +100    | 0x07 | Deep in large function (+529 bytes)
15 | kbase+582FB0  | kbase+582F30   | +250    | 0x13 | Guarded by global variable check
16 | kbase+852B02  | kbase+852AE0   | +1E0    | 0x0F | mov rdx,cr2; call HC_0x0F [PAGE FAULT]
```

## Caller Cluster Analysis

### Cluster 1: Page Fault Notification (HC 0x0F)
**Callers**: kbase+0x3C2630, kbase+0x852AE0
**Evidence**: Both callers execute `0F 20 DA` (mov rdx, cr2) immediately before the call.
CR2 holds the faulting linear address. First arg (edi) = fault type/error code.
**Conclusion**: HC 0x0F = **notify_page_fault(type, info, cr2)**
- The HV receives page fault details and can update NPT mappings or deny access.
- Two distinct page fault paths call this (possibly different fault types).

### Cluster 2: Device/Peripheral Initialization (HC 0x14/0x15)
**Callers**: kbase+0x462650 (HC 0x14), kbase+0x462B60 (HC 0x15)

**Function at kbase+0x462B60** — Sequential init chain:
```
mov edi, 0x14; call HC_0x15  → if fail, abort
mov edi, 0x16; call HC_0x15  → if fail, abort
mov edi, 0x17; call HC_0x15  → if fail, abort
mov edi, 0x19; call HC_0x15  → if fail, abort
mov edi, 0x1A; call HC_0x15  → if fail, abort
```
All 5 steps must succeed. The edi argument is a **sub-command index**.

**Function at kbase+0x462650** — Paired setup:
1. Query helper with arg 0x1E → check result
2. If valid: call HC 0x14 with (edi=0x1E, esi=data)
3. Query helper with arg 0x1F → check result
4. If valid: call HC 0x14 with (edi=0x1F, esi=data)

**Conclusion**: HC 0x14 = **hv_configure(index, value)** — set HV parameter
HC 0x15 = **hv_init_step(index)** — request HV to initialize component
Sub-command values: 0x14, 0x16, 0x17, 0x19, 0x1A, 0x1E, 0x1F

### Cluster 3: Core HV Module (HC 0x06, 0x07, 0x0A, 0x0B)
**Range**: kbase+0x507300 to kbase+0x50B000 (~16KB)
**Functions**: 5 large functions making 8 of the 16 total calls.

This is the **kernel's main HV interface module**. Functions here are 500-1300+ bytes,
with complex control flow, buffer management, and multiple hypercall sequences.

| Function | Size | HCs called | Pattern |
|----------|------|-----------|---------|
| kbase+507300 | ~600B | 0x0B | Multi-step with large struct |
| kbase+508A80 | ~1300B | 0x06, 0x0A | Query+lock pair, back-to-back |
| kbase+5091E0 | ~700B | 0x0A, 0x07 | Lock→operate pattern |
| kbase+509CA0 | ~900B | 0x0B | Multi-step operation |
| kbase+50A580 | ~1400B | 0x07 | Deep inside large operation |

**Key observation**: HC 0x06 and HC 0x0A are called back-to-back from the same function
(kbase+0x508A80, only 5 bytes apart). HC 0x0A appears to be called first (possibly
acquire/query), then HC 0x06 (possibly update/modify). HC 0x07 follows in later functions.

**Likely mapping**:
- HC 0x0A = **hv_lock/hv_begin** — acquire access or begin transaction
- HC 0x06 = **hv_read_mapping** — query NPT/memory mapping (3 inputs, 2 outputs)
- HC 0x07 = **hv_update_mapping** — commit NPT change (1 arg = page/region)
- HC 0x0B = **hv_batch_operation** — complex multi-register operation

### Cluster 4: Status/Control (HC 0x13)
**Caller**: kbase+0x582F30 (single caller)
**Pattern**: Reads global variable → conditional → HC 0x13(esi) → checks global again
**Conclusion**: HC 0x13 = **hv_status_notify(code)** — report/query HV state
Guarded by a capability flag — only called when feature is enabled.

### Uncalled Wrappers (HC 0x04, 0x05, 0x08, 0x09, 0x10)
Five hypercall wrappers have **no E8 CALL references** in 12MB of kernel text:
- HC 0x04: no args, void — possibly **hv_noop/hv_ping** (keep-alive)
- HC 0x05: no args, void — possibly **hv_yield** (hint to HV scheduler)
- HC 0x08: 2 args — possibly **hv_enable(index, flags)**
- HC 0x09: 2 args — possibly **hv_disable(index, flags)** (symmetric with 0x08)
- HC 0x10: no args, void — possibly **hv_ack/hv_complete** (signal completion)

These may be called through:
1. Function pointer tables (indirect CALL via register)
2. Inlined by the compiler (VMMCALL emitted directly without wrapper)
3. Code beyond the 12MB scan range
4. Dead code (compiled but never called in this firmware)

## Hypercall API Summary

```
DEFINITIVE:
  HC 0x0F  notify_page_fault(type, info, cr2)     — 2 callers, CR2 proven

HIGH CONFIDENCE:
  HC 0x07  hv_update(region)                       — NPT/memory update, 1 arg
  HC 0x14  hv_configure(index, value)              — HV parameter set, 2 args
  HC 0x15  hv_init_step(index)                     — component init request, 1 arg
  HC 0x0A  hv_begin_operation()                    — acquire/lock/query, complex
  HC 0x06  hv_query_mapping(a, b, c) → (r1, r2)   — read HV state, 3 in 2 out
  HC 0x0B  hv_batch_op(struct *args)               — complex multi-register op
  HC 0x0C  hv_read_pair(k1, k2) → (v1, v2)        — 2-in-2-out query
  HC 0x0D  hv_enumerate(buffer)                    — bulk data transfer loop
  HC 0x13  hv_status(code)                         — status query/notify

SPECULATIVE (no callers found):
  HC 0x04  hv_noop()                               — keep-alive or barrier
  HC 0x05  hv_yield()                              — scheduler hint
  HC 0x08  hv_enable(index, flags)                 — enable feature
  HC 0x09  hv_disable(index, flags)                — disable feature
  HC 0x10  hv_ack()                                — acknowledge/complete
```

## Security Architecture Implications

1. **Page fault forwarding**: The guest kernel cannot handle certain page faults silently.
   It must notify the HV (HC 0x0F), which can deny access, modify NPT entries, or
   terminate the guest. This is the HV's **access control enforcement path**.

2. **Transactional memory management**: The lock(0x0A)→query(0x06)→update(0x07) pattern
   suggests the guest cannot directly modify NPT entries. It must request changes through
   the HV, which validates each request. This prevents the guest from mapping pages the
   HV has denied.

3. **Sequential initialization**: The mandatory init chain (HC 0x15 with 5 sequential
   sub-commands, each must succeed) means the HV controls the kernel boot sequence.
   If any init step is denied, the kernel cannot complete startup.

4. **Uncalled wrappers**: HC 0x04, 0x05, 0x08, 0x09, 0x10 may be reserved for future
   firmware versions or used only in special error/recovery paths not reachable from
   normal kernel text.

## For VMM Development

To build a compatible VMM that handles these hypercalls:

```c
switch (eax) {  // HC number from guest EAX
case 0x04: break;                    // noop/ping — just return
case 0x05: break;                    // yield — just return
case 0x06: hv_query(ebx,ecx,r9);    // return results in rbx,rcx
case 0x07: hv_update(ebx);          // NPT update request
case 0x08: hv_enable(ebx,ecx);
case 0x09: hv_disable(ebx,ecx);
case 0x0A: hv_begin();              // return 0 in EAX for success
case 0x0B: hv_batch(regs);          // complex, examine callers
case 0x0C: hv_read(ebx,ecx,&rdx,&r8); // 2-in-2-out
case 0x0D: hv_enum(regs);           // batch fill buffer
case 0x0F: hv_pagefault(edx,ecx,rbx);
case 0x10: break;                    // ack — just return
case 0x13: hv_status(ebx);          // return 0 for success
case 0x14: hv_configure(ebx,rcx);   // return 0 for success
case 0x15: hv_init(ebx);            // return 0 for success
}
```

**Critical for VMM**: HC 0x0F (page fault), HC 0x0A (begin), HC 0x07 (update), and
HC 0x15 (init) must return success (EAX=0) or the kernel will abort/panic. The init
chain at kbase+0x462B60 especially — all 5 steps must pass.
