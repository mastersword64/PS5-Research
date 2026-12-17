# PS5 Hypervisor Internals (FW 6.02)

Findings from reverse engineering the PS5 hypervisor on firmware 6.02. These sections are written for the [psdevwiki Hypervisor page](https://www.psdevwiki.com/ps5/Hypervisor).

---

## VMEXIT Dispatch (FW 6.02)

On firmware 6.02, the hypervisor is loaded as a separate component (not part of the kernel binary). Its main loop executes VMRUN and handles VMEXITs inline. These findings are from FW 6.02 only and have not been verified on other firmware versions — addresses and behavior may differ.

### VMRUN Loop

The HV's VMRUN loop is a tight sequence at ELF RVA 0xe38e:

```
mov rax, [r15+0x1a8]     ; Load VMCB VA from per-core struct
sub rax, [0x241f0]        ; Subtract HV DMAP base → VMCB PA
push rbp
vmrun                     ; Enter guest (blocks until VMEXIT)
pop rbp
```

- **R15** holds a pointer to the per-core HV struct. Offset 0x1a8 contains the VMCB virtual address for this core.
- The HV stores its own DMAP base at data offset 0x241f0 (ELF VA 0x62a241f0). Subtracting it from the VMCB VA yields the physical address needed by VMRUN.
- VMRUN is executed inline — no function call. The CPU blocks until a VMEXIT occurs.

### VMEXIT Decision Tree

After VMRUN returns (VMEXIT), the HV checks the exit code in the VMCB:

```
RVA 0xe3f0:  cmp qword [rcx+0x70], 0x403    ; VMGEXIT?
RVA 0xe3f8:  jne error_handler               ; If not → error path
```

At this point:
- **RCX** = VMCB virtual address
- **VMCB+0x70** = EXITCODE

The HV only expects two outcomes:
1. **VMGEXIT (0x403)** — the normal fast path. Sets TLB_CONTROL=0, clean_bits=0xFFFFFFFF, R12b=1 (success), and loops back to VMRUN.
2. **Anything else** — falls through the `jne` to the error handler at RVA 0xe85d.

### Error Handler

The error handler (RVA 0xe85d):
1. Serializes with CPUID
2. Reads the VMCB exit code and info fields
3. Prints an error message
4. Returns -501

This means the HV treats ALL non-VMGEXIT exits as errors. It does not handle I/O intercepts, MSR intercepts, or any other exit codes — the kernel communicates with the HV exclusively through VMGEXIT.

### Register Convention

| Register | Purpose |
|----------|---------|
| R15 | Per-core HV struct pointer |
| RCX | VMCB virtual address (after VMEXIT) |
| R12b | Success flag: 1 = fast path, 0 = error |
| RAX | VMCB PA (before VMRUN), exit code (after) |

### Key Addresses (ELF base 0x62a00000)

| ELF VA | Description |
|--------|-------------|
| 0x62a0e38e | VMCB load + DMAP subtract |
| 0x62a0e39d | VMRUN instruction (push rbp; vmrun) |
| 0x62a0e3a0 | First instruction after VMEXIT (pop rbp) |
| 0x62a0e3f0 | VMGEXIT check (cmp exitcode, 0x403) |
| 0x62a0e3f8 | jne to error handler (6 bytes: 0F 85 5F 04 00 00) |
| 0x62a0e439 | VMGEXIT fast path entry |
| 0x62a0e515 | Common return path (loops back to VMRUN) |
| 0x62a0e85d | Error handler entry |

All addresses are pre-ASLR. Add the runtime slide (see ASLR section) for actual addresses.

---

## ASLR (FW 6.02)

On firmware 6.02, the hypervisor is loaded at a randomized virtual address on each boot. The ASLR slide changes every reboot but physical addresses of the HV code remain constant. These findings are from FW 6.02 only — other firmware versions likely use ASLR as well but addresses and offsets may differ.

### Computing the Slide

The slide can be computed from the host RIP saved in the VM_HSAVE_PA save area:

```
slide = host_rip - 0x718 - 0x62a00000
```

Where:
- **host_rip** is read from the VM_HSAVE_PA save area at offset +0x578 (the VMCB save state RIP field)
- **0x718** is the ELF offset of the instruction after the first VMRUN wrapper (the VMRUN at ELF offset 0x715 is 3 bytes, so the saved RIP points to 0x718)
- **0x62a00000** is the HV's ELF base address (the base VA it was linked at)

### How to Read VM_HSAVE_PA

The VM_HSAVE_PA MSR (0xC0010117) contains the physical address of the host save area. This MSR is set by the HV at boot and holds the same value (0x62a20000) across all observed boots on FW 6.02.

To read it:
1. Clear the VM_HSAVE_PA read intercept in the MSRPM (bit at MSRPM base + 0x1040)
2. Execute RDMSR with ECX=0xC0010117 from ring 0
3. The result (EDX:EAX) is the save area PA

The save area uses the standard VMCB save state layout. Host register offsets:

| Offset | Register |
|--------|----------|
| +0x4D8 | EFER |
| +0x548 | CR4 |
| +0x550 | CR3 |
| +0x558 | CR0 |
| +0x578 | RIP |
| +0x5D0 | RSP |

### Constants Across Boots (FW 6.02)

While virtual addresses change, these values remain the same across all observed reboots:

| Item | Value |
|------|-------|
| VM_HSAVE_PA MSR | 0x62a20000 |
| Host CR3 | 0x6285b000 |
| Host CR0 | 0x80010033 |
| Host CR4 | 0x50660 |
| HV ELF base (pre-ASLR) | 0x62a00000 |
| HV code section PA start | 0x62831000 |
| HV code section size | 0x15000 |

### Observed Slides

| Boot | Slide |
|------|-------|
| 1 | 0x2d2559700000 |
| 2 | 0x1011aea00000 |
| 3 | 0x271578600000 |
| 4 | 0x2d15ba900000 |
| 5 | 0x2c8b0ab00000 |
| 6 | 0x1f9572600000 |
| 7 | 0x767e6600000 |
| 8 | 0x2ca343c00000 |

The slide is always page-aligned and varies widely, confirming full ASLR randomization.

### Host Page Tables

The host uses standard 4-level x86-64 paging (PML4 → PDP → PD → PT). Host CR3 points to the PML4 physical address. The host page tables can be walked from the guest using DMAP access (after byepervisor disables NPT) to translate any HV virtual address to its physical address:

```
VA → PML4[bits 47:39] → PDP[bits 38:30] → PD[bits 29:21] → PT[bits 20:12] → PA
```

The HV code section uses 2MB large pages (PS bit set in PDE). The NX bit (bit 63) is set on code pages, which must be cleared before injecting executable code.

---

## Code Cave (FW 6.02)

On firmware 6.02, the HV's `.text` section contains 3102 bytes of `0xCC` (int3) padding at the end, between the last real instruction and the section boundary. This unused space can be used to inject custom code that executes in host mode. The cave size and location have only been verified on FW 6.02 — other firmware versions may have different padding sizes or locations.

### Location

| Property | Value |
|----------|-------|
| Start (ELF VA) | 0x62a143e2 |
| Aligned start | 0x62a143f0 (16-byte aligned) |
| End | 0x62a15000 (section boundary) |
| Size | 3102 bytes (from 0x143e2), 3088 bytes (from aligned 0x143f0) |
| Physical address | 0x628453f0 (aligned start) |

### Why It Exists

The HV code section is 0x15000 bytes (86016 bytes). The actual code occupies less than this — the linker pads the remainder with `0xCC` (int3) instructions to fill the section to its declared size. This is standard compiler/linker behavior for code sections.

### Using the Cave

To inject code into the cave:

1. **Locate it**: Walk the host page tables to translate the ELF VA (+ ASLR slide) to a physical address
2. **Verify**: Read bytes at the target PA via DMAP and confirm they are 0xCC
3. **Write**: Write your code via DMAP (the guest has full physical memory access after byepervisor)
4. **NX bit**: The code section's 2MB PDE has NX (bit 63) set. Clear it on the PDE to make the page executable. This is a single kwrite64 to the PDE address found during the page table walk.

No TLB flush is needed after clearing NX — the HV's own VMRUN/VMEXIT cycle handles TLB management.

### Verification

Before writing, verify the cave is intact:

```c
int cc_count = 0;
for (int i = 0; i < 512; i++) {
    if (dmap_read_byte(dmap, cave_pa + i) == 0xCC)
        cc_count++;
}
// Expect 512/512 for first 512 bytes
```

### Practical Limits

- **3088 bytes** of usable space (from aligned start to section end)
- Code must be **position-independent** or use absolute addresses (since the cave VA changes with ASLR)
- The cave is in the **executable code section** — no need to allocate new executable memory
- Multiple code fragments can share the cave (e.g., trampoline at +0x000, data area at +0x800)
- Writes should use **8-byte aligned qword writes** via kwrite64 for atomicity

### VMCB Layout

The HV's VMCBs are located at PA 0x62a57000 with a stride of 0x2000 (8192 bytes) for each of the 16 cores. The VMCB follows the standard AMD SVM layout:

**Control area (from VMCB base):**

| Offset | Size | Field |
|--------|------|-------|
| +0x000 | 2 | Intercept reads of CR0-15 |
| +0x002 | 2 | Intercept writes of CR0-15 |
| +0x008 | 4 | Exception bitmap |
| +0x00C | 4 | Intercept misc1 (INTR, NMI, SMI, INIT, VINTR, etc.) |
| +0x010 | 4 | Intercept misc2 (VMRUN, VMMCALL, CPUID, WBINVD, etc.) |
| +0x040 | 8 | IOPM base PA |
| +0x048 | 8 | MSRPM base PA |
| +0x058 | 4 | Guest ASID |
| +0x05C | 4 | TLB_CONTROL |
| +0x070 | 8 | EXITCODE |
| +0x078 | 8 | EXITINFO1 |
| +0x080 | 8 | EXITINFO2 |
| +0x090 | 8 | NP_ENABLE (bit 0 = nested paging on) |
| +0x0A8 | 8 | EVENTINJ |
| +0x0C0 | 4 | Clean bits |
| +0x0C8 | 8 | NRIP (Next RIP — saved by CPU on intercepts, Zen 2 supports NRIP_SAVE) |

**Save state area (from VMCB base):**

| Offset | Size | Field |
|--------|------|-------|
| +0x4D8 | 8 | EFER |
| +0x548 | 8 | CR4 |
| +0x550 | 8 | CR3 |
| +0x558 | 8 | CR0 |
| +0x570 | 8 | RFLAGS |
| +0x578 | 8 | RIP |
| +0x5D8 | 8 | RSP |
| +0x5F8 | 8 | RAX |

Note: Guest RIP, RSP, and RAX are always loaded from the VMCB on VMRUN regardless of clean bits. NRIP is saved by the CPU on every intercept (Zen 2 supports the NRIP_SAVE feature).

**Misc2 intercept bits (offset +0x010) on FW 6.02:**

Value: 0x417F

| Bit | Intercept | Set? |
|-----|-----------|------|
| 0 | INTR | Yes |
| 1 | NMI | Yes |
| 2 | SMI | Yes |
| 3 | INIT | Yes |
| 4 | VINTR | Yes |
| 5 | CR0 write (selective) | Yes |
| 6 | IDTR read | Yes |
| 7 | GDTR read | No |
| 8 | ICEBP (INT1) | Yes |
| 9 | WBINVD | No |
| 14 | VMRUN | Yes |

This tells us which instructions trigger a VMEXIT. Notably:
- **VMMCALL** (bit 1 of misc2 word 2) **is** intercepted
- **ICEBP** (bit 8) **is** intercepted → exit code 0x88
- **WBINVD** (bit 9) is **not** intercepted
- **CPUID** is controlled by misc1 bit 18, not misc2
