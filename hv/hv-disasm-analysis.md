# PS5 Hypervisor (HyLonome) Disassembly Analysis — FW 6.02

Binary: `ps5-hv-602.bin` (480KB, SHA256: f24a0c1e9d7916342ceccb9c9f0eb39e47591fffcbb28df62b6bd57ae7d97d13)
Base PA: `0x62800000`
Code section: `0x62831000` - `0x62868000` (225280 bytes)
BSS section: `0x62868000` - `0x62878000`
Functions found: 218
Disassembler: capstone 5.x (x86-64)

## VMRUN Entry Points

The HV has multiple VMRUN entry variants — full register save/restore with performance counter management:

```
  0x628316f8: 4c 8b 67 70                          mov      r12, qword ptr [rdi + 0x70]
  0x628316fc: 4c 8b 6f 78                          mov      r13, qword ptr [rdi + 0x78]
  0x62831700: 4c 8b b7 80 00 00 00                 mov      r14, qword ptr [rdi + 0x80]
  0x62831707: 4c 8b bf 88 00 00 00                 mov      r15, qword ptr [rdi + 0x88]
  0x6283170e: 48 8b 7f 48                          mov      rdi, qword ptr [rdi + 0x48]
  0x62831712: 0f 01 da                             vmload   rax  ; load guest VMCB state
  0x62831715: 0f 01 d8                             vmrun    rax  ; ENTER GUEST
  0x62831718: 0f 01 db                             vmsave   rax  ; save guest state on VMEXIT
  0x6283171b: 58                                   pop      rax
  0x6283171c: 48 89 48 18                          mov      qword ptr [rax + 0x18], rcx
  0x62831720: 48 89 50 20                          mov      qword ptr [rax + 0x20], rdx
  0x62831724: 48 89 58 28                          mov      qword ptr [rax + 0x28], rbx
  0x62831728: 48 89 68 38                          mov      qword ptr [rax + 0x38], rbp
  0x6283172c: 48 89 70 40                          mov      qword ptr [rax + 0x40], rsi
  0x62831730: 48 89 78 48                          mov      qword ptr [rax + 0x48], rdi
  0x62831734: 4c 89 40 50                          mov      qword ptr [rax + 0x50], r8

  0x6283185d: 4c 8b 67 70                          mov      r12, qword ptr [rdi + 0x70]
  0x62831861: 4c 8b 6f 78                          mov      r13, qword ptr [rdi + 0x78]
  0x62831865: 4c 8b b7 80 00 00 00                 mov      r14, qword ptr [rdi + 0x80]
  0x6283186c: 4c 8b bf 88 00 00 00                 mov      r15, qword ptr [rdi + 0x88]
  0x62831873: 48 8b 7f 48                          mov      rdi, qword ptr [rdi + 0x48]
  0x62831877: 0f 01 da                             vmload   rax  ; load guest VMCB state
  0x6283187a: 0f 01 d8                             vmrun    rax  ; ENTER GUEST
  0x6283187d: 0f 01 db                             vmsave   rax  ; save guest state on VMEXIT
  0x62831880: 58                                   pop      rax
  0x62831881: 48 89 48 18                          mov      qword ptr [rax + 0x18], rcx
  0x62831885: 48 89 50 20                          mov      qword ptr [rax + 0x20], rdx
  0x62831889: 48 89 58 28                          mov      qword ptr [rax + 0x28], rbx
  0x6283188d: 48 89 68 38                          mov      qword ptr [rax + 0x38], rbp
  0x62831891: 48 89 70 40                          mov      qword ptr [rax + 0x40], rsi
  0x62831895: 48 89 78 48                          mov      qword ptr [rax + 0x48], rdi
  0x62831899: 4c 89 40 50                          mov      qword ptr [rax + 0x50], r8

  0x6283f39d: 0f 01 d8                             vmrun    rax  ; ENTER GUEST
  0x6283f3a0: 5d                                   pop      rbp
  0x6283f3a1: 4c 8b 7d c8                          mov      r15, qword ptr [rbp - 0x38]
  0x6283f3a5: 0f 01 f9                             rdtscp   
  0x6283f3a8: 48 8d 35 91 5a 01 00                 lea      rsi, [rip + 0x15a91]
  0x6283f3af: 89 c0                                mov      eax, eax
  0x6283f3b1: 65 8b 0c 25 30 00 00 00              mov      ecx, dword ptr gs:[0x30]
  0x6283f3b9: 48 63 c9                             movsxd   rcx, ecx
  0x6283f3bc: 8b 55 b4                             mov      edx, dword ptr [rbp - 0x4c]

  0x628443a2: 0f 01 d8                             vmrun    rax  ; ENTER GUEST
  0x628443a5: 5d                                   pop      rbp
  0x628443a6: 48 8b 7d c8                          mov      rdi, qword ptr [rbp - 0x38]
  0x628443aa: e8 e1 04 00 00                       call     0x62844890
  0x628443af: b8 01 00 00 00                       mov      eax, 1
  0x628443b4: 0f a2                                cpuid    
  0x628443b6: 8b 55 d4                             mov      edx, dword ptr [rbp - 0x2c]
  0x628443b9: c1 eb 18                             shr      ebx, 0x18
  0x628443bc: 48 8d 3d 9e 5a 00 00                 lea      rdi, [rip + 0x5a9e]

  0x628443e1: 0f 01 d8                             vmrun    rax  ; ENTER GUEST
  0x628443e4: 5d                                   pop      rbp
  0x628443e5: 4c 8b 6d c8                          mov      r13, qword ptr [rbp - 0x38]
  0x628443e9: 44 8b 7d d4                          mov      r15d, dword ptr [rbp - 0x2c]
  0x628443ed: 4c 89 ef                             mov      rdi, r13
  0x628443f0: e8 9b 04 00 00                       call     0x62844890
  0x628443f5: 85 c0                                test     eax, eax
  0x628443f7: 0f 84 0c 03 00 00                    je       0x62844709
  0x628443fd: 41 89 c6                             mov      r14d, eax
  0x62844400: b8 01 00 00 00                       mov      eax, 1

```

## VMEXIT Dispatch Table

Main dispatch at `0x6284379d` — reads VMCB exitcode from `[r12 + 0x70]`:

```
  0x6284379d: 49 8b 44 24 70                       mov      rax, qword ptr [r12 + 0x70]  ; VMCB+0x70 = EXITCODE
  0x628437a2: 48 83 f8 7b                          cmp      rax, 0x7b  ; IOIO (I/O intercept)
  0x628437a6: 0f 84 4d 01 00 00                    je       0x628438f9  ; -> handler at 0x628438f9
  0x628437ac: 48 83 f8 7c                          cmp      rax, 0x7c  ; MSR (RDMSR/WRMSR intercept)
  0x628437b0: 0f 84 a3 01 00 00                    je       0x62843959  ; -> handler at 0x62843959
  0x628437b6: 48 3d 00 04 00 00                    cmp      rax, 0x400  ; NPF (Nested Page Fault)
  0x628437bc: 0f 85 0e 02 00 00                    jne      0x628439d0  ; -> handler at 0x628439d0
  0x628437c2: 49 8b 74 24 78                       mov      rsi, qword ptr [r12 + 0x78]
  0x628437c7: 48 8d 3d 83 79 00 00                 lea      rdi, [rip + 0x7983]
  0x628437ce: 31 c0                                xor      eax, eax
  0x628437d0: e8 1b 4a ff ff                       call     0x628381f0
  0x628437d5: 49 8b 44 24 78                       mov      rax, qword ptr [r12 + 0x78]
  0x628437da: 48 8d 3d 0d 43 00 00                 lea      rdi, [rip + 0x430d]
  0x628437e1: a8 01                                test     al, 1
  0x628437e3: 48 8d 05 ce 68 00 00                 lea      rax, [rip + 0x68ce]
  0x628437ea: 48 0f 44 f8                          cmove    rdi, rax
  0x628437ee: 31 c0                                xor      eax, eax
  0x628437f0: e8 fb 49 ff ff                       call     0x628381f0
  0x628437f5: 49 8b 44 24 78                       mov      rax, qword ptr [r12 + 0x78]
  0x628437fa: 48 8d 3d 83 7a 00 00                 lea      rdi, [rip + 0x7a83]
  0x62843801: a8 02                                test     al, 2
  0x62843803: 48 8d 05 ab 4b 00 00                 lea      rax, [rip + 0x4bab]
  0x6284380a: 48 0f 44 f8                          cmove    rdi, rax
  0x6284380e: 31 c0                                xor      eax, eax
  0x62843810: e8 db 49 ff ff                       call     0x628381f0
  0x62843815: 49 8b 44 24 78                       mov      rax, qword ptr [r12 + 0x78]
```

### Exit Code Mapping

| Exit Code | Name | Handler Address | Description |
|-----------|------|-----------------|-------------|
| 0x40 | EXCEPTION | (via sub-dispatch) | Intercepted exception |
| 0x61 | VINTR | (via sub-dispatch) | Virtual interrupt |
| 0x72 | CPUID | (via sub-dispatch) | CPUID intercept |
| 0x78 | SHUTDOWN | 0x628384ba | Shutdown intercept |
| 0x7B | IOIO | 0x628438f9 | I/O port intercept |
| 0x7C | MSR | 0x62843959 | MSR read/write intercept |
| 0x80 | VMRUN | (checked at 0x628437a2+) | VMRUN intercept |
| 0x81 | VMMCALL | 0x6283f428 | VMMCALL intercept |
| 0x400 | NPF | inline at 0x628437c2 | Nested Page Fault |

## NPF Handler (Nested Page Fault)

The NPF handler at `0x628437c2` decodes the EXITINFO1 bits from `[r12 + 0x78]`:

```
  0x628437c2: 49 8b 74 24 78                       mov      rsi, qword ptr [r12 + 0x78]  ; EXITINFO1 (NPF error code)
  0x628437c7: 48 8d 3d 83 79 00 00                 lea      rdi, [rip + 0x7983]
  0x628437ce: 31 c0                                xor      eax, eax
  0x628437d0: e8 1b 4a ff ff                       call     0x628381f0
  0x628437d5: 49 8b 44 24 78                       mov      rax, qword ptr [r12 + 0x78]  ; EXITINFO1 (NPF error code)
  0x628437da: 48 8d 3d 0d 43 00 00                 lea      rdi, [rip + 0x430d]
  0x628437e1: a8 01                                test     al, 1  ; bit 0: P (present)
  0x628437e3: 48 8d 05 ce 68 00 00                 lea      rax, [rip + 0x68ce]
  0x628437ea: 48 0f 44 f8                          cmove    rdi, rax
  0x628437ee: 31 c0                                xor      eax, eax
  0x628437f0: e8 fb 49 ff ff                       call     0x628381f0
  0x628437f5: 49 8b 44 24 78                       mov      rax, qword ptr [r12 + 0x78]  ; EXITINFO1 (NPF error code)
  0x628437fa: 48 8d 3d 83 7a 00 00                 lea      rdi, [rip + 0x7a83]
  0x62843801: a8 02                                test     al, 2  ; bit 1: R/W (write)
  0x62843803: 48 8d 05 ab 4b 00 00                 lea      rax, [rip + 0x4bab]
  0x6284380a: 48 0f 44 f8                          cmove    rdi, rax
  0x6284380e: 31 c0                                xor      eax, eax
  0x62843810: e8 db 49 ff ff                       call     0x628381f0
  0x62843815: 49 8b 44 24 78                       mov      rax, qword ptr [r12 + 0x78]  ; EXITINFO1 (NPF error code)
  0x6284381a: 48 8d 3d 74 46 00 00                 lea      rdi, [rip + 0x4674]
  0x62843821: a8 04                                test     al, 4  ; bit 2: U/S (user)
  0x62843823: 48 8d 05 f8 55 00 00                 lea      rax, [rip + 0x55f8]
  0x6284382a: 48 0f 44 f8                          cmove    rdi, rax
  0x6284382e: 31 c0                                xor      eax, eax
  0x62843830: e8 bb 49 ff ff                       call     0x628381f0
  0x62843835: 49 8b 44 24 78                       mov      rax, qword ptr [r12 + 0x78]  ; EXITINFO1 (NPF error code)
  0x6284383a: 48 8d 3d 15 65 00 00                 lea      rdi, [rip + 0x6515]
  0x62843841: a8 08                                test     al, 8  ; bit 3: RSV
  0x62843843: 48 8d 05 b4 70 00 00                 lea      rax, [rip + 0x70b4]
  0x6284384a: 48 0f 44 f8                          cmove    rdi, rax
  0x6284384e: 31 c0                                xor      eax, eax
  0x62843850: e8 9b 49 ff ff                       call     0x628381f0
  0x62843855: 49 8b 44 24 78                       mov      rax, qword ptr [r12 + 0x78]  ; EXITINFO1 (NPF error code)
  0x6284385a: 48 8d 3d 06 40 00 00                 lea      rdi, [rip + 0x4006]
  0x62843861: a8 10                                test     al, 0x10  ; bit 4: I/D (instruction fetch)
  0x62843863: 48 8d 05 c8 70 00 00                 lea      rax, [rip + 0x70c8]
  0x6284386a: 48 0f 44 f8                          cmove    rdi, rax
  0x6284386e: 31 c0                                xor      eax, eax
  0x62843870: e8 7b 49 ff ff                       call     0x628381f0
  0x62843875: 49 8b 44 24 78                       mov      rax, qword ptr [r12 + 0x78]  ; EXITINFO1 (NPF error code)
  0x6284387a: 48 8d 3d 04 3c 00 00                 lea      rdi, [rip + 0x3c04]
  0x62843881: a8 40                                test     al, 0x40  ; bit 6: shadow stack
  0x62843883: 48 8d 05 ca 70 00 00                 lea      rax, [rip + 0x70ca]
  0x6284388a: 48 0f 44 f8                          cmove    rdi, rax
  0x6284388e: 31 c0                                xor      eax, eax
  0x62843890: e8 5b 49 ff ff                       call     0x628381f0
  0x62843895: 49 8b 44 24 78                       mov      rax, qword ptr [r12 + 0x78]  ; EXITINFO1 (NPF error code)
  0x6284389a: b9 06 03 00 80                       mov      ecx, 0x80000306
  0x6284389f: 48 81 c1 fa fc ff 7f                 add      rcx, 0x7ffffcfa
  0x628438a6: 48 85 c8                             test     rax, rcx
  0x628438a9: 74 13                                je       0x628438be
  0x628438ab: 48 8d 3d e6 57 00 00                 lea      rdi, [rip + 0x57e6]
  0x628438b2: 31 c0                                xor      eax, eax
  0x628438b4: e8 37 49 ff ff                       call     0x628381f0
  0x628438b9: 49 8b 44 24 78                       mov      rax, qword ptr [r12 + 0x78]  ; EXITINFO1 (NPF error code)
```

## VMMCALL Handler

Located at `0x6283f380` area — checks VMCB exitcode == 0x81:

```
  0x6283f380: 4c 89 86 f8 01 00 00                 mov      qword ptr [rsi + 0x1f8], r8
  0x6283f387: 89 45 b4                             mov      dword ptr [rbp - 0x4c], eax
  0x6283f38a: 4c 89 45 c0                          mov      qword ptr [rbp - 0x40], r8
  0x6283f38e: 49 8b 87 a8 01 00 00                 mov      rax, qword ptr [r15 + 0x1a8]
  0x6283f395: 48 2b 05 54 5e 01 00                 sub      rax, qword ptr [rip + 0x15e54]
  0x6283f39c: 55                                   push     rbp
  0x6283f39d: 0f 01 d8                             vmrun    rax
  0x6283f3a0: 5d                                   pop      rbp
  0x6283f3a1: 4c 8b 7d c8                          mov      r15, qword ptr [rbp - 0x38]
  0x6283f3a5: 0f 01 f9                             rdtscp   
  0x6283f3a8: 48 8d 35 91 5a 01 00                 lea      rsi, [rip + 0x15a91]
  0x6283f3af: 89 c0                                mov      eax, eax
  0x6283f3b1: 65 8b 0c 25 30 00 00 00              mov      ecx, dword ptr gs:[0x30]
  0x6283f3b9: 48 63 c9                             movsxd   rcx, ecx
  0x6283f3bc: 8b 55 b4                             mov      edx, dword ptr [rbp - 0x4c]
  0x6283f3bf: 48 8b 0c ce                          mov      rcx, qword ptr [rsi + rcx*8]
  0x6283f3c3: 48 29 d0                             sub      rax, rdx
  0x6283f3c6: 89 c2                                mov      edx, eax
  0x6283f3c8: 48 01 91 72 11 00 00                 add      qword ptr [rcx + 0x1172], rdx
  0x6283f3cf: 8b 91 7a 11 00 00                    mov      edx, dword ptr [rcx + 0x117a]
  0x6283f3d5: 39 c2                                cmp      edx, eax
  0x6283f3d7: 0f 47 c2                             cmova    eax, edx
  0x6283f3da: 89 81 7a 11 00 00                    mov      dword ptr [rcx + 0x117a], eax
  0x6283f3e0: ff 81 7e 11 00 00                    inc      dword ptr [rcx + 0x117e]
  0x6283f3e6: 0f 01 f9                             rdtscp   
  0x6283f3e9: 49 8b 8f a8 01 00 00                 mov      rcx, qword ptr [r15 + 0x1a8]
  0x6283f3f0: 48 81 79 70 03 04 00 00              cmp      qword ptr [rcx + 0x70], 0x403
  0x6283f3f8: 0f 85 f2 5f 00 00                    jne      0x628453f0
  0x6283f3fe: 49 8b 87 40 02 00 00                 mov      rax, qword ptr [r15 + 0x240]
  0x6283f405: 4c 8b 6d a0                          mov      r13, qword ptr [rbp - 0x60]
  0x6283f409: 48 8b 5d d0                          mov      rbx, qword ptr [rbp - 0x30]
  0x6283f40d: 4c 8b 45 c0                          mov      r8, qword ptr [rbp - 0x40]
  0x6283f411: 48 85 c0                             test     rax, rax
  0x6283f414: 0f 84 c1 04 00 00                    je       0x6283f8db
  0x6283f41a: 48 83 b8 f8 01 00 00 00              cmp      qword ptr [rax + 0x1f8], 0
  0x6283f422: 0f 85 1c 03 00 00                    jne      0x6283f744
  0x6283f428: 48 81 b8 90 03 00 00 81 00 00 00     cmp      qword ptr [rax + 0x390], 0x81  ; VMCB offset 0x390
  0x6283f433: 0f 85 0b 03 00 00                    jne      0x6283f744
  0x6283f439: 49 8b 87 a8 01 00 00                 mov      rax, qword ptr [r15 + 0x1a8]
  0x6283f440: 31 ff                                xor      edi, edi
  0x6283f442: 41 b4 01                             mov      r12b, 1
  0x6283f445: c6 40 5c 00                          mov      byte ptr [rax + 0x5c], 0
  0x6283f449: c7 80 c0 00 00 00 ff ff ff ff        mov      dword ptr [rax + 0xc0], 0xffffffff
  0x6283f453: e9 bd 00 00 00                       jmp      0x6283f515
  0x6283f458: 0f 01 f9                             rdtscp   
  0x6283f45b: 49 8d bf a0 01 00 00                 lea      rdi, [r15 + 0x1a0]
  0x6283f462: 4d 89 c6                             mov      r14, r8
  0x6283f465: 49 8b b7 a8 01 00 00                 mov      rsi, qword ptr [r15 + 0x1a8]
  0x6283f46c: 4c 89 86 f8 05 00 00                 mov      qword ptr [rsi + 0x5f8], r8
  0x6283f473: 48 8b 8e c8 00 00 00                 mov      rcx, qword ptr [rsi + 0xc8]
  0x6283f47a: 48 85 c9                             test     rcx, rcx
  0x6283f47d: 74 07                                je       0x6283f486
```

## SVM Instructions

```
  0x62831712: 0f 01 da                             vmload   rax
  0x62831715: 0f 01 d8                             vmrun    rax
  0x62831718: 0f 01 db                             vmsave   rax
  0x62831877: 0f 01 da                             vmload   rax
  0x6283187a: 0f 01 d8                             vmrun    rax
  0x6283187d: 0f 01 db                             vmsave   rax
  0x6283f39d: 0f 01 d8                             vmrun    rax
  0x628443a2: 0f 01 d8                             vmrun    rax
  0x628443e1: 0f 01 d8                             vmrun    rax
```

## MSR Access Instructions

Total RDMSR: 37
Total WRMSR: 17

```
  0x6283176b: 0f 32                                rdmsr    
  0x62831781: 0f 30                                wrmsr    
  0x62831788: 0f 32                                rdmsr    
  0x6283179e: 0f 30                                wrmsr    
  0x628317a5: 0f 32                                rdmsr    
  0x628317bb: 0f 30                                wrmsr    
  0x628317c2: 0f 32                                rdmsr    
  0x628317d8: 0f 30                                wrmsr    
  0x628317df: 0f 32                                rdmsr    
  0x628317f5: 0f 30                                wrmsr    
  0x628317fc: 0f 32                                rdmsr    
  0x62831812: 0f 30                                wrmsr    
  0x62831c4a: 0f 32                                rdmsr    
  0x62831c61: 0f 32                                rdmsr    
  0x62831d47: 0f 30                                wrmsr    
  0x62831f49: 0f 32                                rdmsr    
  0x62831f75: 0f 30                                wrmsr    
  0x62831f7c: 0f 32                                rdmsr    
  0x62831f88: 0f 30                                wrmsr    
  0x6283200b: 0f 32                                rdmsr    
  0x62832029: 0f 30                                wrmsr    
  0x62832030: 0f 32                                rdmsr    
  0x6283203c: 0f 30                                wrmsr    
  0x6283a41a: 0f 32                                rdmsr    
  0x6283a44e: 0f 30                                wrmsr    
  0x6283a46a: 0f 30                                wrmsr    
  0x6283b04b: 0f 32                                rdmsr    
  0x6283b15f: 0f 32                                rdmsr    
  0x6283b20f: 0f 32                                rdmsr    
  0x6283b22c: 0f 30                                wrmsr    
  0x6283b2f7: 0f 32                                rdmsr    
  0x6283b307: 0f 32                                rdmsr    
  0x6283b31a: 0f 32                                rdmsr    
  0x6283b324: 0f 32                                rdmsr    
  0x6283b338: 0f 30                                wrmsr    
  0x6283b5a2: 0f 32                                rdmsr    
  0x6283b81f: 0f 32                                rdmsr    
  0x6283f1d2: 0f 30                                wrmsr    
  0x6283f1fd: 0f 30                                wrmsr    
  0x62840559: 0f 32                                rdmsr    
  ... (14 more)
```

## Source File References

Debug strings reveal the HV source structure:

| Address | Filename |
|---------|----------|
| `0x6280b27f` | `loader.c` |
| `0x6280b661` | `boot.cpp` |
| `0x6280b723` | `bsp.c` |
| `0x6280b85b` | `paging.c` |
| `0x6280bb68` | `util.c` |
| `0x6280bba2` | `page_pool.c` |
| `0x62847380` | `lock.cpp` |
| `0x628475fc` | `page_pool.cpp` |
| `0x62847f5b` | `vmcb.cpp` |
| `0x628496c9` | `msr.cpp` |
| `0x628497ab` | `main.cpp` |
| `0x62849a51` | `msr.cpp` |
| `0x62849bd1` | `vm.cpp` |
| `0x62849de7` | `msr.cpp` |
| `0x6284b1ff` | `paging.cpp` |
| `0x6284b416` | `io.cpp` |
| `0x6284b4aa` | `iommu.cpp` |
| `0x6285602c` | `cpu.cpp` |
| `0x628560ac` | `main.cpp` |
| `0x6285612c` | `main.cpp` |
| `0x628561ac` | `main.cpp` |
| `0x6285622c` | `main.cpp` |
| `0x628562ac` | `debug_fs.cpp` |
| `0x62856354` | `page_pool.cpp` |
| `0x628563fc` | `page_pool.cpp` |
| `0x6285647c` | `encryption_key.cpp` |
| `0x628566fc` | `exec_duration.cpp` |
| `0x6285677c` | `exit_log.cpp` |
| `0x628567fc` | `exit_log.cpp` |
| `0x6285694c` | `ivm_buffer.cpp` |
| `0x62857ecc` | `ivm_history.cpp` |
| `0x62857f4c` | `msg_output.cpp` |
| `0x62857fcc` | `msg_output.cpp` |
| `0x6285804b` | `msg_output.cpp` |
| `0x628580cc` | `pmc_histogram.cpp` |
| `0x628584ec` | `apic.cpp` |
| `0x6285856c` | `fcram.cpp` |
| `0x62858604` | `pci.cpp` |
| `0x62858684` | `pci.cpp` |
| `0x62858704` | `psp.cpp` |
| `0x62858784` | `psp.cpp` |
| `0x628588eb` | `vm.cpp` |
| `0x6285896b` | `vm.cpp` |
| `0x62858da3` | `gameos.cpp` |
| `0x62858e23` | `gameos.cpp` |
| `0x62858ea3` | `gameos.cpp` |
| `0x628595db` | `ivm.cpp` |
| `0x6285965b` | `ivm.cpp` |
| `0x628596db` | `ivm.cpp` |
| `0x62861380` | `lock.cpp` |
| `0x628615fc` | `page_pool.cpp` |
| `0x62861f5b` | `vmcb.cpp` |
| `0x628636c9` | `msr.cpp` |
| `0x628637ab` | `main.cpp` |
| `0x62863a51` | `msr.cpp` |
| `0x62863bd1` | `vm.cpp` |
| `0x62863de7` | `msr.cpp` |
| `0x628651ff` | `paging.cpp` |
| `0x62865416` | `io.cpp` |
| `0x628654aa` | `iommu.cpp` |
| `0x6287002c` | `cpu.cpp` |
| `0x628700ac` | `main.cpp` |
| `0x6287012c` | `main.cpp` |
| `0x628701ac` | `main.cpp` |
| `0x6287022c` | `main.cpp` |
| `0x628702ac` | `debug_fs.cpp` |
| `0x62870354` | `page_pool.cpp` |
| `0x628703fc` | `page_pool.cpp` |
| `0x6287047c` | `encryption_key.cpp` |
| `0x628706fc` | `exec_duration.cpp` |
| `0x6287077c` | `exit_log.cpp` |
| `0x628707fc` | `exit_log.cpp` |
| `0x6287094c` | `ivm_buffer.cpp` |
| `0x62871ecc` | `ivm_history.cpp` |
| `0x62871f4c` | `msg_output.cpp` |
| `0x62871fcc` | `msg_output.cpp` |
| `0x6287204b` | `msg_output.cpp` |
| `0x628720cc` | `pmc_histogram.cpp` |
| `0x628724ec` | `apic.cpp` |
| `0x6287256c` | `fcram.cpp` |
| `0x62872604` | `pci.cpp` |
| `0x62872684` | `pci.cpp` |
| `0x62872704` | `psp.cpp` |
| `0x62872784` | `psp.cpp` |
| `0x628728eb` | `vm.cpp` |
| `0x6287296b` | `vm.cpp` |
| `0x62872da3` | `gameos.cpp` |
| `0x62872e23` | `gameos.cpp` |
| `0x62872ea3` | `gameos.cpp` |
| `0x628735db` | `ivm.cpp` |
| `0x6287365b` | `ivm.cpp` |
| `0x628736db` | `ivm.cpp` |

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

**PTE Injection — Valid Page Table Entries (v0.12.24)**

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

## Key Debug Strings

Selected strings revealing HV internals:

```
  0x6280b6f1: "#HL%02d: ERROR(%s:%d) unexpected cpusetsid number"
  0x6280bba2: "D:/PSDEV/jenkins/workspace/ppr-hv/boot/page_pool.c"
  0x628475fc: "D:/PSDEV/jenkins/workspace/ppr-hv/src/sys/page_pool.cpp"
  0x62847893: "IOMMU_CHECK_CMD_COMPLETION"
  0x62847b31: "IOMMU_CHECK_EVLOG_REGS"
  0x62847b48: "GET_TMR_VIOLATION_ERROR"
  0x62847d04: "IOMMU_UNBIND_PASID"
  0x62847f47: "hv_iommu_init_hv_hw"
  0x62847f5b: "D:/PSDEV/jenkins/workspace/ppr-hv/src/svm/vmcb.cpp"
  0x62848134: "SHUTDOWN"
  0x628483fc: "NPT hole"
  0x62848918: "SET_HOST_PERFCTL"
  0x62848d61: "+H%02d: ERROR(%s:%d) failed too alloc initial level4 entry"
  0x62848eae: "hv_iommu_stop_command_buffers"
  0x6284914b: "IOMMU_READ_DEVICE_TABLE"
  0x62849352: "+H%02d: ERROR(%s:%d) null table"
  0x6284937e: "hy.debug"
  0x628496c9: "D:/PSDEV/jenkins/workspace/ppr-hv/src/emul/msr.cpp"
  0x62849a51: "D:/PSDEV/jenkins/workspace/ppr-hv/src/ivm/msr.cpp"
  0x62849de7: "D:/PSDEV/jenkins/workspace/ppr-hv/src/gameos/msr.cpp"
  0x6284a612: "IOMMU_ENABLE_DEVICE"
  0x6284a763: "SET_NPT_TMR_HOLING"
  0x6284a98f: "SET_CPUID_PS4"
  0x6284ad33: "IOMMU_BIND_PASID"
  0x6284aea3: "SET_CPUID_PPR"
  0x6284b170: "IOMMU_SET_GUEST_BUFFERS"
  0x6284b330: "UNSET_NPT_TMR_HOLING"
  0x6284b4aa: "D:/PSDEV/jenkins/workspace/ppr-hv/src/svm/iommu.cpp"
  0x62856280: "debug_data"
  0x628562ac: "D:/PSDEV/jenkins/workspace/ppr-hv/src/sys/debug_fs.cpp"
  0x628563d0: "reserve_iommu"
  0x6285647c: "D:/PSDEV/jenkins/workspace/ppr-hv/src/sys/files/encryption_key.cpp"
  0x62856920: "ivm_buffer"
  0x6285694c: "D:/PSDEV/jenkins/workspace/ppr-hv/src/sys/files/ivm_buffer.cpp"
  0x62857ea0: "ivm_history"
  0x62857ecc: "D:/PSDEV/jenkins/workspace/ppr-hv/src/sys/files/ivm_history.cpp"
  0x628584c0: "apic_init"
  0x628584ec: "D:/PSDEV/jenkins/workspace/ppr-hv/src/drivers/apic.cpp"
  0x6285856c: "D:/PSDEV/jenkins/workspace/ppr-hv/src/drivers/fcram.cpp"
  0x628585d8: "pci_init"
  0x62858604: "D:/PSDEV/jenkins/workspace/ppr-hv/src/drivers/pci.cpp"
  0x62858658: "pci_print"
  0x628586d8: "pci_nbio"
  0x62858704: "D:/PSDEV/jenkins/workspace/ppr-hv/src/drivers/psp.cpp"
  0x62858da3: "@D:/PSDEV/jenkins/workspace/ppr-hv/src/gameos/gameos.cpp"
  0x62858e23: "PD:/PSDEV/jenkins/workspace/ppr-hv/src/gameos/gameos.cpp"
  0x62859200: "gameos_msr"
  0x628595b0: "init_ivm"
  0x628595db: "@D:/PSDEV/jenkins/workspace/ppr-hv/src/ivm/ivm.cpp"
  0x62859630: "bench_ivm"
  0x6285965b: "PD:/PSDEV/jenkins/workspace/ppr-hv/src/ivm/ivm.cpp"
  0x628596b0: "ap_bench_ivm"
```

## Function Table

Total: 218 functions in code section.

| Index | Address | First Bytes | Notes |
|-------|---------|-------------|-------|
| 0 | `0x628316b8` | `55 41 57 41 56 41 55 41` | VMRUN entry |
| 1 | `0x628316be` | `55 41 54 53 f3 48 0f ae` | VMRUN entry |
| 2 | `0x62831825` | `55 41 57 41 56 41 55 41` | VMRUN entry |
| 3 | `0x6283182b` | `55 41 54 53 f3 48 0f ae` | VMRUN entry |
| 4 | `0x628318d0` | `55 48 89 e5 41 57 41 56` |  |
| 5 | `0x62831940` | `55 48 89 e5 41 57 41 56` |  |
| 6 | `0x62831949` | `55 41 54 53 48 83 ec 38` |  |
| 7 | `0x62831b4f` | `55 41 54 41 57 41 53 41` |  |
| 8 | `0x62831c90` | `55 48 89 e5 53 48 83 ec` |  |
| 9 | `0x62831d10` | `55 48 89 e5 48 83 3d f4` |  |
| 10 | `0x62831d80` | `55 48 89 e5 41 57 41 56` |  |
| 11 | `0x62831d89` | `55 41 54 53 50 48 8b b7` |  |
| 12 | `0x62831f10` | `55 48 89 e5 41 57 41 56` |  |
| 13 | `0x62831f19` | `55 41 54 53 48 83 ec 18` |  |
| 14 | `0x62832090` | `55 48 89 e5 53 50 b8 01` |  |
| 15 | `0x628320c0` | `55 48 89 e5 53 50 b8 01` |  |
| 16 | `0x628320f0` | `55 48 89 e5 49 89 f8 66` |  |
| 17 | `0x62832170` | `55 48 89 e5 65 8b 04 25` |  |
| 18 | `0x628321c0` | `55 48 89 e5 48 c7 05 09` |  |
| 19 | `0x628321f0` | `55 48 89 e5 53 50 48 8d` |  |
| 20 | `0x628323b0` | `55 48 89 e5 31 ff e8 15` |  |
| 21 | `0x62832500` | `55 48 89 e5 53 50 66 2e` |  |
| 22 | `0x628325e0` | `55 48 89 e5 41 57 41 56` |  |
| 23 | `0x628325e9` | `55 41 54 53 50 48 89 75` |  |
| 24 | `0x62832750` | `55 48 89 e5 41 57 41 56` |  |
| 25 | `0x62832850` | `55 48 89 e5 b8 00 00 a0` |  |
| 26 | `0x62832870` | `55 48 89 e5 41 57 41 56` |  |
| 27 | `0x62832879` | `55 41 54 53 50 41 89 f0` |  |
| 28 | `0x62832b70` | `55 48 89 e5 41 57 41 56` |  |
| 29 | `0x62832b79` | `55 41 54 53 48 83 ec 38` |  |
| 30 | `0x628332b0` | `55 48 89 e5 41 57 41 56` |  |
| 31 | `0x62833390` | `55 48 89 e5 53 50 48 89` |  |
| 32 | `0x62833600` | `55 48 89 e5 41 57 41 56` |  |
| 33 | `0x62833609` | `55 41 54 53 48 83 ec 68` |  |
| 34 | `0x628339c0` | `55 48 89 e5 48 8b 37 40` |  |
| 35 | `0x62833ab0` | `55 48 89 e5 41 57 41 56` |  |
| 36 | `0x62833ab9` | `55 41 54 53 48 83 ec 28` |  |
| 37 | `0x62833d70` | `55 48 89 e5 41 57 41 56` |  |
| 38 | `0x62833d79` | `55 41 54 53 48 83 ec 28` |  |
| 39 | `0x62833f60` | `55 48 89 e5 41 57 41 56` |  |
| 40 | `0x62833f69` | `55 41 54 53 48 83 ec 18` |  |
| 41 | `0x628345b0` | `55 48 89 e5 41 57 41 56` |  |
| 42 | `0x628345b9` | `55 41 54 53 48 83 ec 58` |  |
| 43 | `0x62834ca0` | `55 48 89 e5 41 57 41 56` |  |
| 44 | `0x62834ca9` | `55 41 54 53 48 81 ec 98` |  |
| 45 | `0x62835200` | `55 48 89 e5 53 50 48 85` |  |
| 46 | `0x628352e0` | `55 48 89 e5 41 57 41 56` |  |
| 47 | `0x628352e9` | `55 41 54 53 48 83 ec 18` |  |
| 48 | `0x628354b0` | `55 48 89 e5 41 57 41 56` |  |
| 49 | `0x628355c0` | `55 48 89 e5 41 57 41 56` |  |
| 50 | `0x62835710` | `55 48 89 e5 48 89 77 08` |  |
| 51 | `0x62835730` | `55 48 89 e5 8b 47 14 5d` |  |
| 52 | `0x62835740` | `55 48 89 e5 8b 47 18 85` |  |
| 53 | `0x62835760` | `55 48 89 e5 c7 47 14 00` |  |
| 54 | `0x62835770` | `55 48 89 e5 41 57 41 56` |  |
| 55 | `0x62835779` | `55 41 54 53 48 83 ec 18` |  |
| 56 | `0x62835840` | `55 48 89 e5 41 57 41 56` |  |
| 57 | `0x62835849` | `55 41 54 53 50 83 3f 00` |  |
| 58 | `0x62835940` | `55 48 89 e5 41 57 41 56` |  |
| 59 | `0x62835949` | `55 41 54 53 50 83 3f 00` |  |
| 60 | `0x62835a50` | `55 48 89 e5 41 57 41 56` |  |
| 61 | `0x62835a59` | `55 41 54 53 48 83 e4 e0` |  |
| 62 | `0x62836160` | `55 48 89 e5 41 57 41 56` |  |
| 63 | `0x62836330` | `55 48 89 e5 41 57 41 56` |  |
| 64 | `0x62836339` | `55 41 54 53 50 83 7f 10` |  |
| 65 | `0x628365c0` | `55 48 89 e5 e8 47 37 00` |  |
| 66 | `0x628365d0` | `55 48 89 e5 66 66 66 2e` |  |
| 67 | `0x628365f0` | `55 48 89 e5 41 57 41 56` |  |
| 68 | `0x628365f9` | `55 41 54 53 48 83 ec 18` |  |
| 69 | `0x628366d0` | `55 48 89 e5 41 57 41 56` |  |
| 70 | `0x628367f0` | `55 48 89 e5 48 b9 7b 48` |  |
| 71 | `0x62836b80` | `55 48 89 e5 53 48 83 ec` |  |
| 72 | `0x62836c10` | `55 48 89 e5 41 56 53 48` |  |
| 73 | `0x62836d20` | `55 48 89 e5 41 56 53 48` |  |
| 74 | `0x62836e10` | `55 48 89 e5 53 50 66 2e` |  |
| 75 | `0x62837080` | `55 48 89 e5 41 57 41 56` |  |
| 76 | `0x62837089` | `55 41 54 53 48 83 ec 18` |  |
| 77 | `0x628372a0` | `55 48 89 e5 41 57 41 56` |  |
| 78 | `0x628373b0` | `55 48 89 e5 48 b9 7b 48` |  |
| 79 | `0x62837880` | `55 48 89 e5 41 57 41 56` |  |
| 80 | `0x62837a20` | `55 48 89 e5 53 48 83 ec` |  |
| 81 | `0x62837ac0` | `55 48 89 e5 41 57 41 56` |  |
| 82 | `0x62837c80` | `55 48 89 e5 41 56 53 65` |  |
| 83 | `0x62837d10` | `55 48 89 e5 48 8d 05 05` |  |
| 84 | `0x62837d50` | `55 48 89 e5 41 57 41 56` |  |
| 85 | `0x62837d59` | `55 41 54 53 48 83 ec 18` |  |
| 86 | `0x62837f80` | `55 48 89 e5 41 57 41 56` |  |
| 87 | `0x62837fe0` | `55 48 89 e5 41 57 41 56` |  |
| 88 | `0x62838100` | `55 48 89 e5 31 c0 5d c3` |  |
| 89 | `0x62838110` | `55 48 89 e5 b8 10 00 00` |  |
| 90 | `0x62838120` | `55 48 89 e5 66 66 66 2e` |  |
| 91 | `0x62838190` | `55 48 89 e5 41 56 53 4c` |  |
| 92 | `0x628381c0` | `55 48 89 e5 48 8d 47 20` |  |
| 93 | `0x628381f0` | `55 48 89 e5 41 57 41 56` |  |
| 94 | `0x62838380` | `55 48 89 e5 41 57 41 56` |  |
| 95 | `0x62838389` | `55 41 54 53 48 81 ec a8` |  |
| 96 | `0x62838dc0` | `55 48 89 e5 41 57 41 56` |  |
| 97 | `0x62838ea0` | `55 48 89 e5 53 48 83 ec` |  |
| 98 | `0x62838fb0` | `55 48 89 e5 41 57 41 56` |  |
| 99 | `0x62838fb9` | `55 41 54 53 48 81 ec 18` |  |
| 100 | `0x62839220` | `55 48 89 e5 41 57 41 56` |  |
| 101 | `0x62839229` | `55 41 54 53 48 81 ec 18` |  |
| 102 | `0x62839d10` | `55 48 89 e5 41 57 41 56` |  |
| 103 | `0x62839d19` | `55 41 54 53 48 81 ec b8` |  |
| 104 | `0x6283a210` | `55 48 89 e5 41 56 53 48` |  |
| 105 | `0x6283a300` | `55 48 89 e5 48 8d 05 ed` |  |
| 106 | `0x6283a330` | `55 48 89 e5 48 8d 05 bd` |  |
| 107 | `0x6283a350` | `55 48 89 e5 41 56 53 48` |  |
| 108 | `0x6283a410` | `55 48 89 e5 50 b9 1b 00` |  |
| 109 | `0x6283a490` | `55 48 89 e5 53 50 48 8b` |  |
| 110 | `0x6283a600` | `55 48 89 e5 53 50 b8 01` |  |
| 111 | `0x6283a670` | `55 48 89 e5 41 57 41 56` |  |
| 112 | `0x6283a679` | `55 41 54 53 50 4c 8d 25` |  |
| 113 | `0x6283a7c0` | `55 48 89 e5 48 c7 05 69` |  |
| 114 | `0x6283a7e0` | `55 48 89 e5 48 8d 05 d5` |  |
| 115 | `0x6283a840` | `55 48 89 e5 41 57 41 56` |  |
| 116 | `0x6283a849` | `55 41 54 53 48 83 ec 28` |  |
| 117 | `0x6283ad80` | `55 48 89 e5 41 57 41 56` |  |
| 118 | `0x6283af35` | `55 48 89 e5 53 50 41 89` |  |
| 119 | `0x6283af80` | `55 48 89 e5 49 8b 00 48` |  |
| 120 | `0x6283afd0` | `55 48 89 e5 4c 8b 0f 8b` |  |
| 121 | `0x6283b040` | `55 48 89 e5 53 50 49 89` |  |
| 122 | `0x6283b090` | `55 48 89 e5 48 8b 87 e0` |  |
| 123 | `0x6283b0b0` | `55 48 89 e5 48 89 97 e0` |  |
| 124 | `0x6283b0c0` | `55 48 89 e5 48 8b 47 08` |  |
| 125 | `0x6283b0f0` | `55 48 89 e5 48 8b 47 08` |  |
| 126 | `0x6283b130` | `55 48 89 e5 53 50 48 8b` |  |
| 127 | `0x6283b1a0` | `55 48 89 e5 41 57 41 56` |  |
| 128 | `0x6283b240` | `55 48 89 e5 48 8b 87 d8` |  |
| 129 | `0x6283b260` | `55 48 89 e5 41 57 41 56` |  |
| 130 | `0x6283b2b0` | `55 48 89 e5 41 57 41 56` |  |
| 131 | `0x6283b2b9` | `55 41 54 53 50 48 8b 47` |  |
| 132 | `0x6283b4c0` | `55 48 89 e5 41 57 41 56` |  |
| 133 | `0x6283b4c9` | `55 41 54 53 50 48 8b 47` |  |
| 134 | `0x6283b740` | `55 48 89 e5 41 57 41 56` |  |
| 135 | `0x6283b990` | `55 48 89 e5 41 57 41 56` |  |
| 136 | `0x6283b999` | `55 41 54 53 48 83 ec 58` |  |
| 137 | `0x6283bfb0` | `55 48 89 e5 41 57 41 56` |  |
| 138 | `0x6283bfb9` | `55 41 54 53 48 83 ec 38` |  |
| 139 | `0x6283c5b0` | `55 48 89 e5 41 57 41 56` |  |
| 140 | `0x6283c5b9` | `55 41 54 53 50 49 89 fe` |  |
| 141 | `0x6283c630` | `55 48 89 e5 41 57 41 56` |  |
| 142 | `0x6283c639` | `55 41 54 53 48 83 ec 58` |  |
| 143 | `0x6283c8a0` | `55 48 89 e5 48 85 d2 74` |  |
| 144 | `0x6283c900` | `55 48 89 e5 41 57 41 56` |  |
| 145 | `0x6283c909` | `55 41 54 53 48 83 ec 58` |  |
| 146 | `0x6283cb90` | `55 48 89 e5 41 57 41 56` |  |
| 147 | `0x6283cb99` | `55 41 54 53 48 83 ec 58` |  |
| 148 | `0x6283ce00` | `55 48 89 e5 41 57 41 56` |  |
| 149 | `0x6283ce09` | `55 41 54 53 50 8b 02 49` |  |
| 150 | `0x6283cf80` | `55 48 89 e5 41 57 41 56` |  |
| 151 | `0x6283cf89` | `55 41 54 53 48 83 ec 68` |  |
| 152 | `0x6283d3d0` | `55 48 89 e5 41 57 41 56` |  |
| 153 | `0x6283d3d9` | `55 41 54 53 48 83 ec 28` |  |
| 154 | `0x6283da40` | `55 48 89 e5 41 56 53 48` |  |
| 155 | `0x6283dac0` | `55 48 89 e5 41 57 41 56` |  |
| 156 | `0x6283db80` | `55 48 89 e5 41 57 41 56` |  |
| 157 | `0x6283db89` | `55 41 54 53 48 83 ec 38` |  |
| 158 | `0x6283e200` | `55 48 89 e5 41 57 41 56` |  |
| 159 | `0x6283e580` | `55 48 89 e5 41 57 41 56` |  |
| 160 | `0x6283e890` | `55 48 89 e5 4c 8b 05 cd` |  |
| 161 | `0x6283e9d0` | `55 48 89 e5 41 57 41 56` |  |
| 162 | `0x6283ed60` | `55 48 89 e5 41 56 53 48` |  |
| 163 | `0x6283f020` | `55 48 89 e5 41 57 41 56` |  |
| 164 | `0x6283f029` | `55 41 54 53 48 83 ec 48` |  |
| 165 | `0x6283f9a0` | `55 48 89 e5 41 57 41 56` |  |
| 166 | `0x6283f9a9` | `55 41 54 53 48 81 ec 38` |  |
| 167 | `0x6283fd90` | `55 48 89 e5 41 57 41 56` |  |
| 168 | `0x6283fd99` | `55 41 54 53 48 83 ec 18` |  |
| 169 | `0x6283ff40` | `55 48 89 e5 41 57 41 56` |  |
| 170 | `0x6283ff49` | `55 41 54 53 48 83 ec 18` |  |
| 171 | `0x62840420` | `55 48 89 e5 48 8b 47 08` |  |
| 172 | `0x628404c0` | `55 48 89 e5 48 8b 47 08` |  |
| 173 | `0x62840550` | `55 48 89 e5 b9 17 01 01` |  |
| 174 | `0x62840690` | `55 48 89 e5 8b 04 25 0c` |  |
| 175 | `0x62840770` | `55 48 89 e5 53 50 f6 04` |  |
| 176 | `0x628407c0` | `55 48 89 e5 8b 87 98 00` |  |
| 177 | `0x628407e0` | `55 48 89 e5 8b 87 98 00` |  |
| 178 | `0x62840800` | `55 48 89 e5 41 57 41 56` |  |
| 179 | `0x62840b30` | `55 48 89 e5 41 57 41 56` |  |
| 180 | `0x62840b39` | `55 41 54 53 48 83 ec 48` |  |
| 181 | `0x62841060` | `55 48 89 e5 53 50 48 83` |  |
| 182 | `0x62841820` | `55 48 89 e5 53 50 48 83` |  |
| 183 | `0x628418e0` | `55 48 89 e5 41 57 41 56` |  |
| 184 | `0x62841970` | `55 48 89 e5 53 50 80 fa` |  |
| 185 | `0x628419f0` | `55 48 89 e5 41 57 41 56` |  |
| 186 | `0x62841a80` | `55 48 89 e5 53 50 80 fa` |  |
| 187 | `0x62841b00` | `55 48 89 e5 53 50 b8 01` |  |
| 188 | `0x62841b30` | `55 48 89 e5 53 50 80 fa` |  |
| 189 | `0x62841ba0` | `55 48 89 e5 53 50 b8 01` |  |
| 190 | `0x62841bd0` | `55 48 89 e5 53 50 b8 01` |  |
| 191 | `0x62841c00` | `55 48 89 e5 41 57 41 56` |  |
| 192 | `0x62841c90` | `55 48 89 e5 53 50 80 fa` |  |
| 193 | `0x62841ce0` | `55 48 89 e5 41 57 41 56` |  |
| 194 | `0x62841ce9` | `55 41 54 53 48 83 ec 48` |  |
| 195 | `0x628442f0` | `55 48 89 e5 41 57 41 56` | VMRUN entry |
| 196 | `0x628442f9` | `55 41 54 53 48 83 ec 18` | VMRUN entry |
| 197 | `0x62844890` | `55 48 89 e5 41 57 41 56` |  |
| 198 | `0x628449a0` | `55 48 89 e5 41 57 41 56` |  |
| 199 | `0x628449a9` | `55 41 54 53 48 83 ec 28` |  |
| 200 | `0x62844f60` | `55 48 89 e5 53 50 48 83` |  |
| 201 | `0x62844ff0` | `55 48 89 e5 41 57 41 56` |  |
| 202 | `0x62844ff9` | `55 41 54 53 50 48 83 3d` |  |
| 203 | `0x628450f0` | `55 48 89 e5 53 50 48 83` |  |
| 204 | `0x62847b62` | `55 53 48 5f 50 4d 43 5f` |  |
| 205 | `0x62847e96` | `55 53 20 7c 20 41 63 63` |  |
| 206 | `0x6284812f` | `55 53 48 46 00 53 48 55` |  |
| 207 | `0x62848e23` | `55 53 20 7c 20 41 63 63` |  |
| 208 | `0x62849375` | `55 53 00 20 7c 20 49 57` |  |
| 209 | `0x62849758` | `55 53 48 5f 48 56 5f 43` |  |
| 210 | `0x6284b477` | `55 53 45 00 56 4d 47 45` |  |
| 211 | `0x62861b62` | `55 53 48 5f 50 4d 43 5f` |  |
| 212 | `0x62861e96` | `55 53 20 7c 20 41 63 63` |  |
| 213 | `0x6286212f` | `55 53 48 46 00 53 48 55` |  |
| 214 | `0x62862e23` | `55 53 20 7c 20 41 63 63` |  |
| 215 | `0x62863375` | `55 53 00 20 7c 20 49 57` |  |
| 216 | `0x62863758` | `55 53 48 5f 48 56 5f 43` |  |
| 217 | `0x62865477` | `55 53 45 00 56 4d 47 45` |  |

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

## PSP Shellcode Injection Attempt — D-cache Coherency Analysis

### Objective

Write Thumb-2 shellcode into TMR and redirect a PSP firmware function pointer to it,
achieving first code execution on the AMD Secure Processor.

### Shellcode

20 bytes of position-independent Thumb-2 at PA `0x0CA8D120` (PSP VA `0x00129120`):

```
0x00129120: 4802  ldr  r0, [pc, #8]    ; =0x00129100
0x00129122: 4903  ldr  r1, [pc, #12]   ; =0xDEADC0DE
0x00129124: 6001  str  r1, [r0]        ; *0x00129100 = 0xDEADC0DE
0x00129126: 4770  bx   lr              ; return
0x0012912C: .word 0x00129100           ; magic address
0x00129130: .word 0xDEADC0DE           ; proof value
```

If executed, the PSP writes `0xDEADC0DE` to PA `0x0CA8D100` (readable via `gascan`).

### Vtable Discovery

Found an 8-entry function pointer table at PA `0x0CA77360` (PSP VA `0x00113360`):

| Entry | PA            | Firmware VA   | Target PA     |
|-------|---------------|---------------|---------------|
| 0     | `0x0CA77360`  | `0x00111A3D`  | `0x0CA75A3C`  |
| 1     | `0x0CA77364`  | `0x001172E6`  | `0x0CA772E6`  |
| 2     | `0x0CA77368`  | `0x0011A293`  | `0x0CA7E292`  |
| 3     | `0x0CA7736C`  | `0x0011A91B`  | `0x0CA7E91A`  |
| 4     | `0x0CA77370`  | `0x00113BF1`  | `0x0CA77BF0`  |
| 5     | `0x0CA77374`  | `0x001186B4`  | `0x0CA786B4`  |
| 6     | `0x0CA77378`  | `0x0010C9C3`  | `0x0CA709C2`  |
| 7     | `0x0CA7737C`  | `0x00103176`  | `0x0CA63176`  |

All entries have Thumb bit set (bit 0 = 1), consistent with Cortex-A5 Thumb-2 firmware.

### PSP Virtual Address Map (confirmed)

| VA Range        | Description              | PA Base       | Evidence                |
|-----------------|--------------------------|---------------|-------------------------|
| `0x001xxxxx`    | Firmware code/data       | `0x0CA64000`  | 324 code pointers       |
| `0x01xxxxxx`    | MMIO / mailbox           | unknown       | 505 MMIO pointers       |
| `0x20xxxxxx`    | SRAM (on-chip)           | unknown       | 3 SRAM pointers         |
| `0xFFFFxxxx`    | Exception vectors/handlers | unknown     | 24 vector addresses     |

Mapping: `PA = VA - 0x00100000 + 0x0CA64000` (firmware region only).

### Experiment Results

**What worked:**
- Shellcode written to TMR and verified via readback ✓
- All 8 vtable entries replaced with shellcode VA ✓
- HPSM control page indices modified ✓
- All modifications survived and read back correctly ✓

**What didn't work:**
- Magic value `0xDEADC0DE` never appeared at PA `0x0CA8D100`
- No observable PSP behavior change over 2+ minutes of monitoring
- No shared page data changes detected (heartbeat counters static)
- HPSM command injection didn't trigger (no doorbell)
- Toggling HPSM control flags had no effect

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

### Paths Forward

To bypass the D-cache barrier:

1. **Ring the PSP doorbell** — Add a VMM command that writes to the PSP MMIO
   doorbell register (via kernel, not DMAP). The HV accesses `PA 0x638A2000+` for this.
   A new WRMSR-based command could relay doorbell writes through the HV.

2. **PSP page table modification** — Find the PSP's L1 page table in TMR (16KB aligned,
   mostly-zero entries). Change the vtable page PTE from Normal-Cacheable to Device/Uncached.
   The PSP's TLB miss would force uncached access to our modified vtable.

3. **Exception vector hooking** — Find PA of the PSP exception vector table (VA `0xFFFF0000`).
   The IRQ vector fires on every hardware interrupt. If the vector page is in TMR and the
   vector data words are uncached or frequently TLB-missed, this is the most reliable hook.

4. **Mailbox command fuzzing** — Once we can ring the doorbell, craft C2P commands that
   trigger different PSP code paths. The ~50+ command handlers are the primary attack surface
   (buffer overflows, type confusion, TOCTOU on request buffers).

5. **Natural cache eviction** — Run workload that maximizes PSP cache pressure. The PSP's
   32KB D-cache with 4-way associativity evicts lines on capacity miss. High mailbox activity
   (many HV↔PSP commands) would eventually evict the vtable cache line.
