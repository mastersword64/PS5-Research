# PS5 Hypervisor Binary Disassembly Analysis

Binary: `hv_binary_0x62800000.bin` (491,520 bytes)
Load address: PA 0x62800000
Project name: ppr-hv (built via Jenkins on Windows)
Header: PHBS format, 0xD8 bytes

## Binary Layout

| Region | File Offset | PA Range | Description |
|--------|-------------|----------|-------------|
| PHBS Header | 0x000-0x0D8 | 0x62800000-0x628000D8 | Binary header (magic "PHBS") |
| Padding | 0x0D8-0x100 | - | INT3 (0xCC) fill |
| Code | 0x6380-0x450F0 | 0x62806380-0x628450F0 | ~175 functions |
| Jump tables/thunks | 0x45100-0x46300 | - | CFI thunks and dispatch tables |
| Strings/data | 0x46000+ | - | Log format strings, constants |
| Per-CPU data | - | 0x6280C000+ | Stack save areas, context blocks |

## SVM Instruction Locations (All 5 VMRUN sites)

| PA | Description |
|----|-------------|
| 0x62831715 | VMLOAD→VMRUN→VMSAVE (loop 1, GameOS trampoline) |
| 0x6283187A | VMLOAD→VMRUN→VMSAVE (loop 2, with WRGSBASE) |
| 0x6283F39D | IVM VMRUN (push rbp; vmrun; pop rbp with RDTSCP timing) |
| 0x628443A2 | GameOS VMRUN entry 1 |
| 0x628443E1 | GameOS VMRUN entry 2 |

## Main VMEXIT Handler (GameOS)

**Entry**: PA 0x62841CE0 (file 0x41CE0)

### Pre-dispatch Triage

Before the main switch, the handler fast-paths common exits:
- Exit ≤ 0x80: fast-path 0x60 (INTR), 0x61 (NMI), 0x77 (PAUSE)
- Exit > 0x80: fast-path 0x402 (AVIC_NOACCEL), 0x403 (VMGEXIT), 0x81 (VMMCALL w/ RAX==0x17)
- All other exits: log to per-CPU ring buffer (exit code + guest RIP + timestamp), then switch

### Jump Table Dispatch

```
lea rcx, [rax - 0x5E]       ; Index = exit_code - 0x5E
cmp rcx, 0x30                ; 49 entries (0x5E through 0x8E)
ja  out_of_range             ; → NPF/CR4 handler or default
lea rax, [0x461FC]           ; Jump table base
movsxd rcx, [rax+rcx*4]     ; Load signed 32-bit relative offset
add rcx, rax                 ; Compute absolute target
jmp rcx
```

### Out-of-Range Handler (0x41EA6)

Handles exit codes outside the 0x5E-0x8E switch range:
- **0x14 (CR4 write)** → dedicated CR4 handler at 0x42283
- **0x400 (NPF)** → dedicated NPF handler at 0x41EBC (see below)
- Everything else → DEFAULT

### Complete Dispatch Table

| Exit | Name | Handler | Type |
|------|------|---------|------|
| 0x5E | EXCP_30 (HV internal) | 0x41DE4 | UNIQUE — CR0/CR2/CR4/EFER debug, guest RIP adjust |
| 0x5F-0x64 | EXCP_31, INTR, NMI, SMI, INIT, VINTR | 0x422DF | DEFAULT |
| 0x65 | CR0_SEL_WRITE | 0x41F8C | UNIQUE — CR0 selective write validation |
| 0x66-0x71 | Descriptor R/W, RDTSC, RDPMC, PUSHF, POPF | 0x422DF | DEFAULT |
| 0x72 | CPUID | 0x41FD4 | UNIQUE — CPUID virtualization |
| 0x73 | RSM | 0x42091 | UNIQUE — RSM instruction handling |
| 0x74-0x7A | IRET, SWINT, INVD, PAUSE, HLT, INVLPG, INVLPGA | 0x422DF | DEFAULT |
| 0x7B | IOIO | 0x420CA | UNIQUE — I/O port emulation |
| 0x7C | MSR | 0x420FF | UNIQUE — MSR R/W with CFI whitelist |
| 0x7D-0x80 | TASK_SWITCH through VMRUN | 0x422DF | DEFAULT |
| 0x81 | VMMCALL | 0x42206 | UNIQUE — Hypercall dispatch (RAX==0x17) |
| 0x82-0x87 | VMLOAD, VMSAVE, STGI, CLGI, SKINIT, RDTSCP | 0x422DF | DEFAULT |
| 0x88 | ICEBP | 0x4223D | UNIQUE — INT1/ICEBP handling |
| 0x89-0x8D | WBINVD, MONITOR, MWAIT, MWAIT_COND, XSETBV | 0x422DF | DEFAULT |
| 0x8E | RDPRU | 0x4225C | UNIQUE — RDPRU handling |

**DEFAULT handler** (0x422DF): Logs `"+H%02d: [INFO] VMEXIT: %08lx"`, returns error -11.

## Key Handler Details

### MSR Handler (0x420FF) — Exit 0x7C

The most complex handler. When a guest executes RDMSR/WRMSR:

1. Loads VMCB pointer: `r14 = [r12+0x08]`
2. Reads EXITINFO1 (VMCB+0x78): must be exactly 1 for valid MSR operation
3. Looks up handler in a table at `[VM_structure+0xC8]`, entries at stride 0x18:
   - `+0x00`: uint32 VM ID (0 = wildcard)
   - `+0x10`: function pointer to MSR handler
4. **Double CFI validation**:
   - PA range: handler must be in 0x62800000-0x64000000
   - Whitelist: handler must be one of 5 thunks at file offset 0x45200
5. Calls the validated handler

**5 Whitelisted MSR Handlers** (thunks at 0x45200):

| Thunk | Target | Function |
|-------|--------|----------|
| 0x45200 | 0x3B040 | wr_MSR_CHECK — validates MSR value changes |
| 0x45208 | 0x3B0B0 | MSR write to VM structure+0xE0 |
| 0x45210 | 0x3B0F0 | MSR write with masking (APIC bits) |
| 0x45218 | 0x3B1A0 | APIC_BASE relocation |
| 0x45220 | 0x3B260 | wr_VM_CR — drops the write silently |

### VMMCALL Handler (0x42206) — Exit 0x81

1. Checks flag at `VM_structure+0x4CB`
2. If flag set: injects `#UD` (0x80000306) into guest → VMMCALL rejected
3. If flag clear (normal): dispatches to handler at 0x424D3
4. **RAX==0x17 is the only valid hypercall** (pre-dispatch fast-paths it)

### NPF Handler (0x41EBC) — Exit 0x400

Triggered on Nested Page Faults:

1. Validates faulting GPA against PHBS header range fields (offsets 0x0C, 0x10)
2. Checks EXITINFO1 bit 4 (page-level protection fault)
3. Checks per-VM bitmask at 0x58D70
4. Atomically clears bit in bitmask
5. Logs: `"+H%02d: [WARN] Switch memory layout for GameOS"`
6. **MODIFIES VMCB**:
   - Writes new NPT root to `VMCB+0xB0` (nCR3)
   - Clears clean bits at `VMCB+0xC0` (forces VMCB reload)
7. Sets flag at `[r12+0xF0] = 1`

### IOIO Handler (0x420CA) — Exit 0x7B

1. Checks flag at `+0x4CB` (I/O emulation enabled)
2. If not enabled: jumps to 0x423CC (error path)
3. If enabled: calls two functions, injects `#GP(0x80000306)` into guest

### CPUID Handler (0x41FD4) — Exit 0x72

Dedicated CPUID filtering/emulation. Logs `"+H%02d: [DEBUG] #CPUID exit"`.

## Per-CPU Architecture

| Structure | Base | Stride | Description |
|-----------|------|--------|-------------|
| Context save | 0x6281C2E0 | 0xD0 (208) per APIC ID | Register context blocks |
| Stacks | 0x6281D000 | 0x1000 per (APIC_ID+1) | Per-CPU execution stacks |
| Stack copies | 0x6280C000 | 0x1000 per APIC ID | Stack save/restore areas |

HV page table: CR3 = 0x62801000

## IDT Handlers (34 CLGI stubs)

The 34 CLGI instruction sites are HV IDT exception handlers (NOT VMEXIT handlers):
- Handler IDs: 0x40000 (special), 0x10000, 0x80000, 0x100000-0x10001F (vectors 0-31)
- Entry: save registers → load per-CPU context → switch to HV CR3 → dispatch

## IVM (Secure Kernel / SEV-ES)

- VMRUN entry at PA 0x6283F39D
- Uses VMGEXIT (exit 0x403) with GHCB protocol
- Checks GHCB SW_EXITCODE (e.g., 0x81 = SNP Guest Request)
- Logs `"sk_param spa = %p"` — confirmed as Secure Kernel

## GameOS Hypercall Interface (VMMCALL)

ASID must be ≤ 3. Guest RAX = hypercall number. Dispatch via second jump table at 0x462C0.

| RAX | Subcmd | Handler | Description |
|-----|--------|---------|-------------|
| 0x04 | 0 | 0x42516 | MSR read ("+H%02d: [DEBUG] MSR_R %x %p") |
| 0x05-0x10 | 1-12 | various | "unknown VMMCALL" — unimplemented stubs |
| 0x11 | 13 | 0x42D28 | Default (same as 0x18) |
| 0x12 | 14 | 0x42D6F | Parameter exchange |
| 0x13 | 15 | 0x42DA8 | Parameter exchange |
| 0x14 | 16 | 0x42DB5 | Parameter exchange |
| 0x15 | 17 | 0x42DC2 | Parameter exchange |
| 0x16 | 18 | 0x42DCF | Parameter exchange |
| **0x17** | **19** | **0x42DE9** | **Primary hypercall — calls 0x404C0(vm, 0, 0)** |
| 0x18 | 20 | 0x42D28 | Default handler |
| 0x19 | 21 | 0x42E07 | Multi-param: gets guest params 3,1 → processes → TMR check |
| 0x1A | 22 | 0x42E49 | "VMMCALL_HV_???" catch-all |

Key helper functions:
- `0x40420(vm_struct, index)` — Read guest parameter by index
- `0x404C0(vm_struct, index, value)` — Write guest parameter / store result
- `0x3C5B0(mask)` — TMR-related function

## VMCB Hijack Implications

### Key Findings

1. **VMRUN exit (0x80) has NO special handler** — goes to DEFAULT which logs and returns error. The PSP hardware monitor is the primary defense against unauthorized VMRUN execution.

2. **All SVM instruction exits** (VMRUN, VMLOAD, VMSAVE, STGI, CLGI, SKINIT) go to DEFAULT — the HV treats them as errors. PSP enforces the actual block.

3. **MSR handler has the strongest protection**: double CFI (PA range check + 5-entry function whitelist). This is the most hardened code path.

4. **NPF handler directly modifies VMCB fields** (nCR3 at +0xB0, clean bits at +0xC0) and prints "Switch memory layout for GameOS". This is the closest analog to what a VMCB hijack would do.

5. **VMMCALL with RAX==0x17** is the sole legitimate GameOS→HV hypercall. All other VMMCALL values trigger error logging or #UD injection.

6. **The HV uses R12 as the VM structure pointer** and R14 as the VMCB pointer throughout the GameOS exit handler.

### Defense Layers

| Layer | Protection | Notes |
|-------|-----------|-------------------|
| PSP Hardware | Monitors VMRUN execution addresses, WRMSR to 0xC0010020, VMMCALL with unusual params | Hardware-enforced |
| HV VMRUN intercept | All SVM instruction exits → error return | Protected by PSP |
| HV MSR CFI | PA range + 5-function whitelist | Double-validated |
| HV NPT management | Controlled NPT root swaps via NPF handler | Dynamic NPT management |
| HV VMCB clean bits | Forces dirty on every handler return | Standard SVM mechanism |

