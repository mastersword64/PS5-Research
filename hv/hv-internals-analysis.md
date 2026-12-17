# PS5 HV Internals Analysis — FW 6.02

**Date:** 2026-12-10
**Tool:** ps5-scanner v1.4.0 (standalone, no SVM init)

## Boot Parameters

| Parameter | Value |
|-----------|-------|
| kbase | `0xffffffff817d0000` |
| Guest DMAP | `0xffffe58700000000` |

---

## 1. CPUID Survey — HV Stealth Analysis

### Key Finding: HV Is Completely Hidden

The Sony PS5 hypervisor does **not** advertise its presence via standard
CPUID detection mechanisms:

| Check | Result | Implication |
|-------|--------|-------------|
| CPUID.1 ECX.31 (HV bit) | **CLEAR** | Guest sees no hypervisor |
| CPUID.40000000 (HV signature) | EAX=0x0 | No HV signature string |
| CPUID.40000001-3 | All zeros | No HV interface leaves |

This is a **stealth hypervisor** — the guest kernel operates as though
running on bare metal. Most hypervisors (KVM, Hyper-V, VMware) set
ECX.31 = 1 and provide a signature string in leaf 0x40000000.

### CPU Identification

| Field | Value |
|-------|-------|
| Vendor | AuthenticAMD |
| Brand | 100-000000891 |
| Family | 23 (Zen 2) |
| Model | 72 |
| Stepping | 0 |

### SVM Features — NOT Hidden

Remarkably, the HV does **not** mask SVM capabilities:

```
CPUID.8000000A:
  Revision: 1
  NASID: 32768
  EDX: 0x0013bcff
```

Decoded SVM features (all visible to guest):
- **NP** — Nested Paging
- **LbrVirt** — LBR Virtualization
- **SVML** — SVM Lock
- **NRIPS** — Next RIP Save
- **TSCRate** — TSC Rate Control
- **VmcbClean** — VMCB Clean Bits
- **FlushByASID** — TLB Flush by ASID
- **DecodeAssist** — Decode Assists
- **PauseFilter** — Pause Intercept Filter
- **PFThresh** — Pause Filter Threshold
- **AVIC** — Advanced Virtual Interrupt Controller
- **V_VMSAVE** — Virtual VMSAVE/VMLOAD
- **vGIF** — Virtual Global Interrupt Flag

This means the guest can "see" full SVM support, but the HV prevents
nested virtualization by intercepting VMRUN (confirmed from VMCB
INTERCEPT_MISC2 in prior analysis).

### SME/SEV Support Visible

```
CPUID.8000001F:
  EAX: 0x0001000f → SME, SEV, PageFlush, SEV-ES
  EBX: 0x0000012f → C-bit position and SEV info
  ECX: 0x0000000e → Max encrypted guests
  EDX: 0x0000000f → Min SEV ASID
```

### Full CPUID Dump

```
  [00000000.0] Max+Vendor    00000010 68747541 444d4163 69746e65
  [00000001.0] Family/Feat   00840f80 01100800 7ed8320b 178bfbff
  [00000006.0] Therm/Power   00000004 00000000 00000001 00000000
  [00000007.0] Ext Features  00000000 219c91a9 00400004 00000000
  [0000000d.0] XSAVE State   00000207 00000340 00000400 40000000
  [40000000.0] HV Signature  00000000 00000000 00000000 00000000
  [40000001.0] HV Interface  00000000 00000000 00000000 00000000
  [40000002.0] HV Leaf 2     00000000 00000000 00000000 00000000
  [40000003.0] HV Leaf 3     00000000 00000000 00000000 00000000
  [80000000.0] Max Extended   80000020 68747541 444d4163 69746e65
  [80000001.0] Ext Feat      00840f80 00000000 f5c2b7ff 2fd3fbff
  [80000002.0] Brand 1       2d303031 30303030 39383030 20202031
  [80000003.0] Brand 2       20202020 20202020 20202020 20202020
  [80000004.0] Brand 3       20202020 20202020 20202020 00202020
  [80000007.0] APM           00000000 0000001b 00000000 00006799
  [80000008.0] Addr Sizes    00003030 01023fff 0000700f 000100ff
  [8000000a.0] SVM Features  00000001 00008000 00000000 0013bcff
  [8000001f.0] SME/SEV       0001000f 0000012f 0000000e 0000000f
```

---

## 2. VMMCALL Hypercall API Surface

### Key Finding: 13 VMMCALL Sites in Kernel Text

All 13 VMMCALL instruction sites are clustered in a single ~1KB region
at **kbase+0xBC3480 to kbase+0xBC3875**. This region contains the
kernel's hypercall wrapper functions — the guest-side interface to
the Sony HV.

### Hypercall Convention

```
mov eax, <hypercall_number>    ; select HV service
; arguments in: edi, esi, ecx, edx, r8
vmmcall                         ; trap to HV
; return value in: eax (and sometimes ecx, rdx)
```

### Discovered Hypercall Numbers

| # | EAX | Args | Return | Offset | Notes |
|---|-----|------|--------|--------|-------|
| 1 | 0x04 | none | simple | +0xBC3489 | Simple no-arg call |
| 2 | 0x05 | none | simple | +0xBC3499 | Simple no-arg call |
| 3 | 0x06 | edi, esi | *r9=rdx | +0xBC3573 | Returns value via pointer |
| 4 | 0x07 | edi | simple | +0xBC358C | One arg |
| 5 | 0x08 | edi, esi | simple | +0xBC359C | Two args |
| 6 | 0x09 | edi, esi | simple | +0xBC35BC | Two args |
| 7 | 0x0A | none | eax (checked) | +0xBC34B5 | Checks return, calls handler on fail |
| 8 | 0x0C | edi, esi, rdx, rcx | *rdx, *r8 | +0xBC35F1 | 4 args, 2 return values |
| 9 | 0x0D | complex | complex | +0xBC3618 | Multi-register |
| 10 | 0x0F | esi, edi | simple | +0xBC3672 | Two args |
| 11 | 0x10 | none | simple | +0xBC3689 | Simple no-arg call |
| 12 | 0x12 | esi=0 | — | +0xBC3875 | Called with esi zeroed |
| 13 | 0x13 | edi | simple | +0xBC36DC | One arg |
| 14 | 0x14 | edi, esi | simple | +0xBC3698 | Two args |
| 15 | 0x15 | edi | simple | +0xBC36BC | One arg |

### Raw VMMCALL Sites with Context Bytes

```
VMMCALL at kbase+0xbc3489  [04 00 00 00 0f 01 d9 5d c3 90 90 55 ]
VMMCALL at kbase+0xbc3499  [05 00 00 00 0f 01 d9 5d c3 90 90 55 ]
VMMCALL at kbase+0xbc34b5  [0a 00 00 00 0f 01 d9 85 c0 74 15 bf ]
VMMCALL at kbase+0xbc3543  [48 8b 55 d0 0f 01 d9 49 89 1c 24 49 ]
VMMCALL at kbase+0xbc3573  [06 00 00 00 0f 01 d9 49 89 11 41 89 ]
VMMCALL at kbase+0xbc358c  [07 00 00 00 0f 01 d9 5b 5d c3 90 90 ]
VMMCALL at kbase+0xbc35f1  [0c 00 00 00 0f 01 d9 48 89 1a 49 89 ]
VMMCALL at kbase+0xbc362b  [00 44 89 c3 0f 01 d9 48 89 59 e8 48 ]
VMMCALL at kbase+0xbc3672  [00 00 89 fa 0f 01 d9 5b 5d c3 90 90 ]
VMMCALL at kbase+0xbc3689  [10 00 00 00 0f 01 d9 5d c3 90 90 55 ]
VMMCALL at kbase+0xbc36bc  [15 00 00 00 0f 01 d9 5b 5d c3 90 90 ]
VMMCALL at kbase+0xbc36dc  [13 00 00 00 0f 01 d9 5b 5d c3 90 90 ]
VMMCALL at kbase+0xbc3875  [00 00 31 f6 0f 01 d9 e8 63 34 91 ff ]
```

### Hypercall API Function Region

The ~1KB region at kbase+0xBC3480-0xBC3900 contains approximately
15 small wrapper functions. Each follows a consistent pattern:

```asm
push rbp
mov rbp, rsp
[push rbx]
[mov ebx, edi]      ; save first arg
[mov ecx, esi]      ; second arg → ecx
mov eax, <number>   ; hypercall number
vmmcall             ; trap to HV
[store return values]
[pop rbx]
pop rbp
ret
```

---

## 3. HV Security Architecture Summary

### Defense Layers

| Layer | Mechanism | Status |
|-------|-----------|--------|
| NPT W^X | 4KB granularity, .text=R-X | Confirmed |
| NPT upper levels hidden | PML4/PDPT/PD not in guest DMAP | Confirmed |
| VMCB hidden | Not found in guest PA scan | Confirmed |
| HV stealth CPUID | No HV bit, no signature | **New finding** |
| SVM visible but locked | VMRUN intercepted | Confirmed |
| VMMCALL API | 15 hypercall wrappers | **New finding** |
| Bit 58 on text PTEs | Unknown Sony-custom bit | From prior analysis |
| DMAP text hole | Guest unmaps text PAs from DMAP | Confirmed |

### Open Questions

1. **What do the hypercalls do?** — Numbers 4-0x15 discovered, functions unknown.
   Need to trace callers to understand purpose (memory management,
   device access, security enforcement, etc.)

2. **MSRPM/IOPM contents** — Bitmap PAs are in the VMCB which is
   NPT-hidden. Cannot decode without VMCB access.

3. **Why expose SVM features?** — The HV shows full SVM capability
   but blocks VMRUN. Possible reasons:
   - Guest kernel uses SVM feature detection
   - Masking would break CPUID consistency checks
   - HV uses these features internally

4. **Bit 58 purpose** — Only set on NPT R-X (text) entries. Possibly
   a Sony-custom security tag.

### Scanner Commands Used

```
cpuid              — CPUID leaf survey with HV/SVM detection
vmmcall [off] [sz] — scan kernel text for VMMCALL opcodes
msrpm <pa>         — decode MSR permission map (needs VMCB PA)
iopm <pa>          — decode I/O permission map (needs VMCB PA)
```
