                             //
                             // Headers 
                             // ram:10000000-ram:100003ff
                             //
             assume DF = 0x0  (Default)
                             IMAGE_DOS_HEADER_10000000                       XREF[1]:     100000b0(*)  
        10000000 4d 5a 90        IMAGE_DO
                 00 03 00 
                 00 00 04 
           10000000 4d 5a           char[2]   "MZ"                    e_magic                           XREF[1]:     100000b0(*)  
              10000000 [0]            'M', 'Z'
           10000002 90 00           dw        90h                     e_cblp        Bytes of last page
           10000004 03 00           dw        3h                      e_cp          Pages in file
           10000006 00 00           dw        0h                      e_crlc        Relocations
           10000008 04 00           dw        4h                      e_cparhdr     Size of header in 
           1000000a 00 00           dw        0h                      e_minalloc    Minimum extra para
           1000000c ff ff           dw        FFFFh                   e_maxalloc    Maximum extra para
           1000000e 00 00           dw        0h                      e_ss          Initial (relative)
           10000010 b8 00           dw        B8h                     e_sp          Initial SP value
           10000012 00 00           dw        0h                      e_csum        Checksum
           10000014 00 00           dw        0h                      e_ip          Initial IP value
           10000016 00 00           dw        0h                      e_cs          Initial (relative)
           10000018 40 00           dw        40h                     e_lfarlc      File address of re
           1000001a 00 00           dw        0h                      e_ovno        Overlay number
           1000001c 00 00 00 00 00  dw[4]                             e_res[4]      Reserved words
                    00 00 00
           10000024 00 00           dw        0h                      e_oemid       OEM identifier (fo
           10000026 00 00           dw        0h                      e_oeminfo     OEM information; e
           10000028 00 00 00 00 00  dw[10]                            e_res2[10]    Reserved words
                    00 00 00 00 00 
                    00 00 00 00 00
           1000003c 80 00 00 00     ddw       80h                     e_lfanew      File address of ne
           10000040 0e 1f ba 0e 00  db[64]                            e_program     Actual DOS program
                    b4 09 cd 21 b8 
                    01 4c cd 21 54
        10000080 50 45 00        IMAGE_NT                                                    = 0000c1c8
                 00 64 86                                                                    = 6000h
                 0a 00 19                                                                    = C028h
        10000188 2e 74 65        IMAGE_SE                                                    .text
                 78 74 00 
                 00 00 08 
        100001b0 2e 64 61        IMAGE_SE                                                    .data
                 74 61 00 
                 00 00 20 
        100001d8 2e 72 64        IMAGE_SE                                                    .rdata
                 61 74 61 
                 00 00 10 
        10000200 2e 70 64        IMAGE_SE                                                    .pdata
                 61 74 61 
                 00 00 34 
        10000228 2e 78 64        IMAGE_SE                                                    .xdata
                 61 74 61 
                 00 00 2c 
        10000250 2e 62 73        IMAGE_SE                                                    .bss
                 73 00 00 
                 00 00 20 
        10000278 2e 65 64        IMAGE_SE                                                    .edata
                 61 74 61 
                 00 00 4b 
        100002a0 2e 69 64        IMAGE_SE                                                    .idata
                 61 74 61 
                 00 00 30 
        100002c8 2e 72 73        IMAGE_SE                                                    .rsrc
                 72 63 00 
                 00 00 80 
        100002f0 2e 72 65        IMAGE_SE                                                    .reloc
                 6c 6f 63 
                 00 00 20 
        10000318 00              ??         00h
        10000319 00              ??         00h
        1000031a 00              ??         00h
        1000031b 00              ??         00h
        1000031c 00              ??         00h
        1000031d 00              ??         00h
        1000031e 00              ??         00h
        1000031f 00              ??         00h
        10000320 00              ??         00h
        10000321 00              ??         00h
        10000322 00              ??         00h
        10000323 00              ??         00h
        10000324 00              ??         00h
        10000325 00              ??         00h
        10000326 00              ??         00h
        10000327 00              ??         00h
        10000328 00              ??         00h
        10000329 00              ??         00h
        1000032a 00              ??         00h
        1000032b 00              ??         00h
        1000032c 00              ??         00h
        1000032d 00              ??         00h
        1000032e 00              ??         00h
        1000032f 00              ??         00h
        10000330 00              ??         00h
        10000331 00              ??         00h
        10000332 00              ??         00h
        10000333 00              ??         00h
        10000334 00              ??         00h
        10000335 00              ??         00h
        10000336 00              ??         00h
        10000337 00              ??         00h
        10000338 00              ??         00h
        10000339 00              ??         00h
        1000033a 00              ??         00h
        1000033b 00              ??         00h
        1000033c 00              ??         00h
        1000033d 00              ??         00h
        1000033e 00              ??         00h
        1000033f 00              ??         00h
        10000340 00              ??         00h
        10000341 00              ??         00h
        10000342 00              ??         00h
        10000343 00              ??         00h
        10000344 00              ??         00h
        10000345 00              ??         00h
        10000346 00              ??         00h
        10000347 00              ??         00h
        10000348 00              ??         00h
        10000349 00              ??         00h
        1000034a 00              ??         00h
        1000034b 00              ??         00h
        1000034c 00              ??         00h
        1000034d 00              ??         00h
        1000034e 00              ??         00h
        1000034f 00              ??         00h
        10000350 00              ??         00h
        10000351 00              ??         00h
        10000352 00              ??         00h
        10000353 00              ??         00h
        10000354 00              ??         00h
        10000355 00              ??         00h
        10000356 00              ??         00h
        10000357 00              ??         00h
        10000358 00              ??         00h
        10000359 00              ??         00h
        1000035a 00              ??         00h
        1000035b 00              ??         00h
        1000035c 00              ??         00h
        1000035d 00              ??         00h
        1000035e 00              ??         00h
        1000035f 00              ??         00h
        10000360 00              ??         00h
        10000361 00              ??         00h
        10000362 00              ??         00h
        10000363 00              ??         00h
        10000364 00              ??         00h
        10000365 00              ??         00h
        10000366 00              ??         00h
        10000367 00              ??         00h
        10000368 00              ??         00h
        10000369 00              ??         00h
        1000036a 00              ??         00h
        1000036b 00              ??         00h
        1000036c 00              ??         00h
        1000036d 00              ??         00h
        1000036e 00              ??         00h
        1000036f 00              ??         00h
        10000370 00              ??         00h
        10000371 00              ??         00h
        10000372 00              ??         00h
        10000373 00              ??         00h
        10000374 00              ??         00h
        10000375 00              ??         00h
        10000376 00              ??         00h
        10000377 00              ??         00h
        10000378 00              ??         00h
        10000379 00              ??         00h
        1000037a 00              ??         00h
        1000037b 00              ??         00h
        1000037c 00              ??         00h
        1000037d 00              ??         00h
        1000037e 00              ??         00h
        1000037f 00              ??         00h
        10000380 00              ??         00h
        10000381 00              ??         00h
        10000382 00              ??         00h
        10000383 00              ??         00h
        10000384 00              ??         00h
        10000385 00              ??         00h
        10000386 00              ??         00h
        10000387 00              ??         00h
        10000388 00              ??         00h
        10000389 00              ??         00h
        1000038a 00              ??         00h
        1000038b 00              ??         00h
        1000038c 00              ??         00h
        1000038d 00              ??         00h
        1000038e 00              ??         00h
        1000038f 00              ??         00h
        10000390 00              ??         00h
        10000391 00              ??         00h
        10000392 00              ??         00h
        10000393 00              ??         00h
        10000394 00              ??         00h
        10000395 00              ??         00h
        10000396 00              ??         00h
        10000397 00              ??         00h
        10000398 00              ??         00h
        10000399 00              ??         00h
        1000039a 00              ??         00h
        1000039b 00              ??         00h
        1000039c 00              ??         00h
        1000039d 00              ??         00h
        1000039e 00              ??         00h
        1000039f 00              ??         00h
        100003a0 00              ??         00h
        100003a1 00              ??         00h
        100003a2 00              ??         00h
        100003a3 00              ??         00h
        100003a4 00              ??         00h
        100003a5 00              ??         00h
        100003a6 00              ??         00h
        100003a7 00              ??         00h
        100003a8 00              ??         00h
        100003a9 00              ??         00h
        100003aa 00              ??         00h
        100003ab 00              ??         00h
        100003ac 00              ??         00h
        100003ad 00              ??         00h
        100003ae 00              ??         00h
        100003af 00              ??         00h
        100003b0 00              ??         00h
        100003b1 00              ??         00h
        100003b2 00              ??         00h
        100003b3 00              ??         00h
        100003b4 00              ??         00h
        100003b5 00              ??         00h
        100003b6 00              ??         00h
        100003b7 00              ??         00h
        100003b8 00              ??         00h
        100003b9 00              ??         00h
        100003ba 00              ??         00h
        100003bb 00              ??         00h
        100003bc 00              ??         00h
        100003bd 00              ??         00h
        100003be 00              ??         00h
        100003bf 00              ??         00h
        100003c0 00              ??         00h
        100003c1 00              ??         00h
        100003c2 00              ??         00h
        100003c3 00              ??         00h
        100003c4 00              ??         00h
        100003c5 00              ??         00h
        100003c6 00              ??         00h
        100003c7 00              ??         00h
        100003c8 00              ??         00h
        100003c9 00              ??         00h
        100003ca 00              ??         00h
        100003cb 00              ??         00h
        100003cc 00              ??         00h
        100003cd 00              ??         00h
        100003ce 00              ??         00h
        100003cf 00              ??         00h
        100003d0 00              ??         00h
        100003d1 00              ??         00h
        100003d2 00              ??         00h
        100003d3 00              ??         00h
        100003d4 00              ??         00h
        100003d5 00              ??         00h
        100003d6 00              ??         00h
        100003d7 00              ??         00h
        100003d8 00              ??         00h
        100003d9 00              ??         00h
        100003da 00              ??         00h
        100003db 00              ??         00h
        100003dc 00              ??         00h
        100003dd 00              ??         00h
        100003de 00              ??         00h
        100003df 00              ??         00h
        100003e0 00              ??         00h
        100003e1 00              ??         00h
        100003e2 00              ??         00h
        100003e3 00              ??         00h
        100003e4 00              ??         00h
        100003e5 00              ??         00h
        100003e6 00              ??         00h
        100003e7 00              ??         00h
        100003e8 00              ??         00h
        100003e9 00              ??         00h
        100003ea 00              ??         00h
        100003eb 00              ??         00h
        100003ec 00              ??         00h
        100003ed 00              ??         00h
        100003ee 00              ??         00h
        100003ef 00              ??         00h
        100003f0 00              ??         00h
        100003f1 00              ??         00h
        100003f2 00              ??         00h
        100003f3 00              ??         00h
        100003f4 00              ??         00h
        100003f5 00              ??         00h
        100003f6 00              ??         00h
        100003f7 00              ??         00h
        100003f8 00              ??         00h
        100003f9 00              ??         00h
        100003fa 00              ??         00h
        100003fb 00              ??         00h
        100003fc 00              ??         00h
        100003fd 00              ??         00h
        100003fe 00              ??         00h
        100003ff 00              ??         00h
                             //
                             // .text 
                             // ram:10001000-ram:10005bff
                             //
                             LAB_10001000                                    XREF[5]:     100000ac(*), 10000194(*), 
                                                                                          FUN_10001110:10001160(*), 
                                                                                          FUN_100019d0:100019da(*), 
                                                                                          10008000(*)  
        10001000 45 31 c0        XOR        R8D,R8D
        10001003 48 89 d1        MOV        RCX,RDX
        10001006 31 d2           XOR        EDX,EDX
        10001008 48 ff 25        JMP        qword ptr [->NTOSKRNL.EXE::MmProbeAndLockPages]
                 51 b1 00 00
                             LAB_1000100f                                    XREF[1]:     10008004(*)  
        1000100f 90              NOP
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             void * __fastcall FUN_10001010(int param_1)
             void *            RAX:8          <RETURN>
             int               ECX:4          param_1
                             FUN_10001010                                    XREF[3]:     FUN_10001050:1000106b(c), 
                                                                                          FUN_10001110:1000113c(c), 
                                                                                          1000800c(*)  
        10001010 53              PUSH       RBX
        10001011 48 83 ec 20     SUB        RSP,0x20
        10001015 41 b8 4e        MOV        R8D,0x4e58454e
                 45 58 4e
        1000101b 48 63 d9        MOVSXD     RBX,param_1
        1000101e 8b 0d dc        MOV        param_1,dword ptr [DAT_1000a000]                 = ??
                 8f 00 00
        10001024 48 89 da        MOV        RDX,RBX
        10001027 ff 15 cb        CALL       qword ptr [->NTOSKRNL.EXE::ExAllocatePoolWithT   = 0000c1c8
                 b0 00 00
        1000102d 48 85 c0        TEST       RAX,RAX
        10001030 49 89 c1        MOV        R9,RAX
        10001033 74 10           JZ         LAB_10001045
        10001035 49 89 d8        MOV        R8,RBX
        10001038 31 d2           XOR        EDX,EDX
        1000103a 48 89 c1        MOV        param_1,RAX
        1000103d e8 ca 49        CALL       NTOSKRNL.EXE::memset                             void * memset(void * _Dst, int _
                 00 00
        10001042 49 89 c1        MOV        R9,RAX
                             LAB_10001045                                    XREF[1]:     10001033(j)  
        10001045 4c 89 c8        MOV        RAX,R9
        10001048 48 83 c4 20     ADD        RSP,0x20
        1000104c 5b              POP        RBX
        1000104d c3              RET
                             LAB_1000104e                                    XREF[1]:     10008010(*)  
        1000104e 66 90           NOP
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             void * __fastcall FUN_10001050(int param_1)
             void *            RAX:8          <RETURN>
             int               ECX:4          param_1
                             FUN_10001050                                    XREF[5]:     FUN_10001ad0:10001aee(c), 
                                                                                          FUN_10001ad0:10001d5c(c), 
                                                                                          FUN_100050f0:1000512f(c), 
                                                                                          FUN_100050f0:10005141(c), 
                                                                                          10008018(*)  
        10001050 53              PUSH       RBX
        10001051 48 83 ec 20     SUB        RSP,0x20
        10001055 85 c9           TEST       param_1,param_1
        10001057 89 cb           MOV        EBX,param_1
        10001059 74 15           JZ         LAB_10001070
        1000105b e8 a0 48        CALL       FUN_10005900                                     undefined FUN_10005900(void)
                 00 00
        10001060 3c 02           CMP        AL,0x2
        10001062 77 0c           JA         LAB_10001070
        10001064 89 d9           MOV        param_1,EBX
        10001066 48 83 c4 20     ADD        RSP,0x20
        1000106a 5b              POP        RBX
        1000106b eb a3           JMP        FUN_10001010                                     void * FUN_10001010(int param_1)
                             -- Flow Override: CALL_RETURN (CALL_TERMINATOR)
        1000106d 0f              ??         0Fh
        1000106e 1f              ??         1Fh
        1000106f 00              ??         00h
                             LAB_10001070                                    XREF[2]:     10001059(j), 10001062(j)  
        10001070 31 c0           XOR        EAX,EAX
        10001072 48 83 c4 20     ADD        RSP,0x20
        10001076 5b              POP        RBX
        10001077 c3              RET
                             LAB_10001078                                    XREF[1]:     1000801c(*)  
        10001078 0f 1f 84        NOP        dword ptr [RAX + RAX*0x1]
                 00 00 00 
                 00 00
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             undefined __fastcall FUN_10001080(undefined8 param_1)
             undefined         AL:1           <RETURN>
             undefined8        RCX:8          param_1
                             FUN_10001080                                    XREF[11]:    FUN_10001110:100011b7(c), 
                                                                                          FUN_100011d0:10001201(c), 
                                                                                          FUN_10001a60:10001aa0(c), 
                                                                                          FUN_10001ad0:10001dd3(c), 
                                                                                          FUN_10001ad0:10001f26(c), 
                                                                                          FUN_10001ad0:10001f77(c), 
                                                                                          FUN_10001ad0:10001f81(c), 
                                                                                          FUN_100050f0:100051c1(c), 
                                                                                          FUN_100051d0:10005257(c), 
                                                                                          FUN_100051d0:1000526a(c), 
                                                                                          10008024(*)  
        10001080 53              PUSH       RBX
        10001081 48 83 ec 20     SUB        RSP,0x20
        10001085 48 89 cb        MOV        RBX,param_1
        10001088 e8 73 48        CALL       FUN_10005900                                     undefined FUN_10005900(void)
                 00 00
        1000108d 3c 02           CMP        AL,0x2
        1000108f 76 0f           JBE        LAB_100010a0
        10001091 48 83 c4 20     ADD        RSP,0x20
        10001095 5b              POP        RBX
        10001096 c3              RET
        10001097 66              ??         66h    f
        10001098 0f              ??         0Fh
        10001099 1f              ??         1Fh
        1000109a 84              ??         84h
        1000109b 00              ??         00h
        1000109c 00              ??         00h
        1000109d 00              ??         00h
        1000109e 00              ??         00h
        1000109f 00              ??         00h
                             LAB_100010a0                                    XREF[1]:     1000108f(j)  
        100010a0 ba 4e 45        MOV        EDX,0x4e58454e
                 58 4e
        100010a5 48 89 d9        MOV        param_1,RBX
        100010a8 48 83 c4 20     ADD        RSP,0x20
        100010ac 5b              POP        RBX
        100010ad 48 ff 25        JMP        qword ptr [->NTOSKRNL.EXE::ExFreePoolWithTag]
                 54 b0 00 00
                             LAB_100010b4                                    XREF[1]:     10008028(*)  
        100010b4 66 90           NOP
        100010b6 66 2e 0f        NOP        word ptr CS:[RAX + RAX*0x1]
                 1f 84 00 
                 00 00 00 00
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             undefined __fastcall FUN_100010c0(undefined8 param_1, un
             undefined         AL:1           <RETURN>
             undefined8        RCX:8          param_1
             undefined8        RDX:8          param_2
                             FUN_100010c0                                    XREF[5]:     FUN_10001a60:10001ab3(c), 
                                                                                          FUN_10001ad0:10001f8e(c), 
                                                                                          FUN_10005010:10005084(c), 
                                                                                          FUN_100051d0:1000523b(c), 
                                                                                          10008030(*)  
        100010c0 56              PUSH       RSI
        100010c1 53              PUSH       RBX
        100010c2 48 83 ec 28     SUB        RSP,0x28
        100010c6 48 89 ce        MOV        RSI,param_1
        100010c9 48 89 d3        MOV        RBX,param_2
        100010cc e8 2f 48        CALL       FUN_10005900                                     undefined FUN_10005900(void)
                 00 00
        100010d1 3c 01           CMP        AL,0x1
        100010d3 76 0b           JBE        LAB_100010e0
        100010d5 48 83 c4 28     ADD        RSP,0x28
        100010d9 5b              POP        RBX
        100010da 5e              POP        RSI
        100010db c3              RET
        100010dc 0f              ??         0Fh
        100010dd 1f              ??         1Fh
        100010de 40              ??         40h    @
        100010df 00              ??         00h
                             LAB_100010e0                                    XREF[1]:     100010d3(j)  
        100010e0 48 89 da        MOV        param_2,RBX
        100010e3 48 89 f1        MOV        param_1,RSI
        100010e6 ff 15 94        CALL       qword ptr [->NTOSKRNL.EXE::MmUnmapLockedPages]   = 0000c336
                 b0 00 00
        100010ec 48 89 d9        MOV        param_1,RBX
        100010ef ff 15 4b        CALL       qword ptr [->NTOSKRNL.EXE::MmFreePagesFromMdl]   = 0000c284
                 b0 00 00
        100010f5 48 89 d9        MOV        param_1,RBX
        100010f8 48 83 c4 28     ADD        RSP,0x28
        100010fc 5b              POP        RBX
        100010fd 5e              POP        RSI
        100010fe 48 ff 25        JMP        qword ptr [->NTOSKRNL.EXE::ExFreePool]
                 fb af 00 00
                             LAB_10001105                                    XREF[1]:     10008034(*)  
        10001105 90              NOP
        10001106 66 2e 0f        NOP        word ptr CS:[RAX + RAX*0x1]
                 1f 84 00 
                 00 00 00 00
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             undefined8 * __fastcall FUN_10001110(ulonglong param_1, 
             undefined8 *      RAX:8          <RETURN>
             ulonglong         RCX:8          param_1
             undefined8 *      RDX:8          param_2
             undefined8        R8:8           param_3
             undefined8        R9:8           param_4
                             FUN_10001110                                    XREF[2]:     FUN_100052f0:1000531a(c), 
                                                                                          1000803c(*)  
        10001110 57              PUSH       RDI
        10001111 56              PUSH       RSI
        10001112 53              PUSH       RBX
        10001113 48 83 ec 20     SUB        RSP,0x20
        10001117 48 89 ce        MOV        RSI,param_1
        1000111a 48 89 d7        MOV        RDI,param_2
        1000111d e8 de 47        CALL       FUN_10005900                                     undefined FUN_10005900(void)
                 00 00
        10001122 3c 01           CMP        AL,0x1
        10001124 0f 87 92        JA         LAB_100011bc
                 00 00 00
        1000112a e8 d1 47        CALL       FUN_10005900                                     undefined FUN_10005900(void)
                 00 00
        1000112f 3c 02           CMP        AL,0x2
        10001131 0f 87 85        JA         LAB_100011bc
                 00 00 00
        10001137 b9 38 00        MOV        param_1,0x38
                 00 00
        1000113c e8 cf fe        CALL       FUN_10001010                                     void * FUN_10001010(int param_1)
                 ff ff
        10001141 48 85 c0        TEST       RAX,RAX
        10001144 48 89 c3        MOV        RBX,RAX
        10001147 74 73           JZ         LAB_100011bc
        10001149 48 89 f2        MOV        param_2,RSI
        1000114c 48 c7 00        MOV        qword ptr [RAX],0x0
                 00 00 00 00
        10001153 48 81 e6        AND        RSI,-0x1000
                 00 f0 ff ff
        1000115a 81 e2 ff        AND        param_2,0xfff
                 0f 00 00
        10001160 48 8d 0d        LEA        param_1,[LAB_10001000]
                 99 fe ff ff
        10001167 48 89 73 20     MOV        qword ptr [RBX + 0x20],RSI
        1000116b 48 8d 82        LEA        RAX,[param_2 + 0x1fff]
                 ff 1f 00 00
        10001172 89 53 2c        MOV        dword ptr [RBX + 0x2c],param_2
        10001175 c7 43 28        MOV        dword ptr [RBX + 0x28],0x1000
                 00 10 00 00
        1000117c 48 89 da        MOV        param_2,RBX
        1000117f 48 c1 e8 0c     SHR        RAX,0xc
        10001183 8d 04 c5        LEA        EAX,[0x30 + RAX*0x8]
                 30 00 00 00
        1000118a 66 89 43 08     MOV        word ptr [RBX + 0x8],AX
        1000118e 31 c0           XOR        EAX,EAX
        10001190 66 89 43 0a     MOV        word ptr [RBX + 0xa],AX
        10001194 e8 17 48        CALL       FUN_100059b0                                     undefined8 FUN_100059b0(undefine
                 00 00
        10001199 85 c0           TEST       EAX,EAX
        1000119b 75 17           JNZ        LAB_100011b4
        1000119d 48 85 ff        TEST       RDI,RDI
        100011a0 74 07           JZ         LAB_100011a9
        100011a2 48 8b 43 30     MOV        RAX,qword ptr [RBX + 0x30]
        100011a6 48 89 07        MOV        qword ptr [RDI],RAX
                             LAB_100011a9                                    XREF[1]:     100011a0(j)  
        100011a9 48 89 d8        MOV        RAX,RBX
        100011ac 48 83 c4 20     ADD        RSP,0x20
        100011b0 5b              POP        RBX
        100011b1 5e              POP        RSI
        100011b2 5f              POP        RDI
        100011b3 c3              RET
                             LAB_100011b4                                    XREF[1]:     1000119b(j)  
        100011b4 48 89 d9        MOV        param_1,RBX
        100011b7 e8 c4 fe        CALL       FUN_10001080                                     undefined FUN_10001080(undefined
                 ff ff
                             LAB_100011bc                                    XREF[3]:     10001124(j), 10001131(j), 
                                                                                          10001147(j)  
        100011bc 31 db           XOR        EBX,EBX
        100011be 48 89 d8        MOV        RAX,RBX
        100011c1 48 83 c4 20     ADD        RSP,0x20
        100011c5 5b              POP        RBX
        100011c6 5e              POP        RSI
        100011c7 5f              POP        RDI
        100011c8 c3              RET
                             LAB_100011c9                                    XREF[1]:     10008040(*)  
        100011c9 0f 1f 80        NOP        dword ptr [RAX]
                 00 00 00 00
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             undefined __fastcall FUN_100011d0(longlong param_1)
             undefined         AL:1           <RETURN>
             longlong          RCX:8          param_1
                             FUN_100011d0                                    XREF[7]:     FUN_10004e50:10004f8b(c), 
                                                                                          FUN_100051d0:10005207(c), 
                                                                                          FUN_100052f0:100053a3(c), 
                                                                                          FUN_100052f0:100053b2(c), 
                                                                                          FUN_10005470:100054fd(c), 
                                                                                          FUN_100055a0:100055f4(c), 
                                                                                          10008048(*)  
        100011d0 53              PUSH       RBX
        100011d1 48 83 ec 20     SUB        RSP,0x20
        100011d5 48 89 cb        MOV        RBX,param_1
        100011d8 e8 23 47        CALL       FUN_10005900                                     undefined FUN_10005900(void)
                 00 00
        100011dd 48 85 db        TEST       RBX,RBX
        100011e0 74 04           JZ         LAB_100011e6
        100011e2 3c 02           CMP        AL,0x2
        100011e4 76 0a           JBE        LAB_100011f0
                             LAB_100011e6                                    XREF[1]:     100011e0(j)  
        100011e6 48 83 c4 20     ADD        RSP,0x20
        100011ea 5b              POP        RBX
        100011eb c3              RET
        100011ec 0f              ??         0Fh
        100011ed 1f              ??         1Fh
        100011ee 40              ??         40h    @
        100011ef 00              ??         00h
                             LAB_100011f0                                    XREF[1]:     100011e4(j)  
        100011f0 48 89 d9        MOV        param_1,RBX
        100011f3 ff 15 77        CALL       qword ptr [->NTOSKRNL.EXE::MmUnlockPages]        = 0000c314
                 af 00 00
        100011f9 48 89 d9        MOV        param_1,RBX
        100011fc 48 83 c4 20     ADD        RSP,0x20
        10001200 5b              POP        RBX
        10001201 e9 7a fe        JMP        FUN_10001080                                     undefined FUN_10001080(undefined
                 ff ff
                             -- Flow Override: CALL_RETURN (CALL_TERMINATOR)
                             LAB_10001206                                    XREF[1]:     1000804c(*)  
        10001206 66 2e 0f        NOP        word ptr CS:[RAX + RAX*0x1]
                 1f 84 00 
                 00 00 00 00
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             undefined8 __fastcall FUN_10001210(undefined8 param_1, u
             undefined8        RAX:8          <RETURN>
             undefined8        RCX:8          param_1
             undefined8        RDX:8          param_2
             undefined8        R8:8           param_3
             undefined8 *      R9:8           param_4
                             FUN_10001210                                    XREF[2]:     FUN_10001ad0:10001b34(c), 
                                                                                          10008054(*)  
        10001210 48 89 c8        MOV        RAX,param_1
        10001213 49 c7 01        MOV        qword ptr [param_4],0x0
                 00 00 00 00
        1000121a c3              RET
                             LAB_1000121b                                    XREF[1]:     10008058(*)  
        1000121b 0f 1f 44        NOP        dword ptr [RAX + RAX*0x1]
                 00 00
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             undefined __fastcall FUN_10001220(void)
             undefined         AL:1           <RETURN>
                             FUN_10001220                                    XREF[2]:     FUN_10001a60:10001a93(c), 
                                                                                          10008060(*)  
        10001220 c3              RET
                             LAB_10001221                                    XREF[1]:     10008064(*)  
        10001221 0f 1f 44        NOP        dword ptr [RAX + RAX*0x1]
                 00 00
        10001226 66 2e 0f        NOP        word ptr CS:[RAX + RAX*0x1]
                 1f 84 00 
                 00 00 00 00
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             undefined __fastcall FUN_10001230(undefined8 param_1, in
             undefined         AL:1           <RETURN>
             undefined8        RCX:8          param_1
             int               EDX:4          param_2
                             FUN_10001230                                    XREF[2]:     FUN_10001ad0:10001f52(c), 
                                                                                          1000806c(*)  
        10001230 45 31 c0        XOR        R8D,R8D
        10001233 48 63 d2        MOVSXD     param_2,param_2
        10001236 48 ff 25        JMP        qword ptr [->NTOSKRNL.EXE::MmMapIoSpace]
                 13 af 00 00
                             LAB_1000123d                                    XREF[1]:     10008070(*)  
        1000123d 0f 1f 00        NOP        dword ptr [RAX]
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             undefined __fastcall FUN_10001240(undefined8 param_1, in
             undefined         AL:1           <RETURN>
             undefined8        RCX:8          param_1
             int               EDX:4          param_2
                             FUN_10001240                                    XREF[2]:     FUN_10001a60:10001ac9(c), 
                                                                                          10008078(*)  
        10001240 48 63 d2        MOVSXD     param_2,param_2
        10001243 48 ff 25        JMP        qword ptr [->NTOSKRNL.EXE::MmUnmapIoSpace]
                 2e af 00 00
                             LAB_1000124a                                    XREF[1]:     1000807c(*)  
        1000124a 66 0f 1f        NOP        word ptr [RAX + RAX*0x1]
                 44 00 00
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             undefined8 __fastcall FUN_10001250(longlong param_1, int
             undefined8        RAX:8          <RETURN>
             longlong          RCX:8          param_1
             int               EDX:4          param_2
             longlong *        R8:8           param_3
                             FUN_10001250                                    XREF[3]:     FUN_100012a0:10001346(c), 
                                                                                          FUN_10001ad0:10001d76(c), 
                                                                                          10008084(*)  
        10001250 55              PUSH       RBP
        10001251 57              PUSH       RDI
        10001252 56              PUSH       RSI
        10001253 53              PUSH       RBX
        10001254 48 83 ec 28     SUB        RSP,0x28
        10001258 85 d2           TEST       param_2,param_2
        1000125a 48 89 ce        MOV        RSI,param_1
        1000125d 7e 2f           JLE        LAB_1000128e
        1000125f 8d 42 ff        LEA        EAX,[param_2 + -0x1]
        10001262 48 8b 3d        MOV        RDI,qword ptr [->NTOSKRNL.EXE::MmGetPhysicalAd   = 0000c29a
                 df ae 00 00
        10001269 4c 89 c3        MOV        RBX,param_3
        1000126c 49 8d 6c        LEA        RBP,[param_3 + RAX*0x8 + 0x8]
                 c0 08
                             LAB_10001271                                    XREF[1]:     1000128c(j)  
        10001271 48 89 f1        MOV        param_1,RSI
        10001274 48 83 c3 08     ADD        RBX,0x8
        10001278 48 81 c6        ADD        RSI,0x1000
                 00 10 00 00
        1000127f ff d7           CALL       RDI=>NTOSKRNL.EXE::MmGetPhysicalAddress
        10001281 48 c1 f8 0c     SAR        RAX,0xc
        10001285 48 89 43 f8     MOV        qword ptr [RBX + -0x8],RAX
        10001289 48 39 eb        CMP        RBX,RBP
        1000128c 75 e3           JNZ        LAB_10001271
                             LAB_1000128e                                    XREF[1]:     1000125d(j)  
        1000128e 31 c0           XOR        EAX,EAX
        10001290 48 83 c4 28     ADD        RSP,0x28
        10001294 5b              POP        RBX
        10001295 5e              POP        RSI
        10001296 5f              POP        RDI
        10001297 5d              POP        RBP
        10001298 c3              RET
                             LAB_10001299                                    XREF[1]:     10008088(*)  
        10001299 0f 1f 80        NOP        dword ptr [RAX]
                 00 00 00 00
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             void * __fastcall FUN_100012a0(int param_1, longlong * p
             void *            RAX:8          <RETURN>
             int               ECX:4          param_1
             longlong *        RDX:8          param_2
             longlong *        R8:8           param_3
             undefined4        Stack[-0x40]:4 local_40                                XREF[1]:     10001308(W)  
             undefined4        Stack[-0x48]:4 local_48                                XREF[1]:     100012fd(W)  
                             FUN_100012a0                                    XREF[3]:     FUN_10001ad0:10001b0c(c), 
                                                                                          FUN_10005010:1000502c(c), 
                                                                                          10008090(*)  
        100012a0 41 55           PUSH       R13
        100012a2 41 54           PUSH       R12
        100012a4 55              PUSH       RBP
        100012a5 57              PUSH       RDI                                              size_t _Size for memset
        100012a6 56              PUSH       RSI                                              int _Val for memset
        100012a7 53              PUSH       RBX                                              void * _Dst for memset
        100012a8 48 83 ec 38     SUB        RSP,0x38
        100012ac 89 cf           MOV        EDI,param_1
        100012ae 49 89 d4        MOV        R12,param_2
        100012b1 4d 89 c5        MOV        R13,param_3
        100012b4 e8 47 46        CALL       FUN_10005900                                     undefined FUN_10005900(void)
                 00 00
        100012b9 3c 01           CMP        AL,0x1
        100012bb 0f 87 b1        JA         LAB_10001372
                 00 00 00
        100012c1 89 fe           MOV        ESI,EDI
        100012c3 45 31 c0        XOR        param_3,param_3
        100012c6 31 c9           XOR        param_1,param_1
        100012c8 c1 e6 0c        SHL        ESI,0xc
        100012cb 48 c7 c2        MOV        param_2,-0x1
                 ff ff ff ff
        100012d2 48 63 ee        MOVSXD     RBP,ESI
        100012d5 49 89 e9        MOV        R9,RBP
        100012d8 ff 15 5a        CALL       qword ptr [->NTOSKRNL.EXE::MmAllocatePagesForM   = 0000c26c
                 ae 00 00
        100012de 48 85 c0        TEST       RAX,RAX
        100012e1 48 89 c3        MOV        RBX,RAX
        100012e4 0f 84 88        JZ         LAB_10001372
                 00 00 00
        100012ea 39 70 28        CMP        dword ptr [RAX + 0x28],ESI
        100012ed 75 71           JNZ        LAB_10001360
        100012ef 8b 05 0b        MOV        EAX,dword ptr [DAT_10006000]                     = 00000010h
                 4d 00 00
        100012f5 45 31 c9        XOR        R9D,R9D
        100012f8 45 31 c0        XOR        param_3,param_3
        100012fb 31 d2           XOR        param_2,param_2
        100012fd c7 44 24        MOV        dword ptr [RSP + local_48],0x0
                 20 00 00 
                 00 00
        10001305 48 89 d9        MOV        param_1,RBX
        10001308 89 44 24 28     MOV        dword ptr [RSP + local_40],EAX
        1000130c ff 15 46        CALL       qword ptr [->NTOSKRNL.EXE::MmMapLockedPagesSpe   = 0000c2c2
                 ae 00 00
        10001312 48 85 c0        TEST       RAX,RAX
        10001315 48 89 c6        MOV        RSI,RAX
        10001318 74 6a           JZ         LAB_10001384
        1000131a ba 04 00        MOV        param_2,0x4
                 00 00
        1000131f 48 89 d9        MOV        param_1,RBX
        10001322 ff 15 40        CALL       qword ptr [->NTOSKRNL.EXE::MmProtectMdlSystemA   = 0000c2f8
                 ae 00 00
        10001328 85 c0           TEST       EAX,EAX
        1000132a 78 34           JS         LAB_10001360
        1000132c 31 d2           XOR        param_2,param_2
        1000132e 49 89 e8        MOV        param_3,RBP
        10001331 48 89 f1        MOV        param_1,RSI
        10001334 e8 d3 46        CALL       NTOSKRNL.EXE::memset                             void * memset(void * _Dst, int _
                 00 00
        10001339 4d 85 e4        TEST       R12,R12
        1000133c 74 0d           JZ         LAB_1000134b
        1000133e 4d 89 e0        MOV        param_3,R12
        10001341 89 fa           MOV        param_2,EDI
        10001343 48 89 f1        MOV        param_1,RSI
        10001346 e8 05 ff        CALL       FUN_10001250                                     undefined8 FUN_10001250(longlong
                 ff ff
                             LAB_1000134b                                    XREF[1]:     1000133c(j)  
        1000134b 49 89 5d 00     MOV        qword ptr [R13],RBX
                             LAB_1000134f                                    XREF[1]:     10001396(j)  
        1000134f 48 89 f0        MOV        RAX,RSI
        10001352 48 83 c4 38     ADD        RSP,0x38
        10001356 5b              POP        RBX
        10001357 5e              POP        RSI
        10001358 5f              POP        RDI
        10001359 5d              POP        RBP
        1000135a 41 5c           POP        R12
        1000135c 41 5d           POP        R13
        1000135e c3              RET
        1000135f 90              ??         90h
                             LAB_10001360                                    XREF[2]:     100012ed(j), 1000132a(j)  
        10001360 48 89 d9        MOV        param_1,RBX
        10001363 ff 15 d7        CALL       qword ptr [->NTOSKRNL.EXE::MmFreePagesFromMdl]   = 0000c284
                 ad 00 00
        10001369 48 89 d9        MOV        param_1,RBX
        1000136c ff 15 8e        CALL       qword ptr [->NTOSKRNL.EXE::ExFreePool]           = 0000c1e0
                 ad 00 00
                             LAB_10001372                                    XREF[2]:     100012bb(j), 100012e4(j)  
        10001372 31 f6           XOR        ESI,ESI
        10001374 48 89 f0        MOV        RAX,RSI
        10001377 48 83 c4 38     ADD        RSP,0x38
        1000137b 5b              POP        RBX
        1000137c 5e              POP        RSI
        1000137d 5f              POP        RDI
        1000137e 5d              POP        RBP
        1000137f 41 5c           POP        R12
        10001381 41 5d           POP        R13
        10001383 c3              RET
                             LAB_10001384                                    XREF[1]:     10001318(j)  
        10001384 48 89 d9        MOV        param_1,RBX
        10001387 ff 15 b3        CALL       qword ptr [->NTOSKRNL.EXE::MmFreePagesFromMdl]   = 0000c284
                 ad 00 00
        1000138d 48 89 d9        MOV        param_1,RBX
        10001390 ff 15 6a        CALL       qword ptr [->NTOSKRNL.EXE::ExFreePool]           = 0000c1e0
                 ad 00 00
        10001396 eb b7           JMP        LAB_1000134f
                             LAB_10001398                                    XREF[1]:     10008094(*)  
        10001398 0f 1f 84        NOP        dword ptr [RAX + RAX*0x1]
                 00 00 00 
                 00 00
                             LAB_100013a0                                    XREF[3]:     nxeng_init:1000594e(*), 
                                                                                          10007070(*), 1000809c(*)  
        100013a0 48 83 ec 28     SUB        RSP,0x28
        100013a4 48 89 d1        MOV        RCX,RDX
        100013a7 48 c7 42        MOV        qword ptr [RDX + 0x38],0x0
                 38 00 00 
                 00 00
        100013af c7 42 30        MOV        dword ptr [RDX + 0x30],0x0
                 00 00 00 00
        100013b6 31 d2           XOR        EDX,EDX
        100013b8 ff 15 72        CALL       qword ptr [->NTOSKRNL.EXE::IofCompleteRequest]   = 0000c256
                 ad 00 00
        100013be 31 c0           XOR        EAX,EAX
        100013c0 48 83 c4 28     ADD        RSP,0x28
        100013c4 c3              RET
                             LAB_100013c5                                    XREF[1]:     100080a0(*)  
        100013c5 90              NOP
        100013c6 66 2e 0f        NOP        word ptr CS:[RAX + RAX*0x1]
                 1f 84 00 
                 00 00 00 00
                             LAB_100013d0                                    XREF[3]:     nxeng_init:10005959(*), 
                                                                                          10007080(*), 100080a8(*)  
        100013d0 56              PUSH       RSI
        100013d1 53              PUSH       RBX
        100013d2 48 83 ec 28     SUB        RSP,0x28
        100013d6 48 8b b2        MOV        RSI,qword ptr [RDX + 0xb8]
                 b8 00 00 00
        100013dd 48 89 d3        MOV        RBX,RDX
        100013e0 48 8b 46 30     MOV        RAX,qword ptr [RSI + 0x30]
        100013e4 48 8b 48 18     MOV        RCX,qword ptr [RAX + 0x18]
        100013e8 48 85 c9        TEST       RCX,RCX
        100013eb 74 11           JZ         LAB_100013fe
        100013ed e8 6e 06        CALL       FUN_10001a60                                     undefined FUN_10001a60(longlong 
                 00 00
        100013f2 48 8b 46 30     MOV        RAX,qword ptr [RSI + 0x30]
        100013f6 48 c7 40        MOV        qword ptr [RAX + 0x18],0x0
                 18 00 00 
                 00 00
                             LAB_100013fe                                    XREF[1]:     100013eb(j)  
        100013fe 48 c7 43        MOV        qword ptr [RBX + 0x38],0x0
                 38 00 00 
                 00 00
        10001406 c7 43 30        MOV        dword ptr [RBX + 0x30],0x0
                 00 00 00 00
        1000140d 31 d2           XOR        EDX,EDX
        1000140f 48 89 d9        MOV        RCX,RBX
        10001412 ff 15 18        CALL       qword ptr [->NTOSKRNL.EXE::IofCompleteRequest]   = 0000c256
                 ad 00 00
        10001418 31 c0           XOR        EAX,EAX
        1000141a 48 83 c4 28     ADD        RSP,0x28
        1000141e 5b              POP        RBX
        1000141f 5e              POP        RSI
        10001420 c3              RET
                             LAB_10001421                                    XREF[1]:     100080ac(*)  
        10001421 0f 1f 44        NOP        dword ptr [RAX + RAX*0x1]
                 00 00
        10001426 66 2e 0f        NOP        word ptr CS:[RAX + RAX*0x1]
                 1f 84 00 
                 00 00 00 00
                             LAB_10001430                                    XREF[3]:     nxeng_init:10005967(*), 
                                                                                          10007060(*), 100080b4(*)  
        10001430 41 57           PUSH       R15
        10001432 41 56           PUSH       R14
        10001434 41 55           PUSH       R13
        10001436 41 54           PUSH       R12
        10001438 55              PUSH       RBP
        10001439 57              PUSH       RDI
        1000143a 56              PUSH       RSI
        1000143b 53              PUSH       RBX
        1000143c 48 83 ec 38     SUB        RSP,0x38
        10001440 48 8b b2        MOV        RSI,qword ptr [RDX + 0xb8]
                 b8 00 00 00
        10001447 48 89 d3        MOV        RBX,RDX
        1000144a 4c 8b 63 18     MOV        R12,qword ptr [RBX + 0x18]
        1000144e 8b 46 18        MOV        EAX,dword ptr [RSI + 0x18]
        10001451 8b 56 10        MOV        EDX,dword ptr [RSI + 0x10]
        10001454 3d 04 80        CMP        EAX,0x228004
                 22 00
        10001459 74 4a           JZ         LAB_100014a5
        1000145b 48 8b 4e 30     MOV        RCX,qword ptr [RSI + 0x30]
        1000145f 45 31 ed        XOR        R13D,R13D
        10001462 bf 08 00        MOV        EDI,0xc0000008
                 00 c0
        10001467 48 8b 69 18     MOV        RBP,qword ptr [RCX + 0x18]
        1000146b 48 85 ed        TEST       RBP,RBP
        1000146e 74 10           JZ         LAB_10001480
        10001470 48 b9 43        MOV        RCX,0x48562d4d41474943
                 49 47 41 
                 4d 2d 56 48
        1000147a 48 39 4d 00     CMP        qword ptr [RBP],RCX
        1000147e 74 70           JZ         LAB_100014f0
                             LAB_10001480                                    XREF[8]:     1000146e(j), 10001534(j), 
                                                                                          100015ed(j), 1000161b(j), 
                                                                                          1000164c(j), 10001739(j), 
                                                                                          1000177e(j), 1000178a(j)  
        10001480 4c 89 6b 38     MOV        qword ptr [RBX + 0x38],R13
        10001484 89 7b 30        MOV        dword ptr [RBX + 0x30],EDI
        10001487 31 d2           XOR        EDX,EDX
        10001489 48 89 d9        MOV        RCX,RBX
        1000148c ff 15 9e        CALL       qword ptr [->NTOSKRNL.EXE::IofCompleteRequest]   = 0000c256
                 ac 00 00
                             LAB_10001492                                    XREF[1]:     100014eb(j)  
        10001492 89 f8           MOV        EAX,EDI
        10001494 48 83 c4 38     ADD        RSP,0x38
        10001498 5b              POP        RBX
        10001499 5e              POP        RSI
        1000149a 5f              POP        RDI
        1000149b 5d              POP        RBP
        1000149c 41 5c           POP        R12
        1000149e 41 5d           POP        R13
        100014a0 41 5e           POP        R14
        100014a2 41 5f           POP        R15
        100014a4 c3              RET
                             LAB_100014a5                                    XREF[1]:     10001459(j)  
        100014a5 4d 85 e4        TEST       R12,R12
        100014a8 74 26           JZ         LAB_100014d0
        100014aa 83 fa 03        CMP        EDX,0x3
        100014ad 76 21           JBE        LAB_100014d0
        100014af 41 8b 0c 24     MOV        ECX,dword ptr [R12]
        100014b3 bf 9a 00        MOV        EDI,0xc000009a
                 00 c0
        100014b8 e8 13 06        CALL       FUN_10001ad0                                     undefined8 * FUN_10001ad0(int pa
                 00 00
        100014bd 48 85 c0        TEST       RAX,RAX
        100014c0 74 13           JZ         LAB_100014d5
        100014c2 48 8b 56 30     MOV        RDX,qword ptr [RSI + 0x30]
        100014c6 31 ff           XOR        EDI,EDI
        100014c8 48 89 42 18     MOV        qword ptr [RDX + 0x18],RAX
        100014cc eb 07           JMP        LAB_100014d5
        100014ce 66              ??         66h    f
        100014cf 90              ??         90h
                             LAB_100014d0                                    XREF[2]:     100014a8(j), 100014ad(j)  
        100014d0 bf 0d 00        MOV        EDI,0xc000000d
                 00 c0
                             LAB_100014d5                                    XREF[2]:     100014c0(j), 100014cc(j)  
        100014d5 48 c7 43        MOV        qword ptr [RBX + 0x38],0x0
                 38 00 00 
                 00 00
        100014dd 89 7b 30        MOV        dword ptr [RBX + 0x30],EDI
        100014e0 31 d2           XOR        EDX,EDX
        100014e2 48 89 d9        MOV        RCX,RBX
        100014e5 ff 15 45        CALL       qword ptr [->NTOSKRNL.EXE::IofCompleteRequest]   = 0000c256
                 ac 00 00
        100014eb eb a5           JMP        LAB_10001492
        100014ed 0f              ??         0Fh
        100014ee 1f              ??         1Fh
        100014ef 00              ??         00h
                             LAB_100014f0                                    XREF[1]:     1000147e(j)  
        100014f0 3d 08 80        CMP        EAX,0x228008
                 22 00
        100014f5 0f 84 f7        JZ         LAB_100015f2
                 00 00 00
        100014fb 3d 0c 80        CMP        EAX,0x22800c
                 22 00
        10001500 0f 84 1a        JZ         LAB_10001620
                 01 00 00
        10001506 3d 10 80        CMP        EAX,0x228010
                 22 00
        1000150b 0f 84 40        JZ         LAB_10001651
                 01 00 00
        10001511 3d 14 c0        CMP        EAX,0xc07fc014
                 7f c0
        10001516 8b 4e 08        MOV        ECX,dword ptr [RSI + 0x8]
        10001519 0f 84 71        JZ         LAB_10001690
                 01 00 00
        1000151f 3d 18 c0        CMP        EAX,0xc07fc018
                 7f c0
        10001524 0f 84 16        JZ         LAB_10001740
                 02 00 00
        1000152a 3d 1c 40        CMP        EAX,0x22401c
                 22 00
        1000152f bf 10 00        MOV        EDI,0xc0000010
                 00 c0
        10001534 0f 85 46        JNZ        LAB_10001480
                 ff ff ff
        1000153a 4d 85 e4        TEST       R12,R12
        1000153d 0f 84 01        JZ         LAB_10001644
                 01 00 00
        10001543 83 f9 43        CMP        ECX,0x43
        10001546 0f 86 f8        JBE        LAB_10001644
                 00 00 00
        1000154c 48 89 e9        MOV        RCX,RBP
        1000154f e8 3c 03        CALL       FUN_10001890                                     undefined8 FUN_10001890(longlong
                 00 00
        10001554 85 c0           TEST       EAX,EAX
        10001556 0f 88 e8        JS         LAB_10001644
                 00 00 00
        1000155c 48 8b 85        MOV        RAX,qword ptr [RBP + 0xe0]
                 e0 00 00 00
        10001563 41 c7 04        MOV        dword ptr [R12],0x40
                 24 40 00 
                 00 00
        1000156b 41 bd 44        MOV        R13D,0x44
                 00 00 00
        10001571 49 89 44        MOV        qword ptr [R12 + 0x4],RAX
                 24 04
        10001576 48 8b 85        MOV        RAX,qword ptr [RBP + 0xf0]
                 f0 00 00 00
        1000157d 49 89 44        MOV        qword ptr [R12 + 0xc],RAX
                 24 0c
        10001582 48 8b 85        MOV        RAX,qword ptr [RBP + 0x380]
                 80 03 00 00
        10001589 49 89 44        MOV        qword ptr [R12 + 0x14],RAX
                 24 14
        1000158e 8b 45 28        MOV        EAX,dword ptr [RBP + 0x28]
        10001591 41 c7 44        MOV        dword ptr [R12 + 0x40],0x1400
                 24 40 00 
                 14 00 00
        1000159a 85 c0           TEST       EAX,EAX
        1000159c 41 0f b6        MOVZX      EAX,byte ptr [R12 + 0x1c]
                 44 24 1c
        100015a2 0f 95 c2        SETNZ      DL
        100015a5 31 ff           XOR        EDI,EDI
        100015a7 83 e0 fe        AND        EAX,0xfffffffe
        100015aa 09 d0           OR         EAX,EDX
        100015ac 41 88 44        MOV        byte ptr [R12 + 0x1c],AL
                 24 1c
        100015b1 b8 00 f0        MOV        EAX,0x8003f000
                 03 80
        100015b6 48 8b 55 58     MOV        RDX,qword ptr [RBP + 0x58]
        100015ba 49 89 44        MOV        qword ptr [R12 + 0x30],RAX
                 24 30
        100015bf 48 8b 45 60     MOV        RAX,qword ptr [RBP + 0x60]
        100015c3 49 89 54        MOV        qword ptr [R12 + 0x20],RDX
                 24 20
        100015c8 29 d0           SUB        EAX,EDX
        100015ca 41 89 44        MOV        dword ptr [R12 + 0x38],EAX
                 24 38
        100015cf 48 8b 05        MOV        RAX,qword ptr [PTR_DAT_10007040]                 = 10006018
                 6a 5a 00 00
        100015d6 48 8b 00        MOV        RAX=>DAT_10006018,qword ptr [RAX]                = 0000000010002B00h
        100015d9 49 89 44        MOV        qword ptr [R12 + 0x28],RAX=>LAB_10002b00
                 24 28
        100015de 48 8b 05        MOV        RAX,qword ptr [PTR_DAT_10007050]                 = 10006010
                 6b 5a 00 00
        100015e5 48 8b 00        MOV        RAX=>DAT_10006010,qword ptr [RAX]                = 0000000000002140h
        100015e8 41 89 44        MOV        dword ptr [R12 + 0x3c],EAX
                 24 3c
        100015ed e9 8e fe        JMP        LAB_10001480
                 ff ff
                             LAB_100015f2                                    XREF[1]:     100014f5(j)  
        100015f2 4d 85 e4        TEST       R12,R12
        100015f5 74 4d           JZ         LAB_10001644
        100015f7 83 fa 17        CMP        EDX,0x17
        100015fa 76 48           JBE        LAB_10001644
        100015fc 4d 8b 4c        MOV        R9,qword ptr [R12 + 0x10]
                 24 10
        10001601 4d 8b 44        MOV        R8,qword ptr [R12 + 0x8]
                 24 08
        10001606 48 89 e9        MOV        RCX,RBP
        10001609 49 8b 14 24     MOV        RDX,qword ptr [R12]
        1000160d e8 de 3c        CALL       FUN_100052f0                                     undefined8 FUN_100052f0(longlong
                 00 00
        10001612 85 c0           TEST       EAX,EAX
        10001614 78 2e           JS         LAB_10001644
                             LAB_10001616                                    XREF[3]:     10001642(j), 1000168a(j), 
                                                                                          1000179f(j)  
        10001616 45 31 ed        XOR        R13D,R13D
        10001619 31 ff           XOR        EDI,EDI
        1000161b e9 60 fe        JMP        LAB_10001480
                 ff ff
                             LAB_10001620                                    XREF[1]:     10001500(j)  
        10001620 4d 85 e4        TEST       R12,R12
        10001623 74 1f           JZ         LAB_10001644
        10001625 83 fa 07        CMP        EDX,0x7
        10001628 76 1a           JBE        LAB_10001644
        1000162a 49 8b 14 24     MOV        RDX,qword ptr [R12]
        1000162e 48 89 e9        MOV        RCX,RBP
        10001631 48 83 fa ff     CMP        RDX,-0x1
        10001635 0f 84 48        JZ         LAB_10001783
                 01 00 00
        1000163b e8 30 3e        CALL       FUN_10005470                                     int FUN_10005470(longlong param_
                 00 00
        10001640 85 c0           TEST       EAX,EAX
        10001642 79 d2           JNS        LAB_10001616
                             LAB_10001644                                    XREF[17]:    1000153d(j), 10001546(j), 
                                                                                          10001556(j), 100015f5(j), 
                                                                                          100015fa(j), 10001614(j), 
                                                                                          10001623(j), 10001628(j), 
                                                                                          10001654(j), 10001659(j), 
                                                                                          1000168c(j), 100016a4(j), 
                                                                                          100016a9(j), 1000174e(j), 
                                                                                          10001757(j), 10001770(j), 
                                                                                          100017a5(j)  
        10001644 45 31 ed        XOR        R13D,R13D
        10001647 bf 01 00        MOV        EDI,0xc0000001
                 00 c0
        1000164c e9 2f fe        JMP        LAB_10001480
                 ff ff
                             LAB_10001651                                    XREF[1]:     1000150b(j)  
        10001651 4d 85 e4        TEST       R12,R12
        10001654 74 ee           JZ         LAB_10001644
        10001656 83 fa 1b        CMP        EDX,0x1b
        10001659 76 e9           JBE        LAB_10001644
        1000165b 49 8b 04 24     MOV        RAX,qword ptr [R12]
        1000165f 49 8b 54        MOV        RDX,qword ptr [R12 + 0x14]
                 24 14
        10001664 4d 8b 4c        MOV        R9,qword ptr [R12 + 0xc]
                 24 0c
        10001669 48 83 f8 ff     CMP        RAX,-0x1
        1000166d 0f 84 1c        JZ         LAB_1000178f
                 01 00 00
        10001673 45 8b 44        MOV        R8D,dword ptr [R12 + 0x8]
                 24 08
        10001678 48 89 e9        MOV        RCX,RBP
        1000167b 48 89 54        MOV        qword ptr [RSP + 0x20],RDX
                 24 20
        10001680 48 89 c2        MOV        RDX,RAX
        10001683 e8 f8 3f        CALL       FUN_10005680                                     undefined8 FUN_10005680(longlong
                 00 00
        10001688 85 c0           TEST       EAX,EAX
        1000168a 79 8a           JNS        LAB_10001616
        1000168c eb b6           JMP        LAB_10001644
        1000168e 66              ??         66h    f
        1000168f 90              ??         90h
                             LAB_10001690                                    XREF[1]:     10001519(j)  
        10001690 81 fa 8f        CMP        EDX,0x38f
                 03 00 00
        10001696 0f 96 c2        SETBE      DL
        10001699 81 f9 8f        CMP        ECX,0x38f
                 03 00 00
        1000169f 0f 96 c0        SETBE      AL
        100016a2 08 c2           OR         DL,AL
        100016a4 75 9e           JNZ        LAB_10001644
        100016a6 4d 85 e4        TEST       R12,R12
        100016a9 74 99           JZ         LAB_10001644
        100016ab 49 8b 04 24     MOV        RAX,qword ptr [R12]
        100016af 4c 8d ad        LEA        R13,[RBP + 0x440]
                 40 04 00 00
        100016b6 48 8d bd        LEA        RDI,[RBP + 0x448]
                 48 04 00 00
        100016bd 4c 89 e6        MOV        RSI,R12
        100016c0 48 83 e7 f8     AND        RDI,-0x8
        100016c4 48 89 85        MOV        qword ptr [RBP + 0x440],RAX
                 40 04 00 00
        100016cb 49 8b 84        MOV        RAX,qword ptr [R12 + 0x388]
                 24 88 03 
                 00 00
        100016d3 48 89 85        MOV        qword ptr [RBP + 0x7c8],RAX
                 c8 07 00 00
        100016da 4c 89 e8        MOV        RAX,R13
        100016dd 48 29 f8        SUB        RAX,RDI
        100016e0 8d 88 90        LEA        ECX,[RAX + 0x390]
                 03 00 00
        100016e6 48 29 c6        SUB        RSI,RAX
        100016e9 c1 e9 03        SHR        ECX,0x3
        100016ec f3 48 a5        MOVSQ.REP  RDI,RSI
        100016ef 48 89 e9        MOV        RCX,RBP
        100016f2 49 8d 7c        LEA        RDI,[R12 + 0x8]
                 24 08
        100016f7 4c 89 ee        MOV        RSI,R13
        100016fa 41 bd 90        MOV        R13D,0x390
                 03 00 00
        10001700 48 83 e7 f8     AND        RDI,-0x8
        10001704 e8 97 08        CALL       FUN_10001fa0                                     undefined4 FUN_10001fa0(longlong
                 00 00
        10001709 48 8b 85        MOV        RAX,qword ptr [RBP + 0x440]
                 40 04 00 00
        10001710 49 89 04 24     MOV        qword ptr [R12],RAX
        10001714 48 8b 85        MOV        RAX,qword ptr [RBP + 0x7c8]
                 c8 07 00 00
        1000171b 49 89 84        MOV        qword ptr [R12 + 0x388],RAX
                 24 88 03 
                 00 00
        10001723 49 29 fc        SUB        R12,RDI
        10001726 41 8d 8c        LEA        ECX,[R12 + 0x390]
                 24 90 03 
                 00 00
        1000172e 4c 29 e6        SUB        RSI,R12
        10001731 c1 e9 03        SHR        ECX,0x3
        10001734 f3 48 a5        MOVSQ.REP  RDI,RSI
        10001737 31 ff           XOR        EDI,EDI
        10001739 e9 42 fd        JMP        LAB_10001480
                 ff ff
        1000173e 66              ??         66h    f
        1000173f 90              ??         90h
                             LAB_10001740                                    XREF[1]:     10001524(j)  
        10001740 83 fa 0f        CMP        EDX,0xf
        10001743 0f 96 c2        SETBE      DL
        10001746 83 f9 0f        CMP        ECX,0xf
        10001749 0f 96 c0        SETBE      AL
        1000174c 08 c2           OR         DL,AL
        1000174e 0f 85 f0        JNZ        LAB_10001644
                 fe ff ff
        10001754 4d 85 e4        TEST       R12,R12
        10001757 0f 84 e7        JZ         LAB_10001644
                 fe ff ff
        1000175d 49 8b 14 24     MOV        RDX,qword ptr [R12]
        10001761 4d 8d 44        LEA        R8,[R12 + 0x8]
                 24 08
        10001766 48 89 e9        MOV        RCX,RBP
        10001769 e8 d2 3f        CALL       FUN_10005740                                     undefined8 FUN_10005740(longlong
                 00 00
        1000176e 85 c0           TEST       EAX,EAX
        10001770 0f 88 ce        JS         LAB_10001644
                 fe ff ff
        10001776 41 bd 10        MOV        R13D,0x10
                 00 00 00
        1000177c 31 ff           XOR        EDI,EDI
        1000177e e9 fd fc        JMP        LAB_10001480
                 ff ff
                             LAB_10001783                                    XREF[1]:     10001635(j)  
        10001783 e8 18 3e        CALL       FUN_100055a0                                     undefined FUN_100055a0(longlong 
                 00 00
        10001788 31 ff           XOR        EDI,EDI
        1000178a e9 f1 fc        JMP        LAB_10001480
                 ff ff
                             LAB_1000178f                                    XREF[1]:     1000166d(j)  
        1000178f 49 89 d0        MOV        R8,RDX
        10001792 48 89 e9        MOV        RCX,RBP
        10001795 4c 89 ca        MOV        RDX,R9
        10001798 e8 53 3f        CALL       FUN_100056f0                                     undefined8 FUN_100056f0(longlong
                 00 00
        1000179d 85 c0           TEST       EAX,EAX
        1000179f 0f 89 71        JNS        LAB_10001616
                 fe ff ff
        100017a5 e9 9a fe        JMP        LAB_10001644
                 ff ff
                             DAT_100017aa                                    XREF[1]:     100080b8(*)  
        100017aa 66              ??         66h    f
        100017ab 0f              ??         0Fh
        100017ac 1f              ??         1Fh
        100017ad 44              ??         44h    D
        100017ae 00              ??         00h
        100017af 00              ??         00h
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             undefined __fastcall FUN_100017b0(void)
             undefined         AL:1           <RETURN>
             undefined4        Stack[-0x120   local_120                               XREF[1]:     10001812(R)  
             undefined4        Stack[-0x124   local_124                               XREF[1]:     100017e4(R)  
             undefined4        Stack[-0x128   local_128                               XREF[4]:     100017bf(*), 
                                                                                                   100017c7(W), 
                                                                                                   100017cf(*), 
                                                                                                   100017d4(*)  
                             FUN_100017b0                                    XREF[2]:     nxeng_init:10005932(c), 
                                                                                          100080c0(*)  
        100017b0 57              PUSH       RDI
        100017b1 48 81 ec        SUB        RSP,0x140
                 40 01 00 00
        100017b8 31 c0           XOR        EAX,EAX
        100017ba b9 22 00        MOV        ECX,0x22
                 00 00
        100017bf 48 8d 7c        LEA        RDI=>local_128,[RSP + 0x20]
                 24 20
        100017c4 f3 48 ab        STOSQ.REP  RDI
        100017c7 c7 44 24        MOV        dword ptr [RSP + local_128],0x114
                 20 14 01 
                 00 00
        100017cf 48 8d 4c        LEA        RCX=>local_128,[RSP + 0x20]
                 24 20
        100017d4 c7 07 00        MOV        dword ptr [RDI]=>local_128,0x0
                 00 00 00
        100017da ff 15 b0        CALL       qword ptr [->NTOSKRNL.EXE::RtlGetVersion]        = 0000c35c
                 a9 00 00
        100017e0 85 c0           TEST       EAX,EAX
        100017e2 78 1b           JS         LAB_100017ff
        100017e4 83 7c 24        CMP        dword ptr [RSP + local_124],0x6
                 24 06
        100017e9 76 25           JBE        LAB_10001810
                             LAB_100017eb                                    XREF[1]:     10001817(j)  
        100017eb 81 0d 0b        OR         dword ptr [DAT_10006000],0x40000000              = 00000010h
                 48 00 00 
                 00 00 00 40
        100017f5 c7 05 01        MOV        dword ptr [DAT_1000a000],0x200                   = ??
                 88 00 00 
                 00 02 00 00
                             LAB_100017ff                                    XREF[3]:     100017e2(j), 10001810(j), 
                                                                                          10001819(j)  
        100017ff e8 dc 12        CALL       FUN_10002ae0                                     undefined8 FUN_10002ae0(void)
                 00 00
        10001804 48 81 c4        ADD        RSP,0x140
                 40 01 00 00
        1000180b 5f              POP        RDI
        1000180c c3              RET
        1000180d 0f              ??         0Fh
        1000180e 1f              ??         1Fh
        1000180f 00              ??         00h
                             LAB_10001810                                    XREF[1]:     100017e9(j)  
        10001810 75 ed           JNZ        LAB_100017ff
        10001812 83 7c 24        CMP        dword ptr [RSP + local_120],0x1
                 28 01
        10001817 77 d2           JA         LAB_100017eb
        10001819 eb e4           JMP        LAB_100017ff
                             LAB_1000181b                                    XREF[1]:     100080c4(*)  
        1000181b 0f 1f 44        NOP        dword ptr [RAX + RAX*0x1]
                 00 00
                             **************************************************************
                             *                                                            *
                             *  THUNK FUNCTION                                            *
                             **************************************************************
                             thunk undefined __fastcall thunk_FUN_10002af0(void)
                               Thunked-Function: FUN_10002af0
             undefined         AL:1           <RETURN>
                             thunk_FUN_10002af0                              XREF[3]:     100057f5(c), 
                                                                                          nxeng_init:10005985(c), 
                                                                                          100080cc(*)  
        10001820 e9 cb 12        JMP        FUN_10002af0
                 00 00
                             DAT_10001825                                    XREF[1]:     100080d0(*)  
        10001825 90 90 90        align      align(11)
                 90 90 90 
                 90 90 90 
        10001830 66              ??         66h    f
        10001831 2e              ??         2Eh    .
        10001832 0f              ??         0Fh
        10001833 1f              ??         1Fh
        10001834 84              ??         84h
        10001835 00              ??         00h
        10001836 00              ??         00h
        10001837 00              ??         00h
        10001838 00              ??         00h
        10001839 00              ??         00h
        1000183a 66              ??         66h    f
        1000183b 0f              ??         0Fh
        1000183c 1f              ??         1Fh
        1000183d 44              ??         44h    D
        1000183e 00              ??         00h
        1000183f 00              ??         00h
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             ulonglong __fastcall FUN_10001840(int * param_1, ulonglo
             ulonglong         RAX:8          <RETURN>
             int *             RCX:8          param_1
             ulonglong *       RDX:8          param_2
             uint              R8D:4          param_3
             uint              R9D:4          param_4
                             FUN_10001840                                    XREF[8]:     FUN_10001fa0:1000247b(c), 
                                                                                          FUN_10001fa0:1000248c(c), 
                                                                                          FUN_10001fa0:1000249d(c), 
                                                                                          FUN_10001fa0:100024ae(c), 
                                                                                          FUN_10001fa0:100024bf(c), 
                                                                                          FUN_10001fa0:100024d0(c), 
                                                                                          FUN_10001fa0:100024e1(c), 
                                                                                          100080d8(*)  
        10001840 45 0f a3 c1     BT         param_4,param_3
        10001844 73 20           JNC        LAB_10001866
        10001846 8b 01           MOV        EAX,dword ptr [param_1]
        10001848 85 c0           TEST       EAX,EAX
        1000184a 75 24           JNZ        LAB_10001870
        1000184c 48 8b 02        MOV        RAX,qword ptr [param_2]
        1000184f 48 85 c0        TEST       RAX,RAX
        10001852 74 12           JZ         LAB_10001866
        10001854 42 8d 14        LEA        param_2,[0xbc + param_3*0x4]
                 85 bc 00 
                 00 00
        1000185c 48 63 d2        MOVSXD     param_2,param_2
        1000185f 81 24 90        AND        dword ptr [RAX + param_2*0x4],0xfffeffff
                 ff ff fe ff
                             LAB_10001866                                    XREF[2]:     10001844(j), 10001852(j)  
        10001866 c3              RET
        10001867 66              ??         66h    f
        10001868 0f              ??         0Fh
        10001869 1f              ??         1Fh
        1000186a 84              ??         84h
        1000186b 00              ??         00h
        1000186c 00              ??         00h
        1000186d 00              ??         00h
        1000186e 00              ??         00h
        1000186f 00              ??         00h
                             LAB_10001870                                    XREF[1]:     1000184a(j)  
        10001870 41 81 c0        ADD        param_3,0x82f
                 2f 08 00 00
        10001877 49 63 c8        MOVSXD     param_1,param_3
        1000187a 0f 32           RDMSR
        1000187c 31 d2           XOR        param_2,param_2
        1000187e 48 25 ff        AND        RAX,-0x10001
                 ff fe ff
        10001884 0f 30           WRMSR
        10001886 c3              RET
                             LAB_10001887                                    XREF[1]:     100080dc(*)  
        10001887 66 0f 1f        NOP        word ptr [RAX + RAX*0x1]
                 84 00 00 
                 00 00 00
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             undefined8 __fastcall FUN_10001890(longlong param_1)
             undefined8        RAX:8          <RETURN>
             longlong          RCX:8          param_1
                             FUN_10001890                                    XREF[3]:     1000154f(c), 
                                                                                          FUN_10001ad0:10001b48(c), 
                                                                                          100080e4(*)  
        10001890 53              PUSH       RBX
        10001891 49 89 c8        MOV        R8,param_1
        10001894 0f 20 c0        MOV        RAX,CR0
        10001897 48 89 81        MOV        qword ptr [param_1 + 0xe0],RAX
                 e0 00 00 00
        1000189e 0f 20 e0        MOV        RAX,CR4
        100018a1 45 31 d2        XOR        R10D,R10D
        100018a4 48 89 81        MOV        qword ptr [param_1 + 0xf0],RAX
                 f0 00 00 00
        100018ab 44 89 d0        MOV        EAX,R10D
        100018ae 0f a2           CPUID
        100018b0 81 f9 63        CMP        param_1,0x444d4163
                 41 4d 44
        100018b6 41 0f 94 c1     SETZ       R9B
        100018ba 81 fa 65        CMP        EDX,0x69746e65
                 6e 74 69
        100018c0 0f 94 c0        SETZ       AL
        100018c3 41 21 c1        AND        R9D,EAX
        100018c6 81 fb 41        CMP        EBX,0x68747541
                 75 74 68
        100018cc 0f 94 c0        SETZ       AL
        100018cf 41 21 c1        AND        R9D,EAX
        100018d2 b8 01 00        MOV        EAX,0x1
                 00 00
        100018d7 0f a2           CPUID
        100018d9 89 d0           MOV        EAX,EDX
        100018db 41 89 cb        MOV        R11D,param_1
        100018de b9 1b 00        MOV        param_1,0x1b
                 00 00
        100018e3 c1 e8 09        SHR        EAX,0x9
        100018e6 83 e0 01        AND        EAX,0x1
        100018e9 41 89 40 30     MOV        dword ptr [R8 + 0x30],EAX
        100018ed 89 d0           MOV        EAX,EDX
        100018ef c1 ea 18        SHR        EDX,0x18
        100018f2 c1 e8 0b        SHR        EAX,0xb
        100018f5 83 e2 01        AND        EDX,0x1
        100018f8 83 e0 01        AND        EAX,0x1
        100018fb 41 89 50 20     MOV        dword ptr [R8 + 0x20],EDX
        100018ff 41 89 40 18     MOV        dword ptr [R8 + 0x18],EAX
        10001903 0f 32           RDMSR
        10001905 48 89 c1        MOV        param_1,RAX
        10001908 b8 00 00        MOV        EAX,0x80000000
                 00 80
        1000190d 48 c1 e9 0a     SHR        param_1,0xa
        10001911 83 e1 01        AND        param_1,0x1
        10001914 41 81 e3        AND        R11D,0x200000
                 00 00 20 00
        1000191b 41 0f 44 ca     CMOVZ      param_1,R10D
        1000191f 41 89 48 38     MOV        dword ptr [R8 + 0x38],param_1
        10001923 0f a2           CPUID
        10001925 3d 00 00        CMP        EAX,0x80000000
                 00 80
        1000192a 76 34           JBE        LAB_10001960
        1000192c b8 01 00        MOV        EAX,0x80000001
                 00 80
        10001931 0f a2           CPUID
        10001933 f7 c2 00        TEST       EDX,0x20100000
                 00 10 20
        10001939 74 4a           JZ         LAB_10001985
        1000193b 45 84 c9        TEST       R9B,R9B
        1000193e 41 c7 40        MOV        dword ptr [R8 + 0x10],0x1
                 10 01 00 
                 00 00
        10001946 74 4c           JZ         LAB_10001994
        10001948 81 e2 00        AND        EDX,0x2000000
                 00 00 02
        1000194e 74 08           JZ         LAB_10001958
                             LAB_10001950                                    XREF[1]:     10001990(j)  
        10001950 41 c7 40        MOV        dword ptr [R8 + 0x8],0x1
                 08 01 00 
                 00 00
                             LAB_10001958                                    XREF[3]:     1000194e(j), 10001988(j), 
                                                                                          10001992(j)  
        10001958 41 8b 40 10     MOV        EAX,dword ptr [R8 + 0x10]
        1000195c 85 c0           TEST       EAX,EAX
        1000195e 75 34           JNZ        LAB_10001994
                             LAB_10001960                                    XREF[2]:     1000192a(j), 100019a9(j)  
        10001960 41 f6 80        TEST       byte ptr [R8 + 0xf2],0x10
                 f2 00 00 
                 00 10
        10001968 b8 01 00        MOV        EAX,0x1
                 00 00
        1000196d 75 0e           JNZ        LAB_1000197d
        1000196f 49 8b 80        MOV        RAX,qword ptr [R8 + 0x380]
                 80 03 00 00
        10001976 48 c1 e8 0b     SHR        RAX,0xb
        1000197a 83 e0 01        AND        EAX,0x1
                             LAB_1000197d                                    XREF[1]:     1000196d(j)  
        1000197d 41 89 40 28     MOV        dword ptr [R8 + 0x28],EAX
        10001981 31 c0           XOR        EAX,EAX
        10001983 5b              POP        RBX
        10001984 c3              RET
                             LAB_10001985                                    XREF[1]:     10001939(j)  
        10001985 45 84 c9        TEST       R9B,R9B
        10001988 74 ce           JZ         LAB_10001958
        1000198a 81 e2 00        AND        EDX,0x2000000
                 00 00 02
        10001990 75 be           JNZ        LAB_10001950
        10001992 eb c4           JMP        LAB_10001958
                             LAB_10001994                                    XREF[2]:     10001946(j), 1000195e(j)  
        10001994 b9 80 00        MOV        param_1,0xc0000080
                 00 c0
        10001999 0f 32           RDMSR
        1000199b 48 c1 e2 20     SHL        RDX,0x20
        1000199f 48 09 c2        OR         RDX,RAX
        100019a2 49 89 90        MOV        qword ptr [R8 + 0x380],RDX
                 80 03 00 00
        100019a9 eb b5           JMP        LAB_10001960
                             LAB_100019ab                                    XREF[1]:     100080e8(*)  
        100019ab 0f 1f 44        NOP        dword ptr [RAX + RAX*0x1]
                 00 00
                             LAB_100019b0                                    XREF[1]:     100080f0(*)  
        100019b0 48 8b 05        MOV        RAX,qword ptr [DAT_10006018]                     = 0000000010002B00h
                 61 46 00 00
        100019b7 48 8d 84        LEA        RAX,[RAX + RDX*0x1 + -0x10001000]
                 10 00 f0 
                 ff ef
        100019bf 48 89 01        MOV        qword ptr [RCX],RAX
        100019c2 c3              RET
                             LAB_100019c3                                    XREF[1]:     100080f4(*)  
        100019c3 0f 1f 00        NOP        dword ptr [RAX]
        100019c6 66 2e 0f        NOP        word ptr CS:[RAX + RAX*0x1]
                 1f 84 00 
                 00 00 00 00
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             undefined __fastcall FUN_100019d0(longlong param_1, long
             undefined         AL:1           <RETURN>
             longlong          RCX:8          param_1
             longlong *        RDX:8          param_2
                             FUN_100019d0                                    XREF[2]:     FUN_10001ad0:10001b9e(c), 
                                                                                          100080fc(*)  
        100019d0 48 8b 05        MOV        RAX,qword ptr [DAT_10006018]                     = 0000000010002B00h
                 41 46 00 00
        100019d7 4c 8b 02        MOV        R8,qword ptr [param_2]
        100019da 48 2d 00        SUB        RAX,LAB_10001000
                 10 00 10
        100019e0 49 01 c0        ADD        R8,RAX
        100019e3 4c 89 81        MOV        qword ptr [param_1 + 0x88],R8
                 88 00 00 00
        100019ea 4c 8b 42 08     MOV        R8,qword ptr [param_2 + 0x8]
        100019ee 49 01 c0        ADD        R8,RAX
        100019f1 4c 89 81        MOV        qword ptr [param_1 + 0x90],R8
                 90 00 00 00
        100019f8 4c 8b 42 10     MOV        R8,qword ptr [param_2 + 0x10]
        100019fc 49 01 c0        ADD        R8,RAX
        100019ff 4c 89 81        MOV        qword ptr [param_1 + 0x98],R8
                 98 00 00 00
        10001a06 4c 8b 42 18     MOV        R8,qword ptr [param_2 + 0x18]
        10001a0a 49 01 c0        ADD        R8,RAX
        10001a0d 4c 89 81        MOV        qword ptr [param_1 + 0xa0],R8
                 a0 00 00 00
        10001a14 4c 8b 42 20     MOV        R8,qword ptr [param_2 + 0x20]
        10001a18 49 01 c0        ADD        R8,RAX
        10001a1b 4c 89 81        MOV        qword ptr [param_1 + 0xa8],R8
                 a8 00 00 00
        10001a22 4c 8b 42 28     MOV        R8,qword ptr [param_2 + 0x28]
        10001a26 49 01 c0        ADD        R8,RAX
        10001a29 4c 89 81        MOV        qword ptr [param_1 + 0xb0],R8
                 b0 00 00 00
        10001a30 4c 8b 42 30     MOV        R8,qword ptr [param_2 + 0x30]
        10001a34 49 01 c0        ADD        R8,RAX
        10001a37 4c 89 81        MOV        qword ptr [param_1 + 0xb8],R8
                 b8 00 00 00
        10001a3e 4c 8b 42 38     MOV        R8,qword ptr [param_2 + 0x38]
        10001a42 49 01 c0        ADD        R8,RAX
        10001a45 4c 89 81        MOV        qword ptr [param_1 + 0xc0],R8
                 c0 00 00 00
        10001a4c 48 03 42 40     ADD        RAX,qword ptr [param_2 + 0x40]
        10001a50 48 89 81        MOV        qword ptr [param_1 + 0xc8],RAX
                 c8 00 00 00
        10001a57 c3              RET
                             LAB_10001a58                                    XREF[1]:     10008100(*)  
        10001a58 0f 1f 84        NOP        dword ptr [RAX + RAX*0x1]
                 00 00 00 
                 00 00
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             undefined __fastcall FUN_10001a60(longlong param_1)
             undefined         AL:1           <RETURN>
             longlong          RCX:8          param_1
                             FUN_10001a60                                    XREF[3]:     100013ed(c), 
                                                                                          FUN_10001ad0:10001f30(c), 
                                                                                          10008108(*)  
        10001a60 55              PUSH       RBP
        10001a61 57              PUSH       RDI
        10001a62 56              PUSH       RSI
        10001a63 53              PUSH       RBX
        10001a64 48 83 ec 28     SUB        RSP,0x28
        10001a68 48 8b 69 68     MOV        RBP,qword ptr [param_1 + 0x68]
        10001a6c 48 8b 79 70     MOV        RDI,qword ptr [param_1 + 0x70]
        10001a70 48 89 cb        MOV        RBX,param_1
        10001a73 48 8b b1        MOV        RSI,qword ptr [param_1 + 0x80]
                 80 00 00 00
        10001a7a 48 8b 49 40     MOV        param_1,qword ptr [param_1 + 0x40]
        10001a7e 48 85 c9        TEST       param_1,param_1
        10001a81 75 3d           JNZ        LAB_10001ac0
                             LAB_10001a83                                    XREF[1]:     10001ace(j)  
        10001a83 48 89 d9        MOV        param_1,RBX
        10001a86 e8 45 37        CALL       FUN_100051d0                                     undefined FUN_100051d0(longlong 
                 00 00
        10001a8b 48 8b 53 78     MOV        RDX,qword ptr [RBX + 0x78]
        10001a8f 48 8b 4b 58     MOV        param_1,qword ptr [RBX + 0x58]
        10001a93 e8 88 f7        CALL       FUN_10001220                                     undefined FUN_10001220(void)
                 ff ff
        10001a98 48 85 f6        TEST       RSI,RSI
        10001a9b 74 08           JZ         LAB_10001aa5
        10001a9d 48 89 f1        MOV        param_1,RSI
        10001aa0 e8 db f5        CALL       FUN_10001080                                     undefined FUN_10001080(undefined
                 ff ff
                             LAB_10001aa5                                    XREF[1]:     10001a9b(j)  
        10001aa5 48 89 ea        MOV        RDX,RBP
        10001aa8 48 89 f9        MOV        param_1,RDI
        10001aab 48 83 c4 28     ADD        RSP,0x28
        10001aaf 5b              POP        RBX
        10001ab0 5e              POP        RSI
        10001ab1 5f              POP        RDI
        10001ab2 5d              POP        RBP
        10001ab3 e9 08 f6        JMP        FUN_100010c0                                     undefined FUN_100010c0(undefined
                 ff ff
                             -- Flow Override: CALL_RETURN (CALL_TERMINATOR)
        10001ab8 0f              ??         0Fh
        10001ab9 1f              ??         1Fh
        10001aba 84              ??         84h
        10001abb 00              ??         00h
        10001abc 00              ??         00h
        10001abd 00              ??         00h
        10001abe 00              ??         00h
        10001abf 00              ??         00h
                             LAB_10001ac0                                    XREF[1]:     10001a81(j)  
        10001ac0 4c 8b 43 48     MOV        R8,qword ptr [RBX + 0x48]
        10001ac4 ba 00 10        MOV        EDX,0x1000
                 00 00
        10001ac9 e8 72 f7        CALL       FUN_10001240                                     undefined FUN_10001240(undefined
                 ff ff
        10001ace eb b3           JMP        LAB_10001a83
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             undefined8 * __fastcall FUN_10001ad0(int param_1)
             undefined8 *      RAX:8          <RETURN>
             int               ECX:4          param_1
             undefined8        Stack[-0x40]:8 local_40                                XREF[2]:     10001b1d(*), 
                                                                                                   10001b65(R)  
             undefined8        Stack[-0x48]:8 local_48                                XREF[4]:     10001ae5(W), 
                                                                                                   10001aff(*), 
                                                                                                   10001b7c(R), 
                                                                                                   10001f86(R)  
                             FUN_10001ad0                                    XREF[3]:     100014b8(c), 1000810c(*), 
                                                                                          10008114(*)  
        10001ad0 41 56           PUSH       R14
        10001ad2 41 55           PUSH       R13
        10001ad4 41 54           PUSH       R12
        10001ad6 55              PUSH       RBP
        10001ad7 57              PUSH       RDI
        10001ad8 56              PUSH       RSI
        10001ad9 53              PUSH       RBX
        10001ada 48 83 ec 30     SUB        RSP,0x30
        10001ade 89 ce           MOV        ESI,param_1
        10001ae0 b9 28 00        MOV        param_1,0x28
                 00 00
        10001ae5 48 c7 44        MOV        qword ptr [RSP + local_48],0x0
                 24 20 00 
                 00 00 00
        10001aee e8 5d f5        CALL       FUN_10001050                                     void * FUN_10001050(int param_1)
                 ff ff
        10001af3 48 85 c0        TEST       RAX,RAX
        10001af6 48 89 c3        MOV        RBX,RAX
        10001af9 0f 84 66        JZ         LAB_10001f65
                 04 00 00
        10001aff 4c 8d 44        LEA        R8=>local_48,[RSP + 0x20]
                 24 20
        10001b04 48 89 c2        MOV        RDX,RAX
        10001b07 b9 05 00        MOV        param_1,0x5
                 00 00
        10001b0c e8 8f f7        CALL       FUN_100012a0                                     void * FUN_100012a0(int param_1,
                 ff ff
        10001b11 48 85 c0        TEST       RAX,RAX
        10001b14 48 89 c5        MOV        RBP,RAX
        10001b17 0f 84 55        JZ         LAB_10001f72
                 04 00 00
        10001b1d 4c 8d 4c        LEA        R9=>local_40,[RSP + 0x28]
                 24 28
        10001b22 49 b8 00        MOV        R8,-0x100000000000
                 00 00 00 
                 00 f0 ff ff
        10001b2c ba 00 50        MOV        EDX,0x5000
                 00 00
        10001b31 48 89 c1        MOV        param_1,RAX
        10001b34 e8 d7 f6        CALL       FUN_10001210                                     undefined8 FUN_10001210(undefine
                 ff ff
        10001b39 48 85 c0        TEST       RAX,RAX
        10001b3c 48 89 c7        MOV        RDI,RAX
        10001b3f 0f 84 39        JZ         LAB_10001f7e
                 04 00 00
        10001b45 48 89 c1        MOV        param_1,RAX
        10001b48 e8 43 fd        CALL       FUN_10001890                                     undefined8 FUN_10001890(longlong
                 ff ff
        10001b4d 48 b8 43        MOV        RAX,0x48562d4d41474943
                 49 47 41 
                 4d 2d 56 48
        10001b57 48 89 9f        MOV        qword ptr [RDI + 0x80],RBX
                 80 00 00 00
        10001b5e 48 89 6f 70     MOV        qword ptr [RDI + 0x70],RBP
        10001b62 48 89 07        MOV        qword ptr [RDI],RAX
        10001b65 48 8b 44        MOV        RAX,qword ptr [RSP + local_40]
                 24 28
        10001b6a 48 89 f9        MOV        param_1,RDI
        10001b6d 48 89 7f 58     MOV        qword ptr [RDI + 0x58],RDI
        10001b71 31 db           XOR        EBX,EBX
        10001b73 bd a0 00        MOV        EBP,0xa0
                 00 00
        10001b78 48 89 47 78     MOV        qword ptr [RDI + 0x78],RAX
        10001b7c 48 8b 44        MOV        RAX,qword ptr [RSP + local_48]
                 24 20
        10001b81 48 89 47 68     MOV        qword ptr [RDI + 0x68],RAX
        10001b85 48 8d 87        LEA        RAX,[RDI + 0x5000]
                 00 50 00 00
        10001b8c 48 89 47 60     MOV        qword ptr [RDI + 0x60],RAX
        10001b90 48 8b 05        MOV        RAX,qword ptr [DAT_10006018]                     = 0000000010002B00h
                 81 44 00 00
        10001b97 48 8d 90        LEA        RDX,[RAX + 0x10e0]=>DAT_10003be0                 = 40h    @
                 e0 10 00 00
        10001b9e e8 2d fe        CALL       FUN_100019d0                                     undefined FUN_100019d0(longlong 
                 ff ff
        10001ba3 48 8b 87        MOV        RAX,qword ptr [RDI + 0x90]
                 90 00 00 00
        10001baa 41 bb 90        MOV        R11D,0x90
                 00 00 00
        10001bb0 66 89 9f        MOV        word ptr [RDI + 0x388],BX
                 88 03 00 00
        10001bb7 66 44 89        MOV        word ptr [RDI + 0x808],R11W
                 9f 08 08 
                 00 00
        10001bbf 4c 8b 5f 58     MOV        R11,qword ptr [RDI + 0x58]
        10001bc3 48 8d 9f        LEA        RBX,[RDI + 0x2400]
                 00 24 00 00
        10001bca 66 89 af        MOV        word ptr [RDI + 0x390],BP
                 90 03 00 00
        10001bd1 c7 87 ac        MOV        dword ptr [RDI + 0x20ac],0x0
                 20 00 00 
                 00 00 00 00
        10001bdb 4c 8d 97        LEA        R10,[RDI + 0x33f0]
                 f0 33 00 00
        10001be2 48 89 87        MOV        qword ptr [RDI + 0x800],RAX
                 00 08 00 00
        10001be9 48 8b 87        MOV        RAX,qword ptr [RDI + 0xa0]
                 a0 00 00 00
        10001bf0 41 b9 fe        MOV        R9D,0xfffffffe
                 ff ff ff
        10001bf6 48 89 87        MOV        qword ptr [RDI + 0x7f0],RAX
                 f0 07 00 00
        10001bfd 48 b8 ff        MOV        RAX,0xaf9b000000ffff
                 ff 00 00 
                 00 9b af 00
        10001c07 48 89 87        MOV        qword ptr [RDI + 0x2090],RAX
                 90 20 00 00
        10001c0e 48 b8 ff        MOV        RAX,0xaf93000000ffff
                 ff 00 00 
                 00 93 af 00
        10001c18 48 89 87        MOV        qword ptr [RDI + 0x2098],RAX
                 98 20 00 00
        10001c1f 49 8d 83        LEA        RAX,[R11 + 0x3c0]
                 c0 03 00 00
        10001c26 89 c2           MOV        EDX,EAX
        10001c28 48 89 c1        MOV        param_1,RAX
        10001c2b c1 e2 10        SHL        EDX,0x10
        10001c2e 48 c1 e9 10     SHR        param_1,0x10
        10001c32 83 ca 67        OR         EDX,0x67
        10001c35 0f b6 c9        MOVZX      param_1,param_1
        10001c38 89 97 a0        MOV        dword ptr [RDI + 0x20a0],EDX
                 20 00 00
        10001c3e 89 c2           MOV        EDX,EAX
        10001c40 48 c1 e8 20     SHR        RAX,0x20
        10001c44 81 e2 00        AND        EDX,0xff000000
                 00 00 ff
        10001c4a 89 87 a8        MOV        dword ptr [RDI + 0x20a8],EAX
                 20 00 00
        10001c50 31 c0           XOR        EAX,EAX
        10001c52 80 ce 89        OR         DH,0x89
        10001c55 09 ca           OR         EDX,param_1
        10001c57 48 8b 8f        MOV        param_1,qword ptr [RDI + 0xc8]
                 c8 00 00 00
        10001c5e 89 97 a4        MOV        dword ptr [RDI + 0x20a4],EDX
                 20 00 00
        10001c64 48 89 da        MOV        RDX,RBX
        10001c67 eb 1c           JMP        LAB_10001c85
        10001c69 0f              ??         0Fh
        10001c6a 1f              ??         1Fh
        10001c6b 80              ??         80h
        10001c6c 00              ??         00h
        10001c6d 00              ??         00h
        10001c6e 00              ??         00h
        10001c6f 00              ??         00h
                             LAB_10001c70                                    XREF[1]:     10001cba(j)  
        10001c70 41 83 f9 02     CMP        R9D,0x2
        10001c74 19 c0           SBB        EAX,EAX
        10001c76 48 83 c1 10     ADD        param_1,0x10
        10001c7a 48 83 c2 10     ADD        RDX,0x10
        10001c7e 83 e0 03        AND        EAX,0x3
        10001c81 41 83 c1 01     ADD        R9D,0x1
                             LAB_10001c85                                    XREF[1]:     10001c67(j)  
        10001c85 44 0f b7 c1     MOVZX      R8D,param_1
        10001c89 c1 e0 0d        SHL        EAX,0xd
        10001c8c c7 42 0c        MOV        dword ptr [RDX + 0xc],0x0
                 00 00 00 00
        10001c93 41 81 c8        OR         R8D,0x900000
                 00 00 90 00
        10001c9a 80 cc 8e        OR         AH,0x8e
        10001c9d 44 89 02        MOV        dword ptr [RDX],R8D
        10001ca0 41 89 c8        MOV        R8D,param_1
        10001ca3 66 45 31 c0     XOR        R8W,R8W
        10001ca7 44 09 c0        OR         EAX,R8D
        10001caa 89 42 04        MOV        dword ptr [RDX + 0x4],EAX
        10001cad 48 89 c8        MOV        RAX,param_1
        10001cb0 48 c1 e8 20     SHR        RAX,0x20
        10001cb4 4c 39 d2        CMP        RDX,R10
        10001cb7 89 42 08        MOV        dword ptr [RDX + 0x8],EAX
        10001cba 75 b4           JNZ        LAB_10001c70
        10001cbc b8 00 f4        MOV        EAX,0x8003f400
                 03 80
        10001cc1 49 81 c3        ADD        R11,0x5000
                 00 50 00 00
        10001cc8 41 b8 ff        MOV        R8D,0xfff
                 0f 00 00
        10001cce 48 89 87        MOV        qword ptr [RDI + 0x3a2],RAX
                 a2 03 00 00
        10001cd5 41 b9 ff        MOV        R9D,0x3ff
                 03 00 00
        10001cdb 48 2d 00        SUB        RAX,0x400
                 04 00 00
        10001ce1 41 ba 00        MOV        R10D,0xffff8000
                 80 ff ff
        10001ce7 66 44 89        MOV        word ptr [RDI + 0x3a0],R8W
                 87 a0 03 
                 00 00
        10001cef 66 44 89        MOV        word ptr [RDI + 0x3b0],R9W
                 8f b0 03 
                 00 00
        10001cf7 48 89 87        MOV        qword ptr [RDI + 0x3b2],RAX
                 b2 03 00 00
        10001cfe 66 44 89        MOV        word ptr [RDI + 0x426],R10W
                 97 26 04 
                 00 00
        10001d06 89 f2           MOV        EDX,ESI
        10001d08 4c 89 9f        MOV        qword ptr [RDI + 0x3c4],R11
                 c4 03 00 00
        10001d0f 48 89 f9        MOV        param_1,RDI
        10001d12 4c 8b a7        MOV        R12,qword ptr [RDI + 0x80]
                 80 00 00 00
        10001d19 e8 d2 33        CALL       FUN_100050f0                                     undefined8 FUN_100050f0(longlong
                 00 00
        10001d1e 85 c0           TEST       EAX,EAX
        10001d20 0f 88 05        JS         LAB_10001f2b
                 02 00 00
        10001d26 48 8b 05        MOV        RAX,qword ptr [DAT_10006018]                     = 0000000010002B00h
                 eb 42 00 00
        10001d2d 48 8b 15        MOV        RDX,qword ptr [DAT_10006010]                     = 0000000000002140h
                 dc 42 00 00
        10001d34 4c 8d ac        LEA        R13,[RAX + RDX*0x1 + 0xfff]
                 10 ff 0f 
                 00 00
        10001d3c 48 89 c6        MOV        RSI,RAX
        10001d3f 48 81 e6        AND        RSI,-0x1000
                 00 f0 ff ff
        10001d46 49 81 e5        AND        R13,-0x1000
                 00 f0 ff ff
        10001d4d 49 29 f5        SUB        R13,RSI
        10001d50 49 c1 ed 0c     SHR        R13,0xc
        10001d54 42 8d 0c        LEA        param_1,[R13*0x8]
                 ed 00 00 
                 00 00
        10001d5c e8 ef f2        CALL       FUN_10001050                                     void * FUN_10001050(int param_1)
                 ff ff
        10001d61 48 85 c0        TEST       RAX,RAX
        10001d64 49 89 c6        MOV        R14,RAX
        10001d67 0f 84 be        JZ         LAB_10001f2b
                 01 00 00
        10001d6d 49 89 c0        MOV        R8,RAX
        10001d70 44 89 ea        MOV        EDX,R13D
        10001d73 48 89 f1        MOV        param_1,RSI
        10001d76 e8 d5 f4        CALL       FUN_10001250                                     undefined8 FUN_10001250(longlong
                 ff ff
        10001d7b 85 c0           TEST       EAX,EAX
        10001d7d 0f 88 a0        JS         LAB_10001f23
                 01 00 00
        10001d83 45 85 ed        TEST       R13D,R13D
        10001d86 7e 45           JLE        LAB_10001dcd
        10001d88 41 8d 45 ff     LEA        EAX,[R13 + -0x1]
        10001d8c 4c 89 f5        MOV        RBP,R14
        10001d8f 48 c1 e0 0c     SHL        RAX,0xc
        10001d93 4c 8d ac        LEA        R13,[RSI + RAX*0x1 + offset LAB_10004fff+1]
                 06 00 10 
                 00 00
        10001d9b 0f 1f 44        NOP        dword ptr [RAX + RAX*0x1]
                 00 00
                             LAB_10001da0                                    XREF[1]:     10001dcb(j)  
        10001da0 4c 8b 45 00     MOV        R8,qword ptr [RBP]
        10001da4 41 b9 03        MOV        R9D,0x103
                 01 00 00
        10001daa 48 89 f2        MOV        RDX=>DAT_10003000,RSI                            = 6Ah    j
        10001dad 48 89 f9        MOV        param_1,RDI
        10001db0 e8 db 34        CALL       FUN_10005290                                     undefined8 FUN_10005290(longlong
                 00 00
        10001db5 85 c0           TEST       EAX,EAX
        10001db7 0f 88 66        JS         LAB_10001f23
                 01 00 00
        10001dbd 48 81 c6        ADD        RSI,0x1000
                 00 10 00 00
        10001dc4 48 83 c5 08     ADD        RBP,0x8
        10001dc8 49 39 f5        CMP        R13,RSI
        10001dcb 75 d3           JNZ        LAB_10001da0
                             LAB_10001dcd                                    XREF[1]:     10001d86(j)  
        10001dcd 4c 89 f1        MOV        param_1,R14
        10001dd0 4c 89 e5        MOV        RBP,R12
        10001dd3 e8 a8 f2        CALL       FUN_10001080                                     undefined FUN_10001080(undefined
                 ff ff
        10001dd8 48 8b 77 58     MOV        RSI,qword ptr [RDI + 0x58]
        10001ddc 48 8b 47 60     MOV        RAX,qword ptr [RDI + 0x60]
        10001de0 48 29 f0        SUB        RAX,RSI
        10001de3 48 c1 e8 0c     SHR        RAX,0xc
        10001de7 85 c0           TEST       EAX,EAX
        10001de9 7e 40           JLE        LAB_10001e2b
        10001deb 83 e8 01        SUB        EAX,0x1
        10001dee 48 c1 e0 0c     SHL        RAX,0xc
        10001df2 4c 8d ac        LEA        R13,[RSI + RAX*0x1 + 0x1000]
                 06 00 10 
                 00 00
                             LAB_10001dfa                                    XREF[1]:     10001e25(j)  
        10001dfa 4d 8b 04 24     MOV        R8,qword ptr [R12]
        10001dfe 41 b9 03        MOV        R9D,0x103
                 01 00 00
        10001e04 48 89 f2        MOV        RDX,RSI
        10001e07 48 89 f9        MOV        param_1,RDI
        10001e0a e8 81 34        CALL       FUN_10005290                                     undefined8 FUN_10005290(longlong
                 00 00
        10001e0f 85 c0           TEST       EAX,EAX
        10001e11 0f 88 14        JS         LAB_10001f2b
                 01 00 00
        10001e17 48 81 c6        ADD        RSI,0x1000
                 00 10 00 00
        10001e1e 49 83 c4 08     ADD        R12,0x8
        10001e22 4c 39 ee        CMP        RSI,R13
        10001e25 75 d3           JNZ        LAB_10001dfa
        10001e27 48 8b 77 58     MOV        RSI,qword ptr [RDI + 0x58]
                             LAB_10001e2b                                    XREF[1]:     10001de9(j)  
        10001e2b 48 8d 87        LEA        RAX,[RDI + 0x2000]
                 00 20 00 00
        10001e32 41 b9 03        MOV        R9D,0x103
                 01 00 00
        10001e38 ba 00 f0        MOV        EDX,0x8003f000
                 03 80
        10001e3d 48 89 f9        MOV        param_1,RDI
        10001e40 48 29 f0        SUB        RAX,RSI
        10001e43 48 c1 e8 0c     SHR        RAX,0xc
        10001e47 48 98           CDQE
        10001e49 4c 8b 44        MOV        R8,qword ptr [RBP + RAX*0x8]
                 c5 00
        10001e4e e8 3d 34        CALL       FUN_10005290                                     undefined8 FUN_10005290(longlong
                 00 00
        10001e53 85 c0           TEST       EAX,EAX
        10001e55 0f 88 d0        JS         LAB_10001f2b
                 00 00 00
        10001e5b 48 89 d8        MOV        RAX,RBX
        10001e5e 48 2b 47 58     SUB        RAX,qword ptr [RDI + 0x58]
        10001e62 41 b9 03        MOV        R9D,0x103
                 01 00 00
        10001e68 ba 00 f0        MOV        EDX,0x8003f000
                 03 80
        10001e6d 48 89 f9        MOV        param_1,RDI
        10001e70 48 c1 e8 0c     SHR        RAX,0xc
        10001e74 48 98           CDQE
        10001e76 4c 8b 44        MOV        R8,qword ptr [RBP + RAX*0x8]
                 c5 00
        10001e7b 48 8d 1c        LEA        RBX,[RAX*0x8]
                 c5 00 00 
                 00 00
        10001e83 e8 08 34        CALL       FUN_10005290                                     undefined8 FUN_10005290(longlong
                 00 00
        10001e88 85 c0           TEST       EAX,EAX
        10001e8a 0f 88 9b        JS         LAB_10001f2b
                 00 00 00
        10001e90 4c 8b 44        MOV        R8,qword ptr [RBP + RBX*0x1 + 0x8]
                 1d 08
        10001e95 41 b9 03        MOV        R9D,0x103
                 01 00 00
        10001e9b ba 00 00        MOV        EDX,0x80040000
                 04 80
        10001ea0 48 89 f9        MOV        param_1,RDI
        10001ea3 e8 e8 33        CALL       FUN_10005290                                     undefined8 FUN_10005290(longlong
                 00 00
        10001ea8 85 c0           TEST       EAX,EAX
        10001eaa 78 7f           JS         LAB_10001f2b
        10001eac 48 8d 87        LEA        RAX,[RDI + 0x1000]
                 00 10 00 00
        10001eb3 48 2b 47 58     SUB        RAX,qword ptr [RDI + 0x58]
        10001eb7 8b 4f 30        MOV        param_1,dword ptr [RDI + 0x30]
        10001eba 48 c1 e8 0c     SHR        RAX,0xc
        10001ebe 48 8b 44        MOV        RAX,qword ptr [RBP + RAX*0x8]
                 c5 00
        10001ec3 48 c1 e0 0c     SHL        RAX,0xc
        10001ec7 85 c9           TEST       param_1,param_1
        10001ec9 48 89 87        MOV        qword ptr [RDI + 0x810],RAX
                 10 08 00 00
        10001ed0 74 35           JZ         LAB_10001f07
        10001ed2 b9 1b 00        MOV        param_1,0x1b
                 00 00
        10001ed7 0f 32           RDMSR
        10001ed9 f6 c4 08        TEST       AH,0x8
        10001edc 74 29           JZ         LAB_10001f07
        10001ede 8b 57 38        MOV        EDX,dword ptr [RDI + 0x38]
        10001ee1 85 d2           TEST       EDX,EDX
        10001ee3 74 5b           JZ         LAB_10001f40
        10001ee5 b9 03 08        MOV        param_1,0x803
                 00 00
        10001eea 0f 32           RDMSR
        10001eec 48 c1 e8 10     SHR        RAX,0x10
        10001ef0 0f b6 c0        MOVZX      EAX,AL
        10001ef3 89 47 50        MOV        dword ptr [RDI + 0x50],EAX
                             LAB_10001ef6                                    XREF[2]:     10001f63(j), 10001f70(j)  
        10001ef6 83 f8 02        CMP        EAX,0x2
        10001ef9 7e 3c           JLE        LAB_10001f37
        10001efb 83 f8 06        CMP        EAX,0x6
        10001efe 7e 07           JLE        LAB_10001f07
        10001f00 c7 47 50        MOV        dword ptr [RDI + 0x50],0x6
                 06 00 00 00
                             LAB_10001f07                                    XREF[4]:     10001ed0(j), 10001edc(j), 
                                                                                          10001efe(j), 10001f3e(j)  
        10001f07 c7 87 28        MOV        dword ptr [RDI + 0x428],0xffffffff
                 04 00 00 
                 ff ff ff ff
                             LAB_10001f11                                    XREF[4]:     10001f35(j), 10001f67(j), 
                                                                                          10001f7c(j), 10001f93(j)  
        10001f11 48 89 f8        MOV        RAX,RDI
        10001f14 48 83 c4 30     ADD        RSP,0x30
        10001f18 5b              POP        RBX
        10001f19 5e              POP        RSI
        10001f1a 5f              POP        RDI
        10001f1b 5d              POP        RBP
        10001f1c 41 5c           POP        R12
        10001f1e 41 5d           POP        R13
        10001f20 41 5e           POP        R14
        10001f22 c3              RET
                             LAB_10001f23                                    XREF[2]:     10001d7d(j), 10001db7(j)  
        10001f23 4c 89 f1        MOV        param_1,R14
        10001f26 e8 55 f1        CALL       FUN_10001080                                     undefined FUN_10001080(undefined
                 ff ff
                             LAB_10001f2b                                    XREF[6]:     10001d20(j), 10001d67(j), 
                                                                                          10001e11(j), 10001e55(j), 
                                                                                          10001e8a(j), 10001eaa(j)  
        10001f2b 48 89 f9        MOV        param_1,RDI
        10001f2e 31 ff           XOR        EDI,EDI
        10001f30 e8 2b fb        CALL       FUN_10001a60                                     undefined FUN_10001a60(longlong 
                 ff ff
        10001f35 eb da           JMP        LAB_10001f11
                             LAB_10001f37                                    XREF[1]:     10001ef9(j)  
        10001f37 c7 47 50        MOV        dword ptr [RDI + 0x50],0x3
                 03 00 00 00
        10001f3e eb c7           JMP        LAB_10001f07
                             LAB_10001f40                                    XREF[1]:     10001ee3(j)  
        10001f40 48 25 00        AND        RAX,-0x1000
                 f0 ff ff
        10001f46 4c 8d 47 48     LEA        R8,[RDI + 0x48]
        10001f4a ba 00 10        MOV        EDX,0x1000
                 00 00
        10001f4f 48 89 c1        MOV        param_1,RAX
        10001f52 e8 d9 f2        CALL       FUN_10001230                                     undefined FUN_10001230(undefined
                 ff ff
        10001f57 48 85 c0        TEST       RAX,RAX
        10001f5a 48 89 47 40     MOV        qword ptr [RDI + 0x40],RAX
        10001f5e 75 09           JNZ        LAB_10001f69
        10001f60 8b 47 50        MOV        EAX,dword ptr [RDI + 0x50]
        10001f63 eb 91           JMP        LAB_10001ef6
                             LAB_10001f65                                    XREF[1]:     10001af9(j)  
        10001f65 31 ff           XOR        EDI,EDI
        10001f67 eb a8           JMP        LAB_10001f11
                             LAB_10001f69                                    XREF[1]:     10001f5e(j)  
        10001f69 0f b6 40 32     MOVZX      EAX,byte ptr [RAX + 0x32]
        10001f6d 89 47 50        MOV        dword ptr [RDI + 0x50],EAX
        10001f70 eb 84           JMP        LAB_10001ef6
                             LAB_10001f72                                    XREF[1]:     10001b17(j)  
        10001f72 48 89 d9        MOV        param_1,RBX
        10001f75 31 ff           XOR        EDI,EDI
        10001f77 e8 04 f1        CALL       FUN_10001080                                     undefined FUN_10001080(undefined
                 ff ff
        10001f7c eb 93           JMP        LAB_10001f11
                             LAB_10001f7e                                    XREF[1]:     10001b3f(j)  
        10001f7e 48 89 d9        MOV        param_1,RBX
        10001f81 e8 fa f0        CALL       FUN_10001080                                     undefined FUN_10001080(undefined
                 ff ff
        10001f86 48 8b 54        MOV        RDX,qword ptr [RSP + local_48]
                 24 20
        10001f8b 48 89 e9        MOV        param_1,RBP
        10001f8e e8 2d f1        CALL       FUN_100010c0                                     undefined FUN_100010c0(undefined
                 ff ff
        10001f93 e9 79 ff        JMP        LAB_10001f11
                 ff ff
                             LAB_10001f98                                    XREF[1]:     10008118(*)  
        10001f98 0f 1f 84        NOP        dword ptr [RAX + RAX*0x1]
                 00 00 00 
                 00 00
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             undefined4 __fastcall FUN_10001fa0(longlong param_1)
             undefined4        EAX:4          <RETURN>
             longlong          RCX:8          param_1
                             FUN_10001fa0                                    XREF[2]:     10001704(c), 10008120(*)  
        10001fa0 41 56           PUSH       R14
        10001fa2 41 55           PUSH       R13
        10001fa4 41 54           PUSH       R12
        10001fa6 55              PUSH       RBP
        10001fa7 57              PUSH       RDI
        10001fa8 56              PUSH       RSI
        10001fa9 53              PUSH       RBX
        10001faa 48 83 ec 20     SUB        RSP,0x20
        10001fae 48 8b 41 58     MOV        RAX,qword ptr [param_1 + 0x58]
        10001fb2 49 89 ca        MOV        R10,param_1
        10001fb5 48 89 80        MOV        qword ptr [RAX + 0x4f28],RAX
                 28 4f 00 00
        10001fbc 48 c7 80        MOV        qword ptr [RAX + 0x4f20],0x0
                 20 4f 00 
                 00 00 00 
        10001fc7 48 05 18        ADD        RAX,0x4f18
                 4f 00 00
        10001fcd 48 8b 89        MOV        param_1,qword ptr [param_1 + 0xb0]
                 b0 00 00 00
        10001fd4 48 89 08        MOV        qword ptr [RAX],param_1
        10001fd7 49 89 82        MOV        qword ptr [R10 + 0x398],RAX
                 98 03 00 00
        10001fde 9c              PUSHFQ
        10001fdf 5e              POP        RSI
        10001fe0 fa              CLI
        10001fe1 41 8b 42 50     MOV        EAX,dword ptr [R10 + 0x50]
        10001fe5 83 f8 04        CMP        EAX,0x4
        10001fe8 0f 84 12        JZ         LAB_10002600
                 06 00 00
        10001fee 83 f8 06        CMP        EAX,0x6
        10001ff1 0f 84 c9        JZ         LAB_100025c0
                 05 00 00
        10001ff7 83 f8 03        CMP        EAX,0x3
        10001ffa 74 56           JZ         LAB_10002052
        10001ffc 45 8b 4a 38     MOV        R9D,dword ptr [R10 + 0x38]
        10002000 45 85 c9        TEST       R9D,R9D
        10002003 0f 85 57        JNZ        LAB_10002660
                 06 00 00
        10002009 49 8b 42 40     MOV        RAX,qword ptr [R10 + 0x40]
        1000200d 48 85 c0        TEST       RAX,RAX
        10002010 0f 84 2a        JZ         LAB_10002a40
                 0a 00 00
                             LAB_10002016                                    XREF[2]:     10002843(j), 10002868(j)  
        10002016 8b 90 30        MOV        EDX,dword ptr [RAX + 0x330]
                 03 00 00
        1000201c 45 89 c8        MOV        R8D,R9D
        1000201f 89 d1           MOV        param_1,EDX
        10002021 81 e1 00        AND        param_1,0x10700
                 07 01 00
        10002027 81 f9 00        CMP        param_1,0x400
                 04 00 00
        1000202d 0f 85 db        JNZ        LAB_1000260e
                 05 00 00
        10002033 81 ca 00        OR         EDX,0x10000
                 00 01 00
        10002039 41 83 c9 10     OR         R9D,0x10
        1000203d 89 90 30        MOV        dword ptr [RAX + 0x330],EDX
                 03 00 00
        10002043 45 89 c8        MOV        R8D,R9D
        10002046 45 8b 4a 38     MOV        R9D,dword ptr [R10 + 0x38]
        1000204a 44 89 ca        MOV        EDX,R9D
        1000204d e9 b8 05        JMP        LAB_1000260a
                 00 00
                             LAB_10002052                                    XREF[1]:     10001ffa(j)  
        10002052 45 8b 4a 38     MOV        R9D,dword ptr [R10 + 0x38]
        10002056 45 31 c0        XOR        R8D,R8D
                             LAB_10002059                                    XREF[2]:     10002656(j), 100026df(j)  
        10002059 45 85 c9        TEST       R9D,R9D
        1000205c 0f 84 be        JZ         LAB_10002520
                 04 00 00
        10002062 b9 32 08        MOV        param_1,0x832
                 00 00
        10002067 0f 32           RDMSR
        10002069 48 89 c2        MOV        RDX,RAX
        1000206c 81 e2 00        AND        EDX,0x10700
                 07 01 00
        10002072 48 81 fa        CMP        RDX,0x400
                 00 04 00 00
        10002079 75 0e           JNZ        LAB_10002089
        1000207b 48 0d 00        OR         RAX,0x10000
                 00 01 00
        10002081 31 d2           XOR        EDX,EDX
        10002083 0f 30           WRMSR
        10002085 41 83 c8 08     OR         R8D,0x8
                             LAB_10002089                                    XREF[2]:     10002079(j), 100028ae(j)  
        10002089 b9 35 08        MOV        param_1,0x835
                 00 00
        1000208e 0f 32           RDMSR
        10002090 48 89 c2        MOV        RDX,RAX
        10002093 81 e2 00        AND        EDX,0x10700
                 07 01 00
        10002099 48 81 fa        CMP        RDX,0x400
                 00 04 00 00
        100020a0 75 0e           JNZ        LAB_100020b0
        100020a2 48 0d 00        OR         RAX,0x10000
                 00 01 00
        100020a8 31 d2           XOR        EDX,EDX
        100020aa 0f 30           WRMSR
        100020ac 41 83 c8 40     OR         R8D,0x40
                             LAB_100020b0                                    XREF[2]:     100020a0(j), 1000288d(j)  
        100020b0 b9 36 08        MOV        param_1,0x836
                 00 00
        100020b5 0f 32           RDMSR
        100020b7 48 89 c2        MOV        RDX,RAX
        100020ba 81 e2 00        AND        EDX,0x10700
                 07 01 00
        100020c0 48 81 fa        CMP        RDX,0x400
                 00 04 00 00
        100020c7 75 0e           JNZ        LAB_100020d7
        100020c9 48 0d 00        OR         RAX,0x10000
                 00 01 00
        100020cf 31 d2           XOR        EDX,EDX
        100020d1 0f 30           WRMSR
        100020d3 41 80 c8 80     OR         R8B,0x80
                             LAB_100020d7                                    XREF[2]:     100020c7(j), 100028d0(j)  
        100020d7 b9 37 08        MOV        param_1,0x837
                 00 00
        100020dc 0f 32           RDMSR
        100020de 48 89 c2        MOV        RDX,RAX
        100020e1 45 31 db        XOR        R11D,R11D
        100020e4 81 e2 00        AND        EDX,0x10700
                 07 01 00
        100020ea 48 81 fa        CMP        RDX,0x400
                 00 04 00 00
        100020f1 75 10           JNZ        LAB_10002103
        100020f3 48 0d 00        OR         RAX,0x10000
                 00 01 00
        100020f9 31 d2           XOR        EDX,EDX
        100020fb 0f 30           WRMSR
        100020fd 41 bb 00        MOV        R11D,0x100
                 01 00 00
                             LAB_10002103                                    XREF[5]:     100020f1(j), 1000252a(j), 
                                                                                          1000259e(j), 100025b6(j), 
                                                                                          10002ace(j)  
        10002103 41 8b 4a 18     MOV        param_1,dword ptr [R10 + 0x18]
        10002107 45 09 c3        OR         R11D,R8D
        1000210a 85 c9           TEST       param_1,param_1
        1000210c 0f 84 00        JZ         LAB_10002512
                 04 00 00
        10002112 41 bc 74        MOV        R12D,0x174
                 01 00 00
        10002118 4c 89 e1        MOV        param_1,R12
        1000211b 0f 32           RDMSR
        1000211d 41 b9 76        MOV        R9D,0x176
                 01 00 00
        10002123 48 89 c5        MOV        RBP,RAX
        10002126 4c 89 c9        MOV        param_1,R9
        10002129 0f 32           RDMSR
        1000212b 48 c1 e2 20     SHL        RDX,0x20
        1000212f 41 b8 75        MOV        R8D,0x175
                 01 00 00
        10002135 48 89 d3        MOV        RBX,RDX
        10002138 4c 89 c1        MOV        param_1,R8
        1000213b 48 09 c3        OR         RBX,RAX
        1000213e 0f 32           RDMSR
        10002140 48 c1 e2 20     SHL        RDX,0x20
        10002144 4c 89 e1        MOV        param_1,R12
        10002147 48 89 d7        MOV        RDI,RDX
        1000214a 31 d2           XOR        EDX,EDX
        1000214c 48 09 c7        OR         RDI,RAX
        1000214f 41 0f b7        MOVZX      EAX,word ptr [R10 + 0x808]
                 82 08 08 
                 00 00
        10002157 0f 30           WRMSR
        10002159 49 8b 92        MOV        RDX,qword ptr [R10 + 0xb8]
                 b8 00 00 00
        10002160 4c 89 c9        MOV        param_1,R9
        10002163 89 d0           MOV        EAX,EDX
        10002165 48 c1 ea 20     SHR        RDX,0x20
        10002169 0f 30           WRMSR
        1000216b 49 8b 92        MOV        RDX,qword ptr [R10 + 0x3c4]
                 c4 03 00 00
        10002172 4c 89 c1        MOV        param_1,R8
        10002175 89 d0           MOV        EAX,EDX
        10002177 48 c1 ea 20     SHR        RDX,0x20
        1000217b 0f 30           WRMSR
                             LAB_1000217d                                    XREF[1]:     10002518(j)  
        1000217d 41 80 ba        CMP        byte ptr [R10 + 0x7a8],0x0
                 a8 07 00 
                 00 00
        10002185 74 63           JZ         LAB_100021ea
        10002187 0f 21 f8        MOV        RAX,DR7
        1000218a 84 c0           TEST       AL,AL
        1000218c 49 89 82        MOV        qword ptr [R10 + 0x118],RAX
                 18 01 00 00
        10002193 74 2d           JZ         LAB_100021c2
        10002195 0f 21 c0        MOV        RAX,DR0
        10002198 49 89 82        MOV        qword ptr [R10 + 0xf8],RAX
                 f8 00 00 00
        1000219f 0f 21 c8        MOV        RAX,DR1
        100021a2 49 89 82        MOV        qword ptr [R10 + 0x100],RAX
                 00 01 00 00
        100021a9 0f 21 d0        MOV        RAX,DR2
        100021ac 49 89 82        MOV        qword ptr [R10 + 0x108],RAX
                 08 01 00 00
        100021b3 0f 21 d8        MOV        RAX,DR3
        100021b6 49 89 82        MOV        qword ptr [R10 + 0x110],RAX
                 10 01 00 00
        100021bd 31 c0           XOR        EAX,EAX
        100021bf 0f 23 f8        MOV        DR7,RAX
                             LAB_100021c2                                    XREF[1]:     10002193(j)  
        100021c2 49 8b 82        MOV        RAX,qword ptr [R10 + 0x770]
                 70 07 00 00
        100021c9 0f 23 c0        MOV        DR0,RAX
        100021cc 49 8b 82        MOV        RAX,qword ptr [R10 + 0x778]
                 78 07 00 00
        100021d3 0f 23 c8        MOV        DR1,RAX
        100021d6 49 8b 82        MOV        RAX,qword ptr [R10 + 0x780]
                 80 07 00 00
        100021dd 0f 23 d0        MOV        DR2,RAX
        100021e0 49 8b 82        MOV        RAX,qword ptr [R10 + 0x788]
                 88 07 00 00
        100021e7 0f 23 d8        MOV        DR3,RAX
                             LAB_100021ea                                    XREF[1]:     10002185(j)  
        100021ea 4d 8d 82        LEA        R8,[R10 + 0x6d0]
                 d0 06 00 00
        100021f1 41 b9 01        MOV        R9D,0x1
                 00 00 00
        100021f7 eb 0f           JMP        LAB_10002208
        100021f9 0f              ??         0Fh
        100021fa 1f              ??         1Fh
        100021fb 80              ??         80h
        100021fc 00              ??         00h
        100021fd 00              ??         00h
        100021fe 00              ??         00h
        100021ff 00              ??         00h
                             LAB_10002200                                    XREF[3]:     100022aa(j), 10002aa3(j), 
                                                                                          10002aaf(j)  
        10002200 49 83 c0 14     ADD        R8,0x14
        10002204 41 83 c1 01     ADD        R9D,0x1
                             LAB_10002208                                    XREF[1]:     100021f7(j)  
        10002208 41 8b 08        MOV        param_1,dword ptr [R8]
        1000220b 89 c8           MOV        EAX,param_1
        1000220d c1 e8 03        SHR        EAX,0x3
        10002210 8d 50 ff        LEA        EDX,[RAX + -0x1]
        10002213 83 fa 7e        CMP        EDX,0x7e
        10002216 0f 87 8a        JA         LAB_100022a6
                 00 00 00
        1000221c 89 ca           MOV        EDX,param_1
        1000221e 83 e2 f7        AND        EDX,0xfffffff7
        10002221 81 fa 90        CMP        EDX,0x90
                 00 00 00
        10002227 74 7d           JZ         LAB_100022a6
        10002229 81 f9 a0        CMP        param_1,0xa0
                 00 00 00
        1000222f 74 75           JZ         LAB_100022a6
        10002231 4d 8b 60 04     MOV        R12,qword ptr [R8 + 0x4]
        10002235 41 8b 50 0c     MOV        EDX,dword ptr [R8 + 0xc]
        10002239 45 8b 68 10     MOV        R13D,dword ptr [R8 + 0x10]
        1000223d 41 89 d6        MOV        R14D,EDX
        10002240 44 89 e1        MOV        param_1,R12D
        10002243 0f b7 d2        MOVZX      EDX,DX
        10002246 41 81 e6        AND        R14D,0xf0000
                 00 00 0f 00
        1000224d 81 e1 00        AND        param_1,0xff000000
                 00 00 ff
        10002253 44 09 f1        OR         param_1,R14D
        10002256 45 89 e6        MOV        R14D,R12D
        10002259 41 c1 ee 10     SHR        R14D,0x10
        1000225d 45 0f b6 f6     MOVZX      R14D,R14B
        10002261 44 09 f1        OR         param_1,R14D
        10002264 45 89 ee        MOV        R14D,R13D
        10002267 41 c1 e6 08     SHL        R14D,0x8
        1000226b 44 09 f1        OR         param_1,R14D
        1000226e 45 89 e6        MOV        R14D,R12D
        10002271 41 c1 e6 10     SHL        R14D,0x10
        10002275 48 c1 e1 20     SHL        param_1,0x20
        10002279 44 09 f2        OR         EDX,R14D
        1000227c 48 09 ca        OR         RDX,param_1
        1000227f 49 89 94        MOV        qword ptr [R10 + RAX*0x8 + 0x2000],RDX
                 c2 00 20 
                 00 00
        10002287 41 8d 41 ff     LEA        EAX,[R9 + -0x1]
        1000228b 83 f8 01        CMP        EAX,0x1
        1000228e 0f 84 00        JZ         LAB_10002a94
                 08 00 00
        10002294 83 f8 04        CMP        EAX,0x4
        10002297 0f 84 0b        JZ         LAB_10002aa8
                 08 00 00
        1000229d 83 f8 05        CMP        EAX,0x5
        100022a0 0f 84 0e        JZ         LAB_10002ab4
                 08 00 00
                             LAB_100022a6                                    XREF[3]:     10002216(j), 10002227(j), 
                                                                                          1000222f(j)  
        100022a6 41 83 f9 06     CMP        R9D,0x6
        100022aa 0f 85 50        JNZ        LAB_10002200
                 ff ff ff
                             LAB_100022b0                                    XREF[1]:     10002abb(j)  
        100022b0 b9 00 01        MOV        param_1,0xc0000100
                 00 c0
        100022b5 0f 32           RDMSR
        100022b7 48 c1 e2 20     SHL        RDX,0x20
        100022bb 48 83 c1 01     ADD        param_1,0x1
        100022bf 48 09 c2        OR         RDX,RAX
        100022c2 49 89 d4        MOV        R12,RDX
        100022c5 0f 32           RDMSR
        100022c7 48 c1 e2 20     SHL        RDX,0x20
        100022cb 48 09 c2        OR         RDX,RAX
        100022ce 49 89 d1        MOV        R9,RDX
        100022d1 0f 01 f8        SWAPGS
        100022d4 0f 32           RDMSR
        100022d6 48 c1 e2 20     SHL        RDX,0x20
        100022da 4d 8b aa        MOV        R13,qword ptr [R10 + 0x380]
                 80 03 00 00
        100022e1 48 09 c2        OR         RDX,RAX
        100022e4 49 89 d0        MOV        R8,RDX
        100022e7 41 8b 52 08     MOV        EDX,dword ptr [R10 + 0x8]
        100022eb 4c 89 e8        MOV        RAX,R13
        100022ee 4d 89 ee        MOV        R14,R13
        100022f1 83 e0 01        AND        EAX,0x1
        100022f4 85 d2           TEST       EDX,EDX
        100022f6 0f 84 04        JZ         LAB_10002500
                 02 00 00
        100022fc 41 f7 c5        TEST       R13D,0x4000
                 00 40 00 00
        10002303 0f 84 f7        JZ         LAB_10002500
                 01 00 00
        10002309 49 81 e6        AND        R14,-0x4001
                 ff bf ff ff
        10002310 48 85 c0        TEST       RAX,RAX
        10002313 0f 85 f0        JNZ        LAB_10002509
                 01 00 00
                             LAB_10002319                                    XREF[1]:     1000250d(j)  
        10002319 4d 39 ee        CMP        R14,R13
        1000231c 74 11           JZ         LAB_1000232f
        1000231e 4c 89 f2        MOV        RDX,R14
        10002321 44 89 f0        MOV        EAX,R14D
        10002324 b9 80 00        MOV        param_1,0xc0000080
                 00 c0
        10002329 48 c1 ea 20     SHR        RDX,0x20
        1000232d 0f 30           WRMSR
                             LAB_1000232f                                    XREF[2]:     1000231c(j), 10002503(j)  
        1000232f 49 8b 82        MOV        RAX,qword ptr [R10 + 0x7a8]
                 a8 07 00 00
        10002336 4c 89 d1        MOV        param_1,R10
        10002339 49 89 82        MOV        qword ptr [R10 + 0x7d0],RAX
                 d0 07 00 00
        10002340 49 8b 82        MOV        RAX,qword ptr [R10 + 0x88]
                 88 00 00 00
        10002347 48 83 ec 20     SUB        RSP,0x20
        1000234b ff d0           CALL       RAX
        1000234d 48 83 c4 20     ADD        RSP,0x20
        10002351 4d 39 f5        CMP        R13,R14
        10002354 74 11           JZ         LAB_10002367
        10002356 4c 89 ea        MOV        RDX,R13
        10002359 44 89 e8        MOV        EAX,R13D
        1000235c b9 80 00        MOV        param_1,0xc0000080
                 00 c0
        10002361 48 c1 ea 20     SHR        RDX,0x20
        10002365 0f 30           WRMSR
                             LAB_10002367                                    XREF[1]:     10002354(j)  
        10002367 4c 89 e2        MOV        RDX,R12
        1000236a 44 89 e0        MOV        EAX,R12D
        1000236d b9 00 01        MOV        param_1,0xc0000100
                 00 c0
        10002372 48 c1 ea 20     SHR        RDX,0x20
        10002376 0f 30           WRMSR
        10002378 4c 89 c2        MOV        RDX,R8
        1000237b 48 83 c1 01     ADD        param_1,0x1
        1000237f 44 89 c0        MOV        EAX,R8D
        10002382 48 c1 ea 20     SHR        RDX,0x20
        10002386 0f 30           WRMSR
        10002388 0f 01 f8        SWAPGS
        1000238b 4c 89 ca        MOV        RDX,R9
        1000238e 44 89 c8        MOV        EAX,R9D
        10002391 48 c1 ea 20     SHR        RDX,0x20
        10002395 0f 30           WRMSR
        10002397 41 80 ba        CMP        byte ptr [R10 + 0x7a8],0x0
                 a8 07 00 
                 00 00
        1000239f 74 5e           JZ         LAB_100023ff
        100023a1 0f 21 c0        MOV        RAX,DR0
        100023a4 49 89 82        MOV        qword ptr [R10 + 0x770],RAX
                 70 07 00 00
        100023ab 0f 21 c8        MOV        RAX,DR1
        100023ae 49 89 82        MOV        qword ptr [R10 + 0x778],RAX
                 78 07 00 00
        100023b5 0f 21 d0        MOV        RAX,DR2
        100023b8 49 89 82        MOV        qword ptr [R10 + 0x780],RAX
                 80 07 00 00
        100023bf 0f 21 d8        MOV        RAX,DR3
        100023c2 49 89 82        MOV        qword ptr [R10 + 0x788],RAX
                 88 07 00 00
        100023c9 49 8b 82        MOV        RAX,qword ptr [R10 + 0x118]
                 18 01 00 00
        100023d0 84 c0           TEST       AL,AL
        100023d2 74 2b           JZ         LAB_100023ff
        100023d4 49 8b 92        MOV        RDX,qword ptr [R10 + 0xf8]
                 f8 00 00 00
        100023db 0f 23 c2        MOV        DR0,RDX
        100023de 49 8b 92        MOV        RDX,qword ptr [R10 + 0x100]
                 00 01 00 00
        100023e5 0f 23 ca        MOV        DR1,RDX
        100023e8 49 8b 92        MOV        RDX,qword ptr [R10 + 0x108]
                 08 01 00 00
        100023ef 0f 23 d2        MOV        DR2,RDX
        100023f2 49 8b 92        MOV        RDX,qword ptr [R10 + 0x110]
                 10 01 00 00
        100023f9 0f 23 da        MOV        DR3,RDX
        100023fc 0f 23 f8        MOV        DR7,RAX
                             LAB_100023ff                                    XREF[2]:     1000239f(j), 100023d2(j)  
        100023ff 41 8b 42 18     MOV        EAX,dword ptr [R10 + 0x18]
        10002403 85 c0           TEST       EAX,EAX
        10002405 74 2c           JZ         LAB_10002433
        10002407 b9 74 01        MOV        param_1,0x174
                 00 00
        1000240c 31 d2           XOR        EDX,EDX
        1000240e 48 89 e8        MOV        RAX,RBP
        10002411 0f 30           WRMSR
        10002413 89 d8           MOV        EAX,EBX
        10002415 48 c1 eb 20     SHR        RBX,0x20
        10002419 b9 76 01        MOV        param_1,0x176
                 00 00
        1000241e 48 89 da        MOV        RDX,RBX
        10002421 0f 30           WRMSR
        10002423 89 f8           MOV        EAX,EDI
        10002425 48 c1 ef 20     SHR        RDI,0x20
        10002429 b9 75 01        MOV        param_1,0x175
                 00 00
        1000242e 48 89 fa        MOV        RDX,RDI
        10002431 0f 30           WRMSR
                             LAB_10002433                                    XREF[1]:     10002405(j)  
        10002433 41 8b 82        MOV        EAX,dword ptr [R10 + 0x428]
                 28 04 00 00
        1000243a 83 f8 01        CMP        EAX,0x1
        1000243d 0f 84 92        JZ         LAB_100028d5
                 04 00 00
        10002443 85 c0           TEST       EAX,EAX
        10002445 0f 84 99        JZ         LAB_100026e4
                 02 00 00
        1000244b 83 f8 02        CMP        EAX,0x2
        1000244e 0f 95 c0        SETNZ      AL
        10002451 0f b6 c0        MOVZX      EAX,AL
        10002454 8d 84 00        LEA        EAX,[RAX + RAX*0x1 + 0x10001]
                 01 00 01 00
        1000245b 41 89 82        MOV        dword ptr [R10 + 0x7b4],EAX
                 b4 07 00 00
                             LAB_10002462                                    XREF[2]:     1000281d(j), 10002a39(j)  
        10002462 45 85 db        TEST       R11D,R11D
        10002465 74 7f           JZ         LAB_100024e6
        10002467 49 8d 5a 38     LEA        RBX,[R10 + 0x38]
        1000246b 49 8d 7a 40     LEA        RDI,[R10 + 0x40]
        1000246f 45 89 d9        MOV        R9D,R11D
        10002472 45 31 c0        XOR        R8D,R8D
        10002475 48 89 fa        MOV        RDX,RDI
        10002478 48 89 d9        MOV        param_1,RBX
        1000247b e8 c0 f3        CALL       FUN_10001840                                     ulonglong FUN_10001840(int * par
                 ff ff
        10002480 41 b8 03        MOV        R8D,0x3
                 00 00 00
        10002486 48 89 fa        MOV        RDX,RDI
        10002489 48 89 d9        MOV        param_1,RBX
        1000248c e8 af f3        CALL       FUN_10001840                                     ulonglong FUN_10001840(int * par
                 ff ff
        10002491 41 b8 04        MOV        R8D,0x4
                 00 00 00
        10002497 48 89 fa        MOV        RDX,RDI
        1000249a 48 89 d9        MOV        param_1,RBX
        1000249d e8 9e f3        CALL       FUN_10001840                                     ulonglong FUN_10001840(int * par
                 ff ff
        100024a2 41 b8 05        MOV        R8D,0x5
                 00 00 00
        100024a8 48 89 fa        MOV        RDX,RDI
        100024ab 48 89 d9        MOV        param_1,RBX
        100024ae e8 8d f3        CALL       FUN_10001840                                     ulonglong FUN_10001840(int * par
                 ff ff
        100024b3 41 b8 06        MOV        R8D,0x6
                 00 00 00
        100024b9 48 89 fa        MOV        RDX,RDI
        100024bc 48 89 d9        MOV        param_1,RBX
        100024bf e8 7c f3        CALL       FUN_10001840                                     ulonglong FUN_10001840(int * par
                 ff ff
        100024c4 41 b8 07        MOV        R8D,0x7
                 00 00 00
        100024ca 48 89 fa        MOV        RDX,RDI
        100024cd 48 89 d9        MOV        param_1,RBX
        100024d0 e8 6b f3        CALL       FUN_10001840                                     ulonglong FUN_10001840(int * par
                 ff ff
        100024d5 41 b8 08        MOV        R8D,0x8
                 00 00 00
        100024db 48 89 fa        MOV        RDX,RDI
        100024de 48 89 d9        MOV        param_1,RBX
        100024e1 e8 5a f3        CALL       FUN_10001840                                     ulonglong FUN_10001840(int * par
                 ff ff
                             LAB_100024e6                                    XREF[1]:     10002465(j)  
        100024e6 56              PUSH       RSI
        100024e7 9d              POPFD
        100024e8 41 8b 82        MOV        EAX,dword ptr [R10 + 0x7b4]
                 b4 07 00 00
        100024ef 48 83 c4 20     ADD        RSP,0x20
        100024f3 5b              POP        RBX
        100024f4 5e              POP        RSI
        100024f5 5f              POP        RDI
        100024f6 5d              POP        RBP
        100024f7 41 5c           POP        R12
        100024f9 41 5d           POP        R13
        100024fb 41 5e           POP        R14
        100024fd c3              RET
        100024fe 66              ??         66h    f
        100024ff 90              ??         90h
                             LAB_10002500                                    XREF[2]:     100022f6(j), 10002303(j)  
        10002500 48 85 c0        TEST       RAX,RAX
        10002503 0f 84 26        JZ         LAB_1000232f
                 fe ff ff
                             LAB_10002509                                    XREF[1]:     10002313(j)  
        10002509 49 83 e6 fe     AND        R14,-0x2
        1000250d e9 07 fe        JMP        LAB_10002319
                 ff ff
                             LAB_10002512                                    XREF[1]:     1000210c(j)  
        10002512 31 ed           XOR        EBP,EBP
        10002514 31 ff           XOR        EDI,EDI
        10002516 31 db           XOR        EBX,EBX
        10002518 e9 60 fc        JMP        LAB_1000217d
                 ff ff
        1000251d 0f              ??         0Fh
        1000251e 1f              ??         1Fh
        1000251f 00              ??         00h
                             LAB_10002520                                    XREF[1]:     1000205c(j)  
        10002520 49 8b 42 40     MOV        RAX,qword ptr [R10 + 0x40]
                             LAB_10002524                                    XREF[1]:     10002615(j)  
        10002524 45 31 db        XOR        R11D,R11D
        10002527 48 85 c0        TEST       RAX,RAX
        1000252a 0f 84 d3        JZ         LAB_10002103
                 fb ff ff
        10002530 8b 90 20        MOV        EDX,dword ptr [RAX + 0x320]
                 03 00 00
        10002536 89 d1           MOV        param_1,EDX
        10002538 81 e1 00        AND        param_1,0x10700
                 07 01 00
        1000253e 81 f9 00        CMP        param_1,0x400
                 04 00 00
        10002544 0f 84 48        JZ         LAB_10002892
                 03 00 00
                             LAB_1000254a                                    XREF[1]:     100028a8(j)  
        1000254a 8b 90 50        MOV        EDX,dword ptr [RAX + 0x350]
                 03 00 00
        10002550 89 d1           MOV        param_1,EDX
        10002552 81 e1 00        AND        param_1,0x10700
                 07 01 00
        10002558 81 f9 00        CMP        param_1,0x400
                 04 00 00
        1000255e 0f 84 0c        JZ         LAB_10002870
                 03 00 00
                             LAB_10002564                                    XREF[1]:     10002887(j)  
        10002564 8b 90 60        MOV        EDX,dword ptr [RAX + 0x360]
                 03 00 00
        1000256a 89 d1           MOV        param_1,EDX
        1000256c 81 e1 00        AND        param_1,0x10700
                 07 01 00
        10002572 81 f9 00        CMP        param_1,0x400
                 04 00 00
        10002578 0f 84 35        JZ         LAB_100028b3
                 03 00 00
        1000257e 48 85 c0        TEST       RAX,RAX
        10002581 0f 84 44        JZ         LAB_10002acb
                 05 00 00
                             LAB_10002587                                    XREF[1]:     100028ca(j)  
        10002587 8b 90 70        MOV        EDX,dword ptr [RAX + 0x370]
                 03 00 00
        1000258d 45 31 db        XOR        R11D,R11D
        10002590 89 d1           MOV        param_1,EDX
        10002592 81 e1 00        AND        param_1,0x10700
                 07 01 00
        10002598 81 f9 00        CMP        param_1,0x400
                 04 00 00
        1000259e 0f 85 5f        JNZ        LAB_10002103
                 fb ff ff
        100025a4 81 ca 00        OR         EDX,0x10000
                 00 01 00
        100025aa 41 bb 00        MOV        R11D,0x100
                 01 00 00
        100025b0 89 90 70        MOV        dword ptr [RAX + 0x370],EDX
                 03 00 00
        100025b6 e9 48 fb        JMP        LAB_10002103
                 ff ff
        100025bb 0f              ??         0Fh
        100025bc 1f              ??         1Fh
        100025bd 44              ??         44h    D
        100025be 00              ??         00h
        100025bf 00              ??         00h
                             LAB_100025c0                                    XREF[1]:     10001ff1(j)  
        100025c0 45 8b 4a 38     MOV        R9D,dword ptr [R10 + 0x38]
        100025c4 45 85 c9        TEST       R9D,R9D
        100025c7 0f 84 55        JZ         LAB_10002822
                 02 00 00
        100025cd b9 2f 08        MOV        param_1,0x82f
                 00 00
        100025d2 0f 32           RDMSR
        100025d4 48 89 c2        MOV        RDX,RAX
        100025d7 45 31 c0        XOR        R8D,R8D
        100025da 81 e2 00        AND        EDX,0x10700
                 07 01 00
        100025e0 48 81 fa        CMP        RDX,0x400
                 00 04 00 00
        100025e7 75 7a           JNZ        LAB_10002663
        100025e9 48 0d 00        OR         RAX,0x10000
                 00 01 00
        100025ef 31 d2           XOR        EDX,EDX
        100025f1 0f 30           WRMSR
        100025f3 41 b8 01        MOV        R8D,0x1
                 00 00 00
        100025f9 eb 68           JMP        LAB_10002663
        100025fb 0f              ??         0Fh
        100025fc 1f              ??         1Fh
        100025fd 44              ??         44h    D
        100025fe 00              ??         00h
        100025ff 00              ??         00h
                             LAB_10002600                                    XREF[1]:     10001fe8(j)  
        10002600 41 8b 52 38     MOV        EDX,dword ptr [R10 + 0x38]
        10002604 45 31 c0        XOR        R8D,R8D
        10002607 41 89 d1        MOV        R9D,EDX
                             LAB_1000260a                                    XREF[1]:     1000204d(j)  
        1000260a 85 d2           TEST       EDX,EDX
        1000260c 75 7c           JNZ        LAB_1000268a
                             LAB_1000260e                                    XREF[2]:     1000202d(j), 10002a43(j)  
        1000260e 49 8b 42 40     MOV        RAX,qword ptr [R10 + 0x40]
        10002612 48 85 c0        TEST       RAX,RAX
        10002615 0f 84 09        JZ         LAB_10002524
                 ff ff ff
        1000261b 8b 90 40        MOV        EDX,dword ptr [RAX + 0x340]
                 03 00 00
        10002621 41 89 d1        MOV        R9D,EDX
        10002624 89 d1           MOV        param_1,EDX
        10002626 41 81 e1        AND        R9D,0x10700
                 00 07 01 00
        1000262d 41 81 f9        CMP        R9D,0x400
                 00 04 00 00
        10002634 0f 84 36        JZ         LAB_10002a70
                 04 00 00
                             LAB_1000263a                                    XREF[1]:     10002a86(j)  
        1000263a 89 ca           MOV        EDX,param_1
        1000263c 81 e2 00        AND        EDX,0x10700
                 07 01 00
        10002642 81 fa 00        CMP        EDX,0x400
                 04 00 00
        10002648 0f 84 02        JZ         LAB_10002a50
                 04 00 00
        1000264e 31 d2           XOR        EDX,EDX
        10002650 45 31 c9        XOR        R9D,R9D
                             LAB_10002653                                    XREF[2]:     100026cb(j), 10002a65(j)  
        10002653 41 09 d0        OR         R8D,EDX
        10002656 e9 fe f9        JMP        LAB_10002059
                 ff ff
        1000265b 0f              ??         0Fh
        1000265c 1f              ??         1Fh
        1000265d 44              ??         44h    D
        1000265e 00              ??         00h
        1000265f 00              ??         00h
                             LAB_10002660                                    XREF[1]:     10002003(j)  
        10002660 45 31 c0        XOR        R8D,R8D
                             LAB_10002663                                    XREF[3]:     100025e7(j), 100025f9(j), 
                                                                                          10002ac6(j)  
        10002663 b9 33 08        MOV        param_1,0x833
                 00 00
        10002668 0f 32           RDMSR
        1000266a 48 89 c2        MOV        RDX,RAX
        1000266d 81 e2 00        AND        EDX,0x10700
                 07 01 00
        10002673 48 81 fa        CMP        RDX,0x400
                 00 04 00 00
        1000267a 75 0e           JNZ        LAB_1000268a
        1000267c 48 0d 00        OR         RAX,0x10000
                 00 01 00
        10002682 31 d2           XOR        EDX,EDX
        10002684 0f 30           WRMSR
        10002686 41 83 c8 10     OR         R8D,0x10
                             LAB_1000268a                                    XREF[2]:     1000260c(j), 1000267a(j)  
        1000268a b9 34 08        MOV        param_1,0x834
                 00 00
        1000268f 0f 32           RDMSR
        10002691 48 89 c2        MOV        RDX,RAX
        10002694 81 e2 00        AND        EDX,0x10700
                 07 01 00
        1000269a 48 81 fa        CMP        RDX,0x400
                 00 04 00 00
        100026a1 75 0e           JNZ        LAB_100026b1
        100026a3 48 0d 00        OR         RAX,0x10000
                 00 01 00
        100026a9 31 d2           XOR        EDX,EDX
        100026ab 0f 30           WRMSR
        100026ad 41 83 c8 20     OR         R8D,0x20
                             LAB_100026b1                                    XREF[2]:     100026a1(j), 10002a8f(j)  
        100026b1 b9 34 08        MOV        param_1,0x834
                 00 00
        100026b6 0f 32           RDMSR
        100026b8 49 89 c3        MOV        R11,RAX
        100026bb 31 d2           XOR        EDX,EDX
        100026bd 41 81 e3        AND        R11D,0x10700
                 00 07 01 00
        100026c4 49 81 fb        CMP        R11,0x400
                 00 04 00 00
        100026cb 75 86           JNZ        LAB_10002653
        100026cd 48 0d 00        OR         RAX,0x10000
                 00 01 00
        100026d3 31 d2           XOR        EDX,EDX
        100026d5 0f 30           WRMSR
        100026d7 ba 20 00        MOV        EDX,0x20
                 00 00
        100026dc 41 09 d0        OR         R8D,EDX
        100026df e9 75 f9        JMP        LAB_10002059
                 ff ff
                             LAB_100026e4                                    XREF[1]:     10002445(j)  
        100026e4 49 8b 82        MOV        RAX,qword ptr [R10 + 0x430]
                 30 04 00 00
        100026eb 48 8b 90        MOV        RDX,qword ptr [RAX + 0x98]
                 98 00 00 00
        100026f2 49 89 92        MOV        qword ptr [R10 + 0x640],RDX
                 40 06 00 00
        100026f9 48 8b 90        MOV        RDX,qword ptr [RAX + 0x90]
                 90 00 00 00
        10002700 49 89 92        MOV        qword ptr [R10 + 0x648],RDX
                 48 06 00 00
        10002707 48 8b 90        MOV        RDX,qword ptr [RAX + 0x88]
                 88 00 00 00
        1000270e 49 89 92        MOV        qword ptr [R10 + 0x650],RDX
                 50 06 00 00
        10002715 48 8b 90        MOV        RDX,qword ptr [RAX + 0x80]
                 80 00 00 00
        1000271c 49 89 92        MOV        qword ptr [R10 + 0x658],RDX
                 58 06 00 00
        10002723 48 8b 50 78     MOV        RDX,qword ptr [RAX + 0x78]
        10002727 49 89 92        MOV        qword ptr [R10 + 0x660],RDX
                 60 06 00 00
        1000272e 48 8b 50 70     MOV        RDX,qword ptr [RAX + 0x70]
        10002732 49 89 92        MOV        qword ptr [R10 + 0x668],RDX
                 68 06 00 00
        10002739 48 8b 50 68     MOV        RDX,qword ptr [RAX + 0x68]
        1000273d 49 89 92        MOV        qword ptr [R10 + 0x670],RDX
                 70 06 00 00
        10002744 48 8b 50 60     MOV        RDX,qword ptr [RAX + 0x60]
        10002748 49 89 92        MOV        qword ptr [R10 + 0x678],RDX
                 78 06 00 00
        1000274f 48 8b 50 58     MOV        RDX,qword ptr [RAX + 0x58]
        10002753 49 89 92        MOV        qword ptr [R10 + 0x680],RDX
                 80 06 00 00
        1000275a 48 8b 50 50     MOV        RDX,qword ptr [RAX + 0x50]
        1000275e 49 89 92        MOV        qword ptr [R10 + 0x688],RDX
                 88 06 00 00
        10002765 48 8b 50 48     MOV        RDX,qword ptr [RAX + 0x48]
        10002769 49 89 92        MOV        qword ptr [R10 + 0x690],RDX
                 90 06 00 00
        10002770 48 8b 50 40     MOV        RDX,qword ptr [RAX + 0x40]
        10002774 49 89 92        MOV        qword ptr [R10 + 0x698],RDX
                 98 06 00 00
        1000277b 48 8b 50 38     MOV        RDX,qword ptr [RAX + 0x38]
        1000277f 49 89 92        MOV        qword ptr [R10 + 0x6a0],RDX
                 a0 06 00 00
        10002786 48 8b 50 30     MOV        RDX,qword ptr [RAX + 0x30]
        1000278a 49 89 92        MOV        qword ptr [R10 + 0x6a8],RDX
                 a8 06 00 00
        10002791 48 8b 50 28     MOV        RDX,qword ptr [RAX + 0x28]
        10002795 49 89 92        MOV        qword ptr [R10 + 0x6b0],RDX
                 b0 06 00 00
        1000279c 48 8b 50 20     MOV        RDX,qword ptr [RAX + 0x20]
        100027a0 49 89 92        MOV        qword ptr [R10 + 0x6b8],RDX
                 b8 06 00 00
        100027a7 41 0f b7        MOVZX      EDX,word ptr [R10 + 0x4fe0]
                 92 e0 4f 
                 00 00
        100027af 41 89 92        MOV        dword ptr [R10 + 0x6e4],EDX
                 e4 06 00 00
        100027b6 41 0f b7        MOVZX      EDX,word ptr [R10 + 0x4ff8]
                 92 f8 4f 
                 00 00
        100027be 41 89 92        MOV        dword ptr [R10 + 0x6f8],EDX
                 f8 06 00 00
        100027c5 41 0f b7        MOVZX      EDX,word ptr [R10 + 0x4f48]
                 92 48 4f 
                 00 00
        100027cd 41 89 92        MOV        dword ptr [R10 + 0x70c],EDX
                 0c 07 00 00
        100027d4 41 0f b7        MOVZX      EDX,word ptr [R10 + 0x4f40]
                 92 40 4f 
                 00 00
        100027dc 41 89 92        MOV        dword ptr [R10 + 0x6d0],EDX
                 d0 06 00 00
        100027e3 41 0f b7        MOVZX      EDX,word ptr [R10 + 0x4f38]
                 92 38 4f 
                 00 00
        100027eb 41 89 92        MOV        dword ptr [R10 + 0x720],EDX
                 20 07 00 00
        100027f2 41 0f b7        MOVZX      EDX,word ptr [R10 + 0x4f30]
                 92 30 4f 
                 00 00
        100027fa 41 89 92        MOV        dword ptr [R10 + 0x734],EDX
                 34 07 00 00
        10002801 48 8b 90        MOV        RDX,qword ptr [RAX + 0xa8]
                 a8 00 00 00
        10002808 48 8b 80        MOV        RAX,qword ptr [RAX + 0xb8]
                 b8 00 00 00
        1000280f 49 89 92        MOV        qword ptr [R10 + 0x6c0],RDX
                 c0 06 00 00
        10002816 49 89 82        MOV        qword ptr [R10 + 0x6c8],RAX
                 c8 06 00 00
        1000281d e9 40 fc        JMP        LAB_10002462
                 ff ff
                             LAB_10002822                                    XREF[1]:     100025c7(j)  
        10002822 49 8b 42 40     MOV        RAX,qword ptr [R10 + 0x40]
        10002826 48 85 c0        TEST       RAX,RAX
        10002829 0f 84 11        JZ         LAB_10002a40
                 02 00 00
        1000282f 8b 90 f0        MOV        EDX,dword ptr [RAX + 0x2f0]
                 02 00 00
        10002835 89 d1           MOV        param_1,EDX
        10002837 81 e1 00        AND        param_1,0x10700
                 07 01 00
        1000283d 81 f9 00        CMP        param_1,0x400
                 04 00 00
        10002843 0f 85 cd        JNZ        LAB_10002016
                 f7 ff ff
        10002849 81 ca 00        OR         EDX,0x10000
                 00 01 00
        1000284f 89 90 f0        MOV        dword ptr [RAX + 0x2f0],EDX
                 02 00 00
        10002855 45 8b 4a 38     MOV        R9D,dword ptr [R10 + 0x38]
        10002859 45 85 c9        TEST       R9D,R9D
        1000285c 0f 85 5e        JNZ        LAB_10002ac0
                 02 00 00
        10002862 41 b9 01        MOV        R9D,0x1
                 00 00 00
        10002868 e9 a9 f7        JMP        LAB_10002016
                 ff ff
        1000286d 0f              ??         0Fh
        1000286e 1f              ??         1Fh
        1000286f 00              ??         00h
                             LAB_10002870                                    XREF[1]:     1000255e(j)  
        10002870 81 ca 00        OR         EDX,0x10000
                 00 01 00
        10002876 41 83 c8 40     OR         R8D,0x40
        1000287a 89 90 50        MOV        dword ptr [RAX + 0x350],EDX
                 03 00 00
        10002880 45 8b 5a 38     MOV        R11D,dword ptr [R10 + 0x38]
        10002884 45 85 db        TEST       R11D,R11D
        10002887 0f 84 d7        JZ         LAB_10002564
                 fc ff ff
        1000288d e9 1e f8        JMP        LAB_100020b0
                 ff ff
                             LAB_10002892                                    XREF[1]:     10002544(j)  
        10002892 81 ca 00        OR         EDX,0x10000
                 00 01 00
        10002898 41 83 c8 08     OR         R8D,0x8
        1000289c 89 90 20        MOV        dword ptr [RAX + 0x320],EDX
                 03 00 00
        100028a2 41 8b 5a 38     MOV        EBX,dword ptr [R10 + 0x38]
        100028a6 85 db           TEST       EBX,EBX
        100028a8 0f 84 9c        JZ         LAB_1000254a
                 fc ff ff
        100028ae e9 d6 f7        JMP        LAB_10002089
                 ff ff
                             LAB_100028b3                                    XREF[1]:     10002578(j)  
        100028b3 81 ca 00        OR         EDX,0x10000
                 00 01 00
        100028b9 41 80 c8 80     OR         R8B,0x80
        100028bd 89 90 60        MOV        dword ptr [RAX + 0x360],EDX
                 03 00 00
        100028c3 45 8b 4a 38     MOV        R9D,dword ptr [R10 + 0x38]
        100028c7 45 85 c9        TEST       R9D,R9D
        100028ca 0f 84 b7        JZ         LAB_10002587
                 fc ff ff
        100028d0 e9 02 f8        JMP        LAB_100020d7
                 ff ff
                             LAB_100028d5                                    XREF[1]:     1000243d(j)  
        100028d5 48 89 f0        MOV        RAX,RSI
        100028d8 80 e4 fd        AND        AH,0xfd
        100028db 50              PUSH       RAX
        100028dc 9d              POPFD
        100028dd 49 8b 82        MOV        RAX,qword ptr [R10 + 0xc0]
                 c0 00 00 00
        100028e4 41 8b 8a        MOV        param_1,dword ptr [R10 + 0x7b4]
                 b4 07 00 00
        100028eb 48 83 ec 20     SUB        RSP,0x20
        100028ef ff d0           CALL       RAX
        100028f1 48 83 c4 20     ADD        RSP,0x20
        100028f5 49 8b 82        MOV        RAX,qword ptr [R10 + 0x430]
                 30 04 00 00
        100028fc 48 8b 90        MOV        RDX,qword ptr [RAX + 0x98]
                 98 00 00 00
        10002903 49 89 92        MOV        qword ptr [R10 + 0x640],RDX
                 40 06 00 00
        1000290a 48 8b 90        MOV        RDX,qword ptr [RAX + 0x90]
                 90 00 00 00
        10002911 49 89 92        MOV        qword ptr [R10 + 0x648],RDX
                 48 06 00 00
        10002918 48 8b 90        MOV        RDX,qword ptr [RAX + 0x88]
                 88 00 00 00
        1000291f 49 89 92        MOV        qword ptr [R10 + 0x650],RDX
                 50 06 00 00
        10002926 48 8b 90        MOV        RDX,qword ptr [RAX + 0x80]
                 80 00 00 00
        1000292d 49 89 92        MOV        qword ptr [R10 + 0x658],RDX
                 58 06 00 00
        10002934 48 8b 50 78     MOV        RDX,qword ptr [RAX + 0x78]
        10002938 49 89 92        MOV        qword ptr [R10 + 0x660],RDX
                 60 06 00 00
        1000293f 48 8b 50 70     MOV        RDX,qword ptr [RAX + 0x70]
        10002943 49 89 92        MOV        qword ptr [R10 + 0x668],RDX
                 68 06 00 00
        1000294a 48 8b 50 68     MOV        RDX,qword ptr [RAX + 0x68]
        1000294e 49 89 92        MOV        qword ptr [R10 + 0x670],RDX
                 70 06 00 00
        10002955 48 8b 50 60     MOV        RDX,qword ptr [RAX + 0x60]
        10002959 49 89 92        MOV        qword ptr [R10 + 0x678],RDX
                 78 06 00 00
        10002960 48 8b 50 58     MOV        RDX,qword ptr [RAX + 0x58]
        10002964 49 89 92        MOV        qword ptr [R10 + 0x680],RDX
                 80 06 00 00
        1000296b 48 8b 50 50     MOV        RDX,qword ptr [RAX + 0x50]
        1000296f 49 89 92        MOV        qword ptr [R10 + 0x688],RDX
                 88 06 00 00
        10002976 48 8b 50 48     MOV        RDX,qword ptr [RAX + 0x48]
        1000297a 49 89 92        MOV        qword ptr [R10 + 0x690],RDX
                 90 06 00 00
        10002981 48 8b 50 40     MOV        RDX,qword ptr [RAX + 0x40]
        10002985 49 89 92        MOV        qword ptr [R10 + 0x698],RDX
                 98 06 00 00
        1000298c 48 8b 50 38     MOV        RDX,qword ptr [RAX + 0x38]
        10002990 49 89 92        MOV        qword ptr [R10 + 0x6a0],RDX
                 a0 06 00 00
        10002997 48 8b 50 30     MOV        RDX,qword ptr [RAX + 0x30]
        1000299b 49 89 92        MOV        qword ptr [R10 + 0x6a8],RDX
                 a8 06 00 00
        100029a2 48 8b 50 28     MOV        RDX,qword ptr [RAX + 0x28]
        100029a6 49 89 92        MOV        qword ptr [R10 + 0x6b0],RDX
                 b0 06 00 00
        100029ad 48 8b 50 20     MOV        RDX,qword ptr [RAX + 0x20]
        100029b1 49 89 92        MOV        qword ptr [R10 + 0x6b8],RDX
                 b8 06 00 00
        100029b8 41 0f b7        MOVZX      EDX,word ptr [R10 + 0x4fe0]
                 92 e0 4f 
                 00 00
        100029c0 41 89 92        MOV        dword ptr [R10 + 0x6e4],EDX
                 e4 06 00 00
        100029c7 41 0f b7        MOVZX      EDX,word ptr [R10 + 0x4ff8]
                 92 f8 4f 
                 00 00
        100029cf 41 89 92        MOV        dword ptr [R10 + 0x6f8],EDX
                 f8 06 00 00
        100029d6 41 0f b7        MOVZX      EDX,word ptr [R10 + 0x4f48]
                 92 48 4f 
                 00 00
        100029de 41 89 92        MOV        dword ptr [R10 + 0x70c],EDX
                 0c 07 00 00
        100029e5 41 0f b7        MOVZX      EDX,word ptr [R10 + 0x4f40]
                 92 40 4f 
                 00 00
        100029ed 41 89 92        MOV        dword ptr [R10 + 0x6d0],EDX
                 d0 06 00 00
        100029f4 41 0f b7        MOVZX      EDX,word ptr [R10 + 0x4f38]
                 92 38 4f 
                 00 00
        100029fc 41 89 92        MOV        dword ptr [R10 + 0x720],EDX
                 20 07 00 00
        10002a03 41 0f b7        MOVZX      EDX,word ptr [R10 + 0x4f30]
                 92 30 4f 
                 00 00
        10002a0b 41 89 92        MOV        dword ptr [R10 + 0x734],EDX
                 34 07 00 00
        10002a12 48 8b 90        MOV        RDX,qword ptr [RAX + 0xa8]
                 a8 00 00 00
        10002a19 48 8b 80        MOV        RAX,qword ptr [RAX + 0xb8]
                 b8 00 00 00
        10002a20 41 c7 82        MOV        dword ptr [R10 + 0x7b4],0x10000
                 b4 07 00 
                 00 00 00 
        10002a2b 49 89 92        MOV        qword ptr [R10 + 0x6c0],RDX
                 c0 06 00 00
        10002a32 49 89 82        MOV        qword ptr [R10 + 0x6c8],RAX
                 c8 06 00 00
        10002a39 e9 24 fa        JMP        LAB_10002462
                 ff ff
        10002a3e 66              ??         66h    f
        10002a3f 90              ??         90h
                             LAB_10002a40                                    XREF[2]:     10002010(j), 10002829(j)  
        10002a40 45 31 c0        XOR        R8D,R8D
        10002a43 e9 c6 fb        JMP        LAB_1000260e
                 ff ff
        10002a48 0f              ??         0Fh
        10002a49 1f              ??         1Fh
        10002a4a 84              ??         84h
        10002a4b 00              ??         00h
        10002a4c 00              ??         00h
        10002a4d 00              ??         00h
        10002a4e 00              ??         00h
        10002a4f 00              ??         00h
                             LAB_10002a50                                    XREF[1]:     10002648(j)  
        10002a50 81 c9 00        OR         param_1,0x10000
                 00 01 00
        10002a56 ba 20 00        MOV        EDX,0x20
                 00 00
        10002a5b 89 88 40        MOV        dword ptr [RAX + 0x340],param_1
                 03 00 00
        10002a61 45 8b 4a 38     MOV        R9D,dword ptr [R10 + 0x38]
        10002a65 e9 e9 fb        JMP        LAB_10002653
                 ff ff
        10002a6a 66              ??         66h    f
        10002a6b 0f              ??         0Fh
        10002a6c 1f              ??         1Fh
        10002a6d 44              ??         44h    D
        10002a6e 00              ??         00h
        10002a6f 00              ??         00h
                             LAB_10002a70                                    XREF[1]:     10002634(j)  
        10002a70 81 c9 00        OR         param_1,0x10000
                 00 01 00
        10002a76 41 83 c8 20     OR         R8D,0x20
        10002a7a 89 88 40        MOV        dword ptr [RAX + 0x340],param_1
                 03 00 00
        10002a80 41 8b 52 38     MOV        EDX,dword ptr [R10 + 0x38]
        10002a84 85 d2           TEST       EDX,EDX
        10002a86 0f 84 ae        JZ         LAB_1000263a
                 fb ff ff
        10002a8c 41 89 d1        MOV        R9D,EDX
        10002a8f e9 1d fc        JMP        LAB_100026b1
                 ff ff
                             LAB_10002a94                                    XREF[1]:     1000228e(j)  
        10002a94 41 c1 ed 0d     SHR        R13D,0xd
        10002a98 41 83 e5 01     AND        R13D,0x1
        10002a9c 45 89 aa        MOV        dword ptr [R10 + 0x7e8],R13D
                 e8 07 00 00
        10002aa3 e9 58 f7        JMP        LAB_10002200
                 ff ff
                             LAB_10002aa8                                    XREF[1]:     10002297(j)  
        10002aa8 4d 89 a2        MOV        qword ptr [R10 + 0x7d8],R12
                 d8 07 00 00
        10002aaf e9 4c f7        JMP        LAB_10002200
                 ff ff
                             LAB_10002ab4                                    XREF[1]:     100022a0(j)  
        10002ab4 4d 89 a2        MOV        qword ptr [R10 + 0x7e0],R12
                 e0 07 00 00
        10002abb e9 f0 f7        JMP        LAB_100022b0
                 ff ff
                             LAB_10002ac0                                    XREF[1]:     1000285c(j)  
        10002ac0 41 b8 01        MOV        R8D,0x1
                 00 00 00
        10002ac6 e9 98 fb        JMP        LAB_10002663
                 ff ff
                             LAB_10002acb                                    XREF[1]:     10002581(j)  
        10002acb 45 31 db        XOR        R11D,R11D
        10002ace e9 30 f6        JMP        LAB_10002103
                 ff ff
                             LAB_10002ad3                                    XREF[1]:     10008124(*)  
        10002ad3 0f 1f 00        NOP        dword ptr [RAX]
        10002ad6 66 2e 0f        NOP        word ptr CS:[RAX + RAX*0x1]
                 1f 84 00 
                 00 00 00 00
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             undefined8 __fastcall FUN_10002ae0(void)
             undefined8        RAX:8          <RETURN>
                             FUN_10002ae0                                    XREF[2]:     FUN_100017b0:100017ff(c), 
                                                                                          1000812c(*)  
        10002ae0 31 c0           XOR        EAX,EAX
        10002ae2 c3              RET
                             LAB_10002ae3                                    XREF[1]:     10008130(*)  
        10002ae3 0f 1f 00        NOP        dword ptr [RAX]
        10002ae6 66 2e 0f        NOP        word ptr CS:[RAX + RAX*0x1]
                 1f 84 00 
                 00 00 00 00
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             undefined __fastcall FUN_10002af0(void)
             undefined         AL:1           <RETURN>
                             FUN_10002af0                                    XREF[2]:     thunk_FUN_10002af0:10001820(T), 
                                                                                          thunk_FUN_10002af0:10001820(j), 
                                                                                          10008138(*)  
        10002af0 c3              RET
                             LAB_10002af1                                    XREF[1]:     1000813c(*)  
        10002af1 0f 1f 44        NOP        dword ptr [RAX + RAX*0x1]
                 00 00
        10002af6 66 2e 0f        NOP        word ptr CS:[RAX + RAX*0x1]
                 1f 84 00 
                 00 00 00 00
                             LAB_10002b00                                    XREF[1]:     100015d9(*)  
        10002b00 fc              CLD
        10002b01 51              PUSH       RCX
        10002b02 52              PUSH       RDX
        10002b03 53              PUSH       RBX
        10002b04 6a 00           PUSH       0x0
        10002b06 55              PUSH       RBP
        10002b07 56              PUSH       RSI
        10002b08 57              PUSH       RDI
        10002b09 41 50           PUSH       R8
        10002b0b 41 51           PUSH       R9
        10002b0d 41 52           PUSH       R10
        10002b0f 41 53           PUSH       R11
        10002b11 41 54           PUSH       R12
        10002b13 41 55           PUSH       R13
        10002b15 41 56           PUSH       R14
        10002b17 41 57           PUSH       R15
        10002b19 48 31 c9        XOR        RCX,RCX
        10002b1c 66 8c d9        MOV        CX,DS
        10002b1f 51              PUSH       RCX
        10002b20 66 8c c1        MOV        CX,ES
        10002b23 51              PUSH       RCX
        10002b24 66 8c e1        MOV        CX,FS
        10002b27 51              PUSH       RCX
        10002b28 66 8c e9        MOV        CX,GS
        10002b2b 51              PUSH       RCX
        10002b2c 48 89 e3        MOV        RBX,RSP
        10002b2f 48 81 e3        AND        RBX,-0x1000
                 00 f0 ff ff
        10002b36 48 81 eb        SUB        RBX,0x4000
                 00 40 00 00
        10002b3d 48 8b 8c        MOV        RCX,qword ptr [RSP + 0xc0]
                 24 c0 00 
                 00 00
        10002b45 48 89 4c        MOV        qword ptr [RSP + 0x78],RCX
                 24 78
        10002b4a 48 89 d9        MOV        RCX,RBX
        10002b4d 48 89 e2        MOV        RDX,RSP
        10002b50 48 83 ec 20     SUB        RSP,0x20
        10002b54 ff d0           CALL       RAX
        10002b56 48 83 c4 20     ADD        RSP,0x20
        10002b5a f6 84 24        TEST       byte ptr [RSP + 0xb0],0x3
                 b0 00 00 
                 00 03
        10002b62 74 0d           JZ         LAB_10002b71
        10002b64 48 8b 44        MOV        RAX,qword ptr [RSP + 0x78]
                 24 78
        10002b69 48 89 84        MOV        qword ptr [RSP + 0xc0],RAX
                 24 c0 00 
                 00 00
                             LAB_10002b71                                    XREF[1]:     10002b62(j)  
        10002b71 58              POP        RAX
        10002b72 59              POP        RCX
        10002b73 8b 93 e8        MOV        EDX,dword ptr [RBX + 0x7e8]
                 07 00 00
        10002b79 85 d2           TEST       EDX,EDX
        10002b7b 75 04           JNZ        LAB_10002b81
        10002b7d 8e e8           MOV        GS,AX
        10002b7f 8e e1           MOV        FS,CX
                             LAB_10002b81                                    XREF[1]:     10002b7b(j)  
        10002b81 58              POP        RAX
        10002b82 8e c0           MOV        ES,AX
        10002b84 58              POP        RAX
        10002b85 8e d8           MOV        DS,AX
        10002b87 41 5f           POP        R15
        10002b89 41 5e           POP        R14
        10002b8b 41 5d           POP        R13
        10002b8d 41 5c           POP        R12
        10002b8f 41 5b           POP        R11
        10002b91 41 5a           POP        R10
        10002b93 41 59           POP        R9
        10002b95 41 58           POP        R8
        10002b97 5f              POP        RDI
        10002b98 5e              POP        RSI
        10002b99 5d              POP        RBP
        10002b9a 48 83 c4 08     ADD        RSP,0x8
        10002b9e 5b              POP        RBX
        10002b9f 5a              POP        RDX
        10002ba0 59              POP        RCX
        10002ba1 58              POP        RAX
        10002ba2 48 83 c4 08     ADD        RSP,0x8
        10002ba6 48 cf           IRETQ
        10002ba8 50              ??         50h    P
        10002ba9 48              ??         48h    H
        10002baa 8d              ??         8Dh
        10002bab 05              ??         05h
        10002bac 30              ??         30h    0
        10002bad 19              ??         19h
        10002bae 00              ??         00h
        10002baf 00              ??         00h
        10002bb0 e9              ??         E9h
        10002bb1 4b              ??         4Bh    K
        10002bb2 ff              ??         FFh
        10002bb3 ff              ??         FFh
        10002bb4 ff              ??         FFh
        10002bb5 66              ??         66h    f
        10002bb6 66              ??         66h    f
        10002bb7 2e              ??         2Eh    .
        10002bb8 0f              ??         0Fh
        10002bb9 1f              ??         1Fh
        10002bba 84              ??         84h
        10002bbb 00              ??         00h
        10002bbc 00              ??         00h
        10002bbd 00              ??         00h
        10002bbe 00              ??         00h
        10002bbf 00              ??         00h
        10002bc0 6a              ??         6Ah    j
        10002bc1 00              ??         00h
        10002bc2 50              ??         50h    P
        10002bc3 48              ??         48h    H
        10002bc4 8d              ??         8Dh
        10002bc5 05              ??         05h
        10002bc6 36              ??         36h    6
        10002bc7 19              ??         19h
        10002bc8 00              ??         00h
        10002bc9 00              ??         00h
        10002bca e9              ??         E9h
        10002bcb 31              ??         31h    1
        10002bcc ff              ??         FFh
        10002bcd ff              ??         FFh
        10002bce ff              ??         FFh
        10002bcf 90              ??         90h
        10002bd0 6a              ??         6Ah    j
        10002bd1 00              ??         00h
        10002bd2 50              ??         50h    P
        10002bd3 48              ??         48h    H
        10002bd4 8d              ??         8Dh
        10002bd5 05              ??         05h
        10002bd6 96              ??         96h
        10002bd7 17              ??         17h
        10002bd8 00              ??         00h
        10002bd9 00              ??         00h
        10002bda e9              ??         E9h
        10002bdb 21              ??         21h    !
        10002bdc ff              ??         FFh
        10002bdd ff              ??         FFh
        10002bde ff              ??         FFh
        10002bdf 90              ??         90h
        10002be0 6a              ??         6Ah    j
        10002be1 02              ??         02h
        10002be2 eb              ??         EBh
        10002be3 c4              ??         C4h
        10002be4 66              ??         66h    f
        10002be5 66              ??         66h    f
        10002be6 66              ??         66h    f
        10002be7 2e              ??         2Eh    .
        10002be8 0f              ??         0Fh
        10002be9 1f              ??         1Fh
        10002bea 84              ??         84h
        10002beb 00              ??         00h
        10002bec 00              ??         00h
        10002bed 00              ??         00h
        10002bee 00              ??         00h
        10002bef 00              ??         00h
        10002bf0 6a              ??         6Ah    j
        10002bf1 00              ??         00h
        10002bf2 50              ??         50h    P
        10002bf3 48              ??         48h    H
        10002bf4 8d              ??         8Dh
        10002bf5 05              ??         05h
        10002bf6 56              ??         56h    V
        10002bf7 19              ??         19h
        10002bf8 00              ??         00h
        10002bf9 00              ??         00h
        10002bfa e9              ??         E9h
        10002bfb 01              ??         01h
        10002bfc ff              ??         FFh
        10002bfd ff              ??         FFh
        10002bfe ff              ??         FFh
        10002bff 90              ??         90h
        10002c00 6a              ??         6Ah    j
        10002c01 00              ??         00h
        10002c02 50              ??         50h    P
        10002c03 48              ??         48h    H
        10002c04 8d              ??         8Dh
        10002c05 05              ??         05h
        10002c06 96              ??         96h
        10002c07 19              ??         19h
        10002c08 00              ??         00h
        10002c09 00              ??         00h
        10002c0a e9              ??         E9h
        10002c0b f1              ??         F1h
        10002c0c fe              ??         FEh
        10002c0d ff              ??         FFh
        10002c0e ff              ??         FFh
        10002c0f 90              ??         90h
        10002c10 6a              ??         6Ah    j
        10002c11 00              ??         00h
        10002c12 50              ??         50h    P
        10002c13 48              ??         48h    H
        10002c14 8d              ??         8Dh
        10002c15 05              ??         05h
        10002c16 d6              ??         D6h
        10002c17 19              ??         19h
        10002c18 00              ??         00h
        10002c19 00              ??         00h
        10002c1a e9              ??         E9h
        10002c1b e1              ??         E1h
        10002c1c fe              ??         FEh
        10002c1d ff              ??         FFh
        10002c1e ff              ??         FFh
        10002c1f 90              ??         90h
        10002c20 6a              ??         6Ah    j
        10002c21 00              ??         00h
        10002c22 50              ??         50h    P
        10002c23 48              ??         48h    H
        10002c24 8d              ??         8Dh
        10002c25 05              ??         05h
        10002c26 16              ??         16h
        10002c27 1a              ??         1Ah
        10002c28 00              ??         00h
        10002c29 00              ??         00h
        10002c2a e9              ??         E9h
        10002c2b d1              ??         D1h
        10002c2c fe              ??         FEh
        10002c2d ff              ??         FFh
        10002c2e ff              ??         FFh
        10002c2f 90              ??         90h
        10002c30 6a              ??         6Ah    j
        10002c31 00              ??         00h
        10002c32 50              ??         50h    P
        10002c33 48              ??         48h    H
        10002c34 8d              ??         8Dh
        10002c35 05              ??         05h
        10002c36 86              ??         86h
        10002c37 17              ??         17h
        10002c38 00              ??         00h
        10002c39 00              ??         00h
        10002c3a e9              ??         E9h
        10002c3b c1              ??         C1h
        10002c3c fe              ??         FEh
        10002c3d ff              ??         FFh
        10002c3e ff              ??         FFh
        10002c3f 90              ??         90h
        10002c40 50              ??         50h    P
        10002c41 48              ??         48h    H
        10002c42 8d              ??         8Dh
        10002c43 05              ??         05h
        10002c44 48              ??         48h    H
        10002c45 1a              ??         1Ah
        10002c46 00              ??         00h
        10002c47 00              ??         00h
        10002c48 e9              ??         E9h
        10002c49 b3              ??         B3h
        10002c4a fe              ??         FEh
        10002c4b ff              ??         FFh
        10002c4c ff              ??         FFh
        10002c4d 0f              ??         0Fh
        10002c4e 1f              ??         1Fh
        10002c4f 00              ??         00h
        10002c50 6a              ??         6Ah    j
        10002c51 00              ??         00h
        10002c52 50              ??         50h    P
        10002c53 48              ??         48h    H
        10002c54 8d              ??         8Dh
        10002c55 05              ??         05h
        10002c56 86              ??         86h
        10002c57 1a              ??         1Ah
        10002c58 00              ??         00h
        10002c59 00              ??         00h
        10002c5a e9              ??         E9h
        10002c5b a1              ??         A1h
        10002c5c fe              ??         FEh
        10002c5d ff              ??         FFh
        10002c5e ff              ??         FFh
        10002c5f 90              ??         90h
        10002c60 50              ??         50h    P
        10002c61 48              ??         48h    H
        10002c62 8d              ??         8Dh
        10002c63 05              ??         05h
        10002c64 c8              ??         C8h
        10002c65 1a              ??         1Ah
        10002c66 00              ??         00h
        10002c67 00              ??         00h
        10002c68 e9              ??         E9h
        10002c69 93              ??         93h
        10002c6a fe              ??         FEh
        10002c6b ff              ??         FFh
        10002c6c ff              ??         FFh
        10002c6d 0f              ??         0Fh
        10002c6e 1f              ??         1Fh
        10002c6f 00              ??         00h
        10002c70 50              ??         50h    P
        10002c71 48              ??         48h    H
        10002c72 8d              ??         8Dh
        10002c73 05              ??         05h
        10002c74 08              ??         08h
        10002c75 1b              ??         1Bh
        10002c76 00              ??         00h
        10002c77 00              ??         00h
        10002c78 e9              ??         E9h
        10002c79 83              ??         83h
        10002c7a fe              ??         FEh
        10002c7b ff              ??         FFh
        10002c7c ff              ??         FFh
        10002c7d 0f              ??         0Fh
        10002c7e 1f              ??         1Fh
        10002c7f 00              ??         00h
        10002c80 50              ??         50h    P
        10002c81 48              ??         48h    H
        10002c82 8d              ??         8Dh
        10002c83 05              ??         05h
        10002c84 48              ??         48h    H
        10002c85 1b              ??         1Bh
        10002c86 00              ??         00h
        10002c87 00              ??         00h
        10002c88 e9              ??         E9h
        10002c89 73              ??         73h    s
        10002c8a fe              ??         FEh
        10002c8b ff              ??         FFh
        10002c8c ff              ??         FFh
        10002c8d 0f              ??         0Fh
        10002c8e 1f              ??         1Fh
        10002c8f 00              ??         00h
        10002c90 50              ??         50h    P
        10002c91 48              ??         48h    H
        10002c92 8d              ??         8Dh
        10002c93 05              ??         05h
        10002c94 88              ??         88h
        10002c95 1b              ??         1Bh
        10002c96 00              ??         00h
        10002c97 00              ??         00h
        10002c98 e9              ??         E9h
        10002c99 63              ??         63h    c
        10002c9a fe              ??         FEh
        10002c9b ff              ??         FFh
        10002c9c ff              ??         FFh
        10002c9d 0f              ??         0Fh
        10002c9e 1f              ??         1Fh
        10002c9f 00              ??         00h
        10002ca0 50              ??         50h    P
        10002ca1 48              ??         48h    H
        10002ca2 8d              ??         8Dh
        10002ca3 05              ??         05h
        10002ca4 a8              ??         A8h
        10002ca5 17              ??         17h
        10002ca6 00              ??         00h
        10002ca7 00              ??         00h
        10002ca8 e9              ??         E9h
        10002ca9 53              ??         53h    S
        10002caa fe              ??         FEh
        10002cab ff              ??         FFh
        10002cac ff              ??         FFh
        10002cad 0f              ??         0Fh
        10002cae 1f              ??         1Fh
        10002caf 00              ??         00h
        10002cb0 6a              ??         6Ah    j
        10002cb1 00              ??         00h
        10002cb2 50              ??         50h    P
        10002cb3 48              ??         48h    H
        10002cb4 8d              ??         8Dh
        10002cb5 05              ??         05h
        10002cb6 b6              ??         B6h
        10002cb7 1b              ??         1Bh
        10002cb8 00              ??         00h
        10002cb9 00              ??         00h
        10002cba e9              ??         E9h
        10002cbb 41              ??         41h    A
        10002cbc fe              ??         FEh
        10002cbd ff              ??         FFh
        10002cbe ff              ??         FFh
        10002cbf 90              ??         90h
        10002cc0 6a              ??         6Ah    j
        10002cc1 00              ??         00h
        10002cc2 50              ??         50h    P
        10002cc3 48              ??         48h    H
        10002cc4 8d              ??         8Dh
        10002cc5 05              ??         05h
        10002cc6 f6              ??         F6h
        10002cc7 1b              ??         1Bh
        10002cc8 00              ??         00h
        10002cc9 00              ??         00h
        10002cca e9              ??         E9h
        10002ccb 31              ??         31h    1
        10002ccc fe              ??         FEh
        10002ccd ff              ??         FFh
        10002cce ff              ??         FFh
        10002ccf 90              ??         90h
        10002cd0 50              ??         50h    P
        10002cd1 48              ??         48h    H
        10002cd2 8d              ??         8Dh
        10002cd3 05              ??         05h
        10002cd4 38              ??         38h    8
        10002cd5 1c              ??         1Ch
        10002cd6 00              ??         00h
        10002cd7 00              ??         00h
        10002cd8 e9              ??         E9h
        10002cd9 23              ??         23h    #
        10002cda fe              ??         FEh
        10002cdb ff              ??         FFh
        10002cdc ff              ??         FFh
        10002cdd 0f              ??         0Fh
        10002cde 1f              ??         1Fh
        10002cdf 00              ??         00h
        10002ce0 6a              ??         6Ah    j
        10002ce1 00              ??         00h
        10002ce2 50              ??         50h    P
        10002ce3 48              ??         48h    H
        10002ce4 8d              ??         8Dh
        10002ce5 05              ??         05h
        10002ce6 76              ??         76h    v
        10002ce7 1c              ??         1Ch
        10002ce8 00              ??         00h
        10002ce9 00              ??         00h
        10002cea e9              ??         E9h
        10002ceb 11              ??         11h
        10002cec fe              ??         FEh
        10002ced ff              ??         FFh
        10002cee ff              ??         FFh
        10002cef 90              ??         90h
        10002cf0 6a              ??         6Ah    j
        10002cf1 00              ??         00h
        10002cf2 50              ??         50h    P
        10002cf3 48              ??         48h    H
        10002cf4 8d              ??         8Dh
        10002cf5 05              ??         05h
        10002cf6 b6              ??         B6h
        10002cf7 1c              ??         1Ch
        10002cf8 00              ??         00h
        10002cf9 00              ??         00h
        10002cfa e9              ??         E9h
        10002cfb 01              ??         01h
        10002cfc fe              ??         FEh
        10002cfd ff              ??         FFh
        10002cfe ff              ??         FFh
        10002cff 90              ??         90h
        10002d00 6a              ??         6Ah    j
        10002d01 14              ??         14h
        10002d02 e9              ??         E9h
        10002d03 a1              ??         A1h
        10002d04 fe              ??         FEh
        10002d05 ff              ??         FFh
        10002d06 ff              ??         FFh
        10002d07 66              ??         66h    f
        10002d08 0f              ??         0Fh
        10002d09 1f              ??         1Fh
        10002d0a 84              ??         84h
        10002d0b 00              ??         00h
        10002d0c 00              ??         00h
        10002d0d 00              ??         00h
        10002d0e 00              ??         00h
        10002d0f 00              ??         00h
        10002d10 6a              ??         6Ah    j
        10002d11 15              ??         15h
        10002d12 e9              ??         E9h
        10002d13 91              ??         91h
        10002d14 fe              ??         FEh
        10002d15 ff              ??         FFh
        10002d16 ff              ??         FFh
        10002d17 66              ??         66h    f
        10002d18 0f              ??         0Fh
        10002d19 1f              ??         1Fh
        10002d1a 84              ??         84h
        10002d1b 00              ??         00h
        10002d1c 00              ??         00h
        10002d1d 00              ??         00h
        10002d1e 00              ??         00h
        10002d1f 00              ??         00h
        10002d20 6a              ??         6Ah    j
        10002d21 16              ??         16h
        10002d22 e9              ??         E9h
        10002d23 81              ??         81h
        10002d24 fe              ??         FEh
        10002d25 ff              ??         FFh
        10002d26 ff              ??         FFh
        10002d27 66              ??         66h    f
        10002d28 0f              ??         0Fh
        10002d29 1f              ??         1Fh
        10002d2a 84              ??         84h
        10002d2b 00              ??         00h
        10002d2c 00              ??         00h
        10002d2d 00              ??         00h
        10002d2e 00              ??         00h
        10002d2f 00              ??         00h
        10002d30 6a              ??         6Ah    j
        10002d31 17              ??         17h
        10002d32 e9              ??         E9h
        10002d33 71              ??         71h    q
        10002d34 fe              ??         FEh
        10002d35 ff              ??         FFh
        10002d36 ff              ??         FFh
        10002d37 66              ??         66h    f
        10002d38 0f              ??         0Fh
        10002d39 1f              ??         1Fh
        10002d3a 84              ??         84h
        10002d3b 00              ??         00h
        10002d3c 00              ??         00h
        10002d3d 00              ??         00h
        10002d3e 00              ??         00h
        10002d3f 00              ??         00h
        10002d40 6a              ??         6Ah    j
        10002d41 18              ??         18h
        10002d42 e9              ??         E9h
        10002d43 61              ??         61h    a
        10002d44 fe              ??         FEh
        10002d45 ff              ??         FFh
        10002d46 ff              ??         FFh
        10002d47 66              ??         66h    f
        10002d48 0f              ??         0Fh
        10002d49 1f              ??         1Fh
        10002d4a 84              ??         84h
        10002d4b 00              ??         00h
        10002d4c 00              ??         00h
        10002d4d 00              ??         00h
        10002d4e 00              ??         00h
        10002d4f 00              ??         00h
        10002d50 6a              ??         6Ah    j
        10002d51 19              ??         19h
        10002d52 e9              ??         E9h
        10002d53 51              ??         51h    Q
        10002d54 fe              ??         FEh
        10002d55 ff              ??         FFh
        10002d56 ff              ??         FFh
        10002d57 66              ??         66h    f
        10002d58 0f              ??         0Fh
        10002d59 1f              ??         1Fh
        10002d5a 84              ??         84h
        10002d5b 00              ??         00h
        10002d5c 00              ??         00h
        10002d5d 00              ??         00h
        10002d5e 00              ??         00h
        10002d5f 00              ??         00h
        10002d60 6a              ??         6Ah    j
        10002d61 1a              ??         1Ah
        10002d62 e9              ??         E9h
        10002d63 41              ??         41h    A
        10002d64 fe              ??         FEh
        10002d65 ff              ??         FFh
        10002d66 ff              ??         FFh
        10002d67 66              ??         66h    f
        10002d68 0f              ??         0Fh
        10002d69 1f              ??         1Fh
        10002d6a 84              ??         84h
        10002d6b 00              ??         00h
        10002d6c 00              ??         00h
        10002d6d 00              ??         00h
        10002d6e 00              ??         00h
        10002d6f 00              ??         00h
        10002d70 6a              ??         6Ah    j
        10002d71 1b              ??         1Bh
        10002d72 e9              ??         E9h
        10002d73 31              ??         31h    1
        10002d74 fe              ??         FEh
        10002d75 ff              ??         FFh
        10002d76 ff              ??         FFh
        10002d77 66              ??         66h    f
        10002d78 0f              ??         0Fh
        10002d79 1f              ??         1Fh
        10002d7a 84              ??         84h
        10002d7b 00              ??         00h
        10002d7c 00              ??         00h
        10002d7d 00              ??         00h
        10002d7e 00              ??         00h
        10002d7f 00              ??         00h
        10002d80 6a              ??         6Ah    j
        10002d81 1c              ??         1Ch
        10002d82 e9              ??         E9h
        10002d83 21              ??         21h    !
        10002d84 fe              ??         FEh
        10002d85 ff              ??         FFh
        10002d86 ff              ??         FFh
        10002d87 66              ??         66h    f
        10002d88 0f              ??         0Fh
        10002d89 1f              ??         1Fh
        10002d8a 84              ??         84h
        10002d8b 00              ??         00h
        10002d8c 00              ??         00h
        10002d8d 00              ??         00h
        10002d8e 00              ??         00h
        10002d8f 00              ??         00h
        10002d90 6a              ??         6Ah    j
        10002d91 1d              ??         1Dh
        10002d92 e9              ??         E9h
        10002d93 11              ??         11h
        10002d94 fe              ??         FEh
        10002d95 ff              ??         FFh
        10002d96 ff              ??         FFh
        10002d97 66              ??         66h    f
        10002d98 0f              ??         0Fh
        10002d99 1f              ??         1Fh
        10002d9a 84              ??         84h
        10002d9b 00              ??         00h
        10002d9c 00              ??         00h
        10002d9d 00              ??         00h
        10002d9e 00              ??         00h
        10002d9f 00              ??         00h
        10002da0 6a              ??         6Ah    j
        10002da1 1e              ??         1Eh
        10002da2 e9              ??         E9h
        10002da3 01              ??         01h
        10002da4 fe              ??         FEh
        10002da5 ff              ??         FFh
        10002da6 ff              ??         FFh
        10002da7 66              ??         66h    f
        10002da8 0f              ??         0Fh
        10002da9 1f              ??         1Fh
        10002daa 84              ??         84h
        10002dab 00              ??         00h
        10002dac 00              ??         00h
        10002dad 00              ??         00h
        10002dae 00              ??         00h
        10002daf 00              ??         00h
        10002db0 6a              ??         6Ah    j
        10002db1 1f              ??         1Fh
        10002db2 e9              ??         E9h
        10002db3 f1              ??         F1h
        10002db4 fd              ??         FDh
        10002db5 ff              ??         FFh
        10002db6 ff              ??         FFh
        10002db7 66              ??         66h    f
        10002db8 0f              ??         0Fh
        10002db9 1f              ??         1Fh
        10002dba 84              ??         84h
        10002dbb 00              ??         00h
        10002dbc 00              ??         00h
        10002dbd 00              ??         00h
        10002dbe 00              ??         00h
        10002dbf 00              ??         00h
        10002dc0 6a              ??         6Ah    j
        10002dc1 20              ??         20h     
        10002dc2 e9              ??         E9h
        10002dc3 e1              ??         E1h
        10002dc4 fd              ??         FDh
        10002dc5 ff              ??         FFh
        10002dc6 ff              ??         FFh
        10002dc7 66              ??         66h    f
        10002dc8 0f              ??         0Fh
        10002dc9 1f              ??         1Fh
        10002dca 84              ??         84h
        10002dcb 00              ??         00h
        10002dcc 00              ??         00h
        10002dcd 00              ??         00h
        10002dce 00              ??         00h
        10002dcf 00              ??         00h
        10002dd0 6a              ??         6Ah    j
        10002dd1 21              ??         21h    !
        10002dd2 e9              ??         E9h
        10002dd3 d1              ??         D1h
        10002dd4 fd              ??         FDh
        10002dd5 ff              ??         FFh
        10002dd6 ff              ??         FFh
        10002dd7 66              ??         66h    f
        10002dd8 0f              ??         0Fh
        10002dd9 1f              ??         1Fh
        10002dda 84              ??         84h
        10002ddb 00              ??         00h
        10002ddc 00              ??         00h
        10002ddd 00              ??         00h
        10002dde 00              ??         00h
        10002ddf 00              ??         00h
        10002de0 6a              ??         6Ah    j
        10002de1 22              ??         22h    "
        10002de2 e9              ??         E9h
        10002de3 c1              ??         C1h
        10002de4 fd              ??         FDh
        10002de5 ff              ??         FFh
        10002de6 ff              ??         FFh
        10002de7 66              ??         66h    f
        10002de8 0f              ??         0Fh
        10002de9 1f              ??         1Fh
        10002dea 84              ??         84h
        10002deb 00              ??         00h
        10002dec 00              ??         00h
        10002ded 00              ??         00h
        10002dee 00              ??         00h
        10002def 00              ??         00h
        10002df0 6a              ??         6Ah    j
        10002df1 23              ??         23h    #
        10002df2 e9              ??         E9h
        10002df3 b1              ??         B1h
        10002df4 fd              ??         FDh
        10002df5 ff              ??         FFh
        10002df6 ff              ??         FFh
        10002df7 66              ??         66h    f
        10002df8 0f              ??         0Fh
        10002df9 1f              ??         1Fh
        10002dfa 84              ??         84h
        10002dfb 00              ??         00h
        10002dfc 00              ??         00h
        10002dfd 00              ??         00h
        10002dfe 00              ??         00h
        10002dff 00              ??         00h
        10002e00 6a              ??         6Ah    j
        10002e01 24              ??         24h    $
        10002e02 e9              ??         E9h
        10002e03 a1              ??         A1h
        10002e04 fd              ??         FDh
        10002e05 ff              ??         FFh
        10002e06 ff              ??         FFh
        10002e07 66              ??         66h    f
        10002e08 0f              ??         0Fh
        10002e09 1f              ??         1Fh
        10002e0a 84              ??         84h
        10002e0b 00              ??         00h
        10002e0c 00              ??         00h
        10002e0d 00              ??         00h
        10002e0e 00              ??         00h
        10002e0f 00              ??         00h
        10002e10 6a              ??         6Ah    j
        10002e11 25              ??         25h    %
        10002e12 e9              ??         E9h
        10002e13 91              ??         91h
        10002e14 fd              ??         FDh
        10002e15 ff              ??         FFh
        10002e16 ff              ??         FFh
        10002e17 66              ??         66h    f
        10002e18 0f              ??         0Fh
        10002e19 1f              ??         1Fh
        10002e1a 84              ??         84h
        10002e1b 00              ??         00h
        10002e1c 00              ??         00h
        10002e1d 00              ??         00h
        10002e1e 00              ??         00h
        10002e1f 00              ??         00h
        10002e20 6a              ??         6Ah    j
        10002e21 26              ??         26h    &
        10002e22 e9              ??         E9h
        10002e23 81              ??         81h
        10002e24 fd              ??         FDh
        10002e25 ff              ??         FFh
        10002e26 ff              ??         FFh
        10002e27 66              ??         66h    f
        10002e28 0f              ??         0Fh
        10002e29 1f              ??         1Fh
        10002e2a 84              ??         84h
        10002e2b 00              ??         00h
        10002e2c 00              ??         00h
        10002e2d 00              ??         00h
        10002e2e 00              ??         00h
        10002e2f 00              ??         00h
        10002e30 6a              ??         6Ah    j
        10002e31 27              ??         27h    '
        10002e32 e9              ??         E9h
        10002e33 71              ??         71h    q
        10002e34 fd              ??         FDh
        10002e35 ff              ??         FFh
        10002e36 ff              ??         FFh
        10002e37 66              ??         66h    f
        10002e38 0f              ??         0Fh
        10002e39 1f              ??         1Fh
        10002e3a 84              ??         84h
        10002e3b 00              ??         00h
        10002e3c 00              ??         00h
        10002e3d 00              ??         00h
        10002e3e 00              ??         00h
        10002e3f 00              ??         00h
        10002e40 6a              ??         6Ah    j
        10002e41 28              ??         28h    (
        10002e42 e9              ??         E9h
        10002e43 61              ??         61h    a
        10002e44 fd              ??         FDh
        10002e45 ff              ??         FFh
        10002e46 ff              ??         FFh
        10002e47 66              ??         66h    f
        10002e48 0f              ??         0Fh
        10002e49 1f              ??         1Fh
        10002e4a 84              ??         84h
        10002e4b 00              ??         00h
        10002e4c 00              ??         00h
        10002e4d 00              ??         00h
        10002e4e 00              ??         00h
        10002e4f 00              ??         00h
        10002e50 6a              ??         6Ah    j
        10002e51 29              ??         29h    )
        10002e52 e9              ??         E9h
        10002e53 51              ??         51h    Q
        10002e54 fd              ??         FDh
        10002e55 ff              ??         FFh
        10002e56 ff              ??         FFh
        10002e57 66              ??         66h    f
        10002e58 0f              ??         0Fh
        10002e59 1f              ??         1Fh
        10002e5a 84              ??         84h
        10002e5b 00              ??         00h
        10002e5c 00              ??         00h
        10002e5d 00              ??         00h
        10002e5e 00              ??         00h
        10002e5f 00              ??         00h
        10002e60 6a              ??         6Ah    j
        10002e61 2a              ??         2Ah    *
        10002e62 e9              ??         E9h
        10002e63 41              ??         41h    A
        10002e64 fd              ??         FDh
        10002e65 ff              ??         FFh
        10002e66 ff              ??         FFh
        10002e67 66              ??         66h    f
        10002e68 0f              ??         0Fh
        10002e69 1f              ??         1Fh
        10002e6a 84              ??         84h
        10002e6b 00              ??         00h
        10002e6c 00              ??         00h
        10002e6d 00              ??         00h
        10002e6e 00              ??         00h
        10002e6f 00              ??         00h
        10002e70 6a              ??         6Ah    j
        10002e71 2b              ??         2Bh    +
        10002e72 e9              ??         E9h
        10002e73 31              ??         31h    1
        10002e74 fd              ??         FDh
        10002e75 ff              ??         FFh
        10002e76 ff              ??         FFh
        10002e77 66              ??         66h    f
        10002e78 0f              ??         0Fh
        10002e79 1f              ??         1Fh
        10002e7a 84              ??         84h
        10002e7b 00              ??         00h
        10002e7c 00              ??         00h
        10002e7d 00              ??         00h
        10002e7e 00              ??         00h
        10002e7f 00              ??         00h
        10002e80 6a              ??         6Ah    j
        10002e81 2c              ??         2Ch    ,
        10002e82 e9              ??         E9h
        10002e83 21              ??         21h    !
        10002e84 fd              ??         FDh
        10002e85 ff              ??         FFh
        10002e86 ff              ??         FFh
        10002e87 66              ??         66h    f
        10002e88 0f              ??         0Fh
        10002e89 1f              ??         1Fh
        10002e8a 84              ??         84h
        10002e8b 00              ??         00h
        10002e8c 00              ??         00h
        10002e8d 00              ??         00h
        10002e8e 00              ??         00h
        10002e8f 00              ??         00h
        10002e90 6a              ??         6Ah    j
        10002e91 2d              ??         2Dh    -
        10002e92 e9              ??         E9h
        10002e93 11              ??         11h
        10002e94 fd              ??         FDh
        10002e95 ff              ??         FFh
        10002e96 ff              ??         FFh
        10002e97 66              ??         66h    f
        10002e98 0f              ??         0Fh
        10002e99 1f              ??         1Fh
        10002e9a 84              ??         84h
        10002e9b 00              ??         00h
        10002e9c 00              ??         00h
        10002e9d 00              ??         00h
        10002e9e 00              ??         00h
        10002e9f 00              ??         00h
        10002ea0 6a              ??         6Ah    j
        10002ea1 2e              ??         2Eh    .
        10002ea2 e9              ??         E9h
        10002ea3 01              ??         01h
        10002ea4 fd              ??         FDh
        10002ea5 ff              ??         FFh
        10002ea6 ff              ??         FFh
        10002ea7 66              ??         66h    f
        10002ea8 0f              ??         0Fh
        10002ea9 1f              ??         1Fh
        10002eaa 84              ??         84h
        10002eab 00              ??         00h
        10002eac 00              ??         00h
        10002ead 00              ??         00h
        10002eae 00              ??         00h
        10002eaf 00              ??         00h
        10002eb0 6a              ??         6Ah    j
        10002eb1 2f              ??         2Fh    /
        10002eb2 e9              ??         E9h
        10002eb3 f1              ??         F1h
        10002eb4 fc              ??         FCh
        10002eb5 ff              ??         FFh
        10002eb6 ff              ??         FFh
        10002eb7 66              ??         66h    f
        10002eb8 0f              ??         0Fh
        10002eb9 1f              ??         1Fh
        10002eba 84              ??         84h
        10002ebb 00              ??         00h
        10002ebc 00              ??         00h
        10002ebd 00              ??         00h
        10002ebe 00              ??         00h
        10002ebf 00              ??         00h
        10002ec0 6a              ??         6Ah    j
        10002ec1 30              ??         30h    0
        10002ec2 e9              ??         E9h
        10002ec3 e1              ??         E1h
        10002ec4 fc              ??         FCh
        10002ec5 ff              ??         FFh
        10002ec6 ff              ??         FFh
        10002ec7 66              ??         66h    f
        10002ec8 0f              ??         0Fh
        10002ec9 1f              ??         1Fh
        10002eca 84              ??         84h
        10002ecb 00              ??         00h
        10002ecc 00              ??         00h
        10002ecd 00              ??         00h
        10002ece 00              ??         00h
        10002ecf 00              ??         00h
        10002ed0 6a              ??         6Ah    j
        10002ed1 31              ??         31h    1
        10002ed2 e9              ??         E9h
        10002ed3 d1              ??         D1h
        10002ed4 fc              ??         FCh
        10002ed5 ff              ??         FFh
        10002ed6 ff              ??         FFh
        10002ed7 66              ??         66h    f
        10002ed8 0f              ??         0Fh
        10002ed9 1f              ??         1Fh
        10002eda 84              ??         84h
        10002edb 00              ??         00h
        10002edc 00              ??         00h
        10002edd 00              ??         00h
        10002ede 00              ??         00h
        10002edf 00              ??         00h
        10002ee0 6a              ??         6Ah    j
        10002ee1 32              ??         32h    2
        10002ee2 e9              ??         E9h
        10002ee3 c1              ??         C1h
        10002ee4 fc              ??         FCh
        10002ee5 ff              ??         FFh
        10002ee6 ff              ??         FFh
        10002ee7 66              ??         66h    f
        10002ee8 0f              ??         0Fh
        10002ee9 1f              ??         1Fh
        10002eea 84              ??         84h
        10002eeb 00              ??         00h
        10002eec 00              ??         00h
        10002eed 00              ??         00h
        10002eee 00              ??         00h
        10002eef 00              ??         00h
        10002ef0 6a              ??         6Ah    j
        10002ef1 33              ??         33h    3
        10002ef2 e9              ??         E9h
        10002ef3 b1              ??         B1h
        10002ef4 fc              ??         FCh
        10002ef5 ff              ??         FFh
        10002ef6 ff              ??         FFh
        10002ef7 66              ??         66h    f
        10002ef8 0f              ??         0Fh
        10002ef9 1f              ??         1Fh
        10002efa 84              ??         84h
        10002efb 00              ??         00h
        10002efc 00              ??         00h
        10002efd 00              ??         00h
        10002efe 00              ??         00h
        10002eff 00              ??         00h
        10002f00 6a              ??         6Ah    j
        10002f01 34              ??         34h    4
        10002f02 e9              ??         E9h
        10002f03 a1              ??         A1h
        10002f04 fc              ??         FCh
        10002f05 ff              ??         FFh
        10002f06 ff              ??         FFh
        10002f07 66              ??         66h    f
        10002f08 0f              ??         0Fh
        10002f09 1f              ??         1Fh
        10002f0a 84              ??         84h
        10002f0b 00              ??         00h
        10002f0c 00              ??         00h
        10002f0d 00              ??         00h
        10002f0e 00              ??         00h
        10002f0f 00              ??         00h
        10002f10 6a              ??         6Ah    j
        10002f11 35              ??         35h    5
        10002f12 e9              ??         E9h
        10002f13 91              ??         91h
        10002f14 fc              ??         FCh
        10002f15 ff              ??         FFh
        10002f16 ff              ??         FFh
        10002f17 66              ??         66h    f
        10002f18 0f              ??         0Fh
        10002f19 1f              ??         1Fh
        10002f1a 84              ??         84h
        10002f1b 00              ??         00h
        10002f1c 00              ??         00h
        10002f1d 00              ??         00h
        10002f1e 00              ??         00h
        10002f1f 00              ??         00h
        10002f20 6a              ??         6Ah    j
        10002f21 36              ??         36h    6
        10002f22 e9              ??         E9h
        10002f23 81              ??         81h
        10002f24 fc              ??         FCh
        10002f25 ff              ??         FFh
        10002f26 ff              ??         FFh
        10002f27 66              ??         66h    f
        10002f28 0f              ??         0Fh
        10002f29 1f              ??         1Fh
        10002f2a 84              ??         84h
        10002f2b 00              ??         00h
        10002f2c 00              ??         00h
        10002f2d 00              ??         00h
        10002f2e 00              ??         00h
        10002f2f 00              ??         00h
        10002f30 6a              ??         6Ah    j
        10002f31 37              ??         37h    7
        10002f32 e9              ??         E9h
        10002f33 71              ??         71h    q
        10002f34 fc              ??         FCh
        10002f35 ff              ??         FFh
        10002f36 ff              ??         FFh
        10002f37 66              ??         66h    f
        10002f38 0f              ??         0Fh
        10002f39 1f              ??         1Fh
        10002f3a 84              ??         84h
        10002f3b 00              ??         00h
        10002f3c 00              ??         00h
        10002f3d 00              ??         00h
        10002f3e 00              ??         00h
        10002f3f 00              ??         00h
        10002f40 6a              ??         6Ah    j
        10002f41 38              ??         38h    8
        10002f42 e9              ??         E9h
        10002f43 61              ??         61h    a
        10002f44 fc              ??         FCh
        10002f45 ff              ??         FFh
        10002f46 ff              ??         FFh
        10002f47 66              ??         66h    f
        10002f48 0f              ??         0Fh
        10002f49 1f              ??         1Fh
        10002f4a 84              ??         84h
        10002f4b 00              ??         00h
        10002f4c 00              ??         00h
        10002f4d 00              ??         00h
        10002f4e 00              ??         00h
        10002f4f 00              ??         00h
        10002f50 6a              ??         6Ah    j
        10002f51 39              ??         39h    9
        10002f52 e9              ??         E9h
        10002f53 51              ??         51h    Q
        10002f54 fc              ??         FCh
        10002f55 ff              ??         FFh
        10002f56 ff              ??         FFh
        10002f57 66              ??         66h    f
        10002f58 0f              ??         0Fh
        10002f59 1f              ??         1Fh
        10002f5a 84              ??         84h
        10002f5b 00              ??         00h
        10002f5c 00              ??         00h
        10002f5d 00              ??         00h
        10002f5e 00              ??         00h
        10002f5f 00              ??         00h
        10002f60 6a              ??         6Ah    j
        10002f61 3a              ??         3Ah    :
        10002f62 e9              ??         E9h
        10002f63 41              ??         41h    A
        10002f64 fc              ??         FCh
        10002f65 ff              ??         FFh
        10002f66 ff              ??         FFh
        10002f67 66              ??         66h    f
        10002f68 0f              ??         0Fh
        10002f69 1f              ??         1Fh
        10002f6a 84              ??         84h
        10002f6b 00              ??         00h
        10002f6c 00              ??         00h
        10002f6d 00              ??         00h
        10002f6e 00              ??         00h
        10002f6f 00              ??         00h
        10002f70 6a              ??         6Ah    j
        10002f71 3b              ??         3Bh    ;
        10002f72 e9              ??         E9h
        10002f73 31              ??         31h    1
        10002f74 fc              ??         FCh
        10002f75 ff              ??         FFh
        10002f76 ff              ??         FFh
        10002f77 66              ??         66h    f
        10002f78 0f              ??         0Fh
        10002f79 1f              ??         1Fh
        10002f7a 84              ??         84h
        10002f7b 00              ??         00h
        10002f7c 00              ??         00h
        10002f7d 00              ??         00h
        10002f7e 00              ??         00h
        10002f7f 00              ??         00h
        10002f80 6a              ??         6Ah    j
        10002f81 3c              ??         3Ch    <
        10002f82 e9              ??         E9h
        10002f83 21              ??         21h    !
        10002f84 fc              ??         FCh
        10002f85 ff              ??         FFh
        10002f86 ff              ??         FFh
        10002f87 66              ??         66h    f
        10002f88 0f              ??         0Fh
        10002f89 1f              ??         1Fh
        10002f8a 84              ??         84h
        10002f8b 00              ??         00h
        10002f8c 00              ??         00h
        10002f8d 00              ??         00h
        10002f8e 00              ??         00h
        10002f8f 00              ??         00h
        10002f90 6a              ??         6Ah    j
        10002f91 3d              ??         3Dh    =
        10002f92 e9              ??         E9h
        10002f93 11              ??         11h
        10002f94 fc              ??         FCh
        10002f95 ff              ??         FFh
        10002f96 ff              ??         FFh
        10002f97 66              ??         66h    f
        10002f98 0f              ??         0Fh
        10002f99 1f              ??         1Fh
        10002f9a 84              ??         84h
        10002f9b 00              ??         00h
        10002f9c 00              ??         00h
        10002f9d 00              ??         00h
        10002f9e 00              ??         00h
        10002f9f 00              ??         00h
        10002fa0 6a              ??         6Ah    j
        10002fa1 3e              ??         3Eh    >
        10002fa2 e9              ??         E9h
        10002fa3 01              ??         01h
        10002fa4 fc              ??         FCh
        10002fa5 ff              ??         FFh
        10002fa6 ff              ??         FFh
        10002fa7 66              ??         66h    f
        10002fa8 0f              ??         0Fh
        10002fa9 1f              ??         1Fh
        10002faa 84              ??         84h
        10002fab 00              ??         00h
        10002fac 00              ??         00h
        10002fad 00              ??         00h
        10002fae 00              ??         00h
        10002faf 00              ??         00h
        10002fb0 6a              ??         6Ah    j
        10002fb1 3f              ??         3Fh    ?
        10002fb2 e9              ??         E9h
        10002fb3 f1              ??         F1h
        10002fb4 fb              ??         FBh
        10002fb5 ff              ??         FFh
        10002fb6 ff              ??         FFh
        10002fb7 66              ??         66h    f
        10002fb8 0f              ??         0Fh
        10002fb9 1f              ??         1Fh
        10002fba 84              ??         84h
        10002fbb 00              ??         00h
        10002fbc 00              ??         00h
        10002fbd 00              ??         00h
        10002fbe 00              ??         00h
        10002fbf 00              ??         00h
        10002fc0 6a              ??         6Ah    j
        10002fc1 40              ??         40h    @
        10002fc2 e9              ??         E9h
        10002fc3 e1              ??         E1h
        10002fc4 fb              ??         FBh
        10002fc5 ff              ??         FFh
        10002fc6 ff              ??         FFh
        10002fc7 66              ??         66h    f
        10002fc8 0f              ??         0Fh
        10002fc9 1f              ??         1Fh
        10002fca 84              ??         84h
        10002fcb 00              ??         00h
        10002fcc 00              ??         00h
        10002fcd 00              ??         00h
        10002fce 00              ??         00h
        10002fcf 00              ??         00h
        10002fd0 6a              ??         6Ah    j
        10002fd1 41              ??         41h    A
        10002fd2 e9              ??         E9h
        10002fd3 d1              ??         D1h
        10002fd4 fb              ??         FBh
        10002fd5 ff              ??         FFh
        10002fd6 ff              ??         FFh
        10002fd7 66              ??         66h    f
        10002fd8 0f              ??         0Fh
        10002fd9 1f              ??         1Fh
        10002fda 84              ??         84h
        10002fdb 00              ??         00h
        10002fdc 00              ??         00h
        10002fdd 00              ??         00h
        10002fde 00              ??         00h
        10002fdf 00              ??         00h
        10002fe0 6a              ??         6Ah    j
        10002fe1 42              ??         42h    B
        10002fe2 e9              ??         E9h
        10002fe3 c1              ??         C1h
        10002fe4 fb              ??         FBh
        10002fe5 ff              ??         FFh
        10002fe6 ff              ??         FFh
        10002fe7 66              ??         66h    f
        10002fe8 0f              ??         0Fh
        10002fe9 1f              ??         1Fh
        10002fea 84              ??         84h
        10002feb 00              ??         00h
        10002fec 00              ??         00h
        10002fed 00              ??         00h
        10002fee 00              ??         00h
        10002fef 00              ??         00h
        10002ff0 6a              ??         6Ah    j
        10002ff1 43              ??         43h    C
        10002ff2 e9              ??         E9h
        10002ff3 b1              ??         B1h
        10002ff4 fb              ??         FBh
        10002ff5 ff              ??         FFh
        10002ff6 ff              ??         FFh
        10002ff7 66              ??         66h    f
        10002ff8 0f              ??         0Fh
        10002ff9 1f              ??         1Fh
        10002ffa 84              ??         84h
        10002ffb 00              ??         00h
        10002ffc 00              ??         00h
        10002ffd 00              ??         00h
        10002ffe 00              ??         00h
        10002fff 00              ??         00h
                             DAT_10003000                                    XREF[1]:     FUN_10001ad0:10001daa(*)  
        10003000 6a              ??         6Ah    j
        10003001 44              ??         44h    D
        10003002 e9              ??         E9h
        10003003 a1              ??         A1h
        10003004 fb              ??         FBh
        10003005 ff              ??         FFh
        10003006 ff              ??         FFh
        10003007 66              ??         66h    f
        10003008 0f              ??         0Fh
        10003009 1f              ??         1Fh
        1000300a 84              ??         84h
        1000300b 00              ??         00h
        1000300c 00              ??         00h
        1000300d 00              ??         00h
        1000300e 00              ??         00h
        1000300f 00              ??         00h
        10003010 6a              ??         6Ah    j
        10003011 45              ??         45h    E
        10003012 e9              ??         E9h
        10003013 91              ??         91h
        10003014 fb              ??         FBh
        10003015 ff              ??         FFh
        10003016 ff              ??         FFh
        10003017 66              ??         66h    f
        10003018 0f              ??         0Fh
        10003019 1f              ??         1Fh
        1000301a 84              ??         84h
        1000301b 00              ??         00h
        1000301c 00              ??         00h
        1000301d 00              ??         00h
        1000301e 00              ??         00h
        1000301f 00              ??         00h
        10003020 6a              ??         6Ah    j
        10003021 46              ??         46h    F
        10003022 e9              ??         E9h
        10003023 81              ??         81h
        10003024 fb              ??         FBh
        10003025 ff              ??         FFh
        10003026 ff              ??         FFh
        10003027 66              ??         66h    f
        10003028 0f              ??         0Fh
        10003029 1f              ??         1Fh
        1000302a 84              ??         84h
        1000302b 00              ??         00h
        1000302c 00              ??         00h
        1000302d 00              ??         00h
        1000302e 00              ??         00h
        1000302f 00              ??         00h
        10003030 6a              ??         6Ah    j
        10003031 47              ??         47h    G
        10003032 e9              ??         E9h
        10003033 71              ??         71h    q
        10003034 fb              ??         FBh
        10003035 ff              ??         FFh
        10003036 ff              ??         FFh
        10003037 66              ??         66h    f
        10003038 0f              ??         0Fh
        10003039 1f              ??         1Fh
        1000303a 84              ??         84h
        1000303b 00              ??         00h
        1000303c 00              ??         00h
        1000303d 00              ??         00h
        1000303e 00              ??         00h
        1000303f 00              ??         00h
        10003040 6a              ??         6Ah    j
        10003041 48              ??         48h    H
        10003042 e9              ??         E9h
        10003043 61              ??         61h    a
        10003044 fb              ??         FBh
        10003045 ff              ??         FFh
        10003046 ff              ??         FFh
        10003047 66              ??         66h    f
        10003048 0f              ??         0Fh
        10003049 1f              ??         1Fh
        1000304a 84              ??         84h
        1000304b 00              ??         00h
        1000304c 00              ??         00h
        1000304d 00              ??         00h
        1000304e 00              ??         00h
        1000304f 00              ??         00h
        10003050 6a              ??         6Ah    j
        10003051 49              ??         49h    I
        10003052 e9              ??         E9h
        10003053 51              ??         51h    Q
        10003054 fb              ??         FBh
        10003055 ff              ??         FFh
        10003056 ff              ??         FFh
        10003057 66              ??         66h    f
        10003058 0f              ??         0Fh
        10003059 1f              ??         1Fh
        1000305a 84              ??         84h
        1000305b 00              ??         00h
        1000305c 00              ??         00h
        1000305d 00              ??         00h
        1000305e 00              ??         00h
        1000305f 00              ??         00h
        10003060 6a              ??         6Ah    j
        10003061 4a              ??         4Ah    J
        10003062 e9              ??         E9h
        10003063 41              ??         41h    A
        10003064 fb              ??         FBh
        10003065 ff              ??         FFh
        10003066 ff              ??         FFh
        10003067 66              ??         66h    f
        10003068 0f              ??         0Fh
        10003069 1f              ??         1Fh
        1000306a 84              ??         84h
        1000306b 00              ??         00h
        1000306c 00              ??         00h
        1000306d 00              ??         00h
        1000306e 00              ??         00h
        1000306f 00              ??         00h
        10003070 6a              ??         6Ah    j
        10003071 4b              ??         4Bh    K
        10003072 e9              ??         E9h
        10003073 31              ??         31h    1
        10003074 fb              ??         FBh
        10003075 ff              ??         FFh
        10003076 ff              ??         FFh
        10003077 66              ??         66h    f
        10003078 0f              ??         0Fh
        10003079 1f              ??         1Fh
        1000307a 84              ??         84h
        1000307b 00              ??         00h
        1000307c 00              ??         00h
        1000307d 00              ??         00h
        1000307e 00              ??         00h
        1000307f 00              ??         00h
        10003080 6a              ??         6Ah    j
        10003081 4c              ??         4Ch    L
        10003082 e9              ??         E9h
        10003083 21              ??         21h    !
        10003084 fb              ??         FBh
        10003085 ff              ??         FFh
        10003086 ff              ??         FFh
        10003087 66              ??         66h    f
        10003088 0f              ??         0Fh
        10003089 1f              ??         1Fh
        1000308a 84              ??         84h
        1000308b 00              ??         00h
        1000308c 00              ??         00h
        1000308d 00              ??         00h
        1000308e 00              ??         00h
        1000308f 00              ??         00h
        10003090 6a              ??         6Ah    j
        10003091 4d              ??         4Dh    M
        10003092 e9              ??         E9h
        10003093 11              ??         11h
        10003094 fb              ??         FBh
        10003095 ff              ??         FFh
        10003096 ff              ??         FFh
        10003097 66              ??         66h    f
        10003098 0f              ??         0Fh
        10003099 1f              ??         1Fh
        1000309a 84              ??         84h
        1000309b 00              ??         00h
        1000309c 00              ??         00h
        1000309d 00              ??         00h
        1000309e 00              ??         00h
        1000309f 00              ??         00h
        100030a0 6a              ??         6Ah    j
        100030a1 4e              ??         4Eh    N
        100030a2 e9              ??         E9h
        100030a3 01              ??         01h
        100030a4 fb              ??         FBh
        100030a5 ff              ??         FFh
        100030a6 ff              ??         FFh
        100030a7 66              ??         66h    f
        100030a8 0f              ??         0Fh
        100030a9 1f              ??         1Fh
        100030aa 84              ??         84h
        100030ab 00              ??         00h
        100030ac 00              ??         00h
        100030ad 00              ??         00h
        100030ae 00              ??         00h
        100030af 00              ??         00h
        100030b0 6a              ??         6Ah    j
        100030b1 4f              ??         4Fh    O
        100030b2 e9              ??         E9h
        100030b3 f1              ??         F1h
        100030b4 fa              ??         FAh
        100030b5 ff              ??         FFh
        100030b6 ff              ??         FFh
        100030b7 66              ??         66h    f
        100030b8 0f              ??         0Fh
        100030b9 1f              ??         1Fh
        100030ba 84              ??         84h
        100030bb 00              ??         00h
        100030bc 00              ??         00h
        100030bd 00              ??         00h
        100030be 00              ??         00h
        100030bf 00              ??         00h
        100030c0 6a              ??         6Ah    j
        100030c1 50              ??         50h    P
        100030c2 e9              ??         E9h
        100030c3 e1              ??         E1h
        100030c4 fa              ??         FAh
        100030c5 ff              ??         FFh
        100030c6 ff              ??         FFh
        100030c7 66              ??         66h    f
        100030c8 0f              ??         0Fh
        100030c9 1f              ??         1Fh
        100030ca 84              ??         84h
        100030cb 00              ??         00h
        100030cc 00              ??         00h
        100030cd 00              ??         00h
        100030ce 00              ??         00h
        100030cf 00              ??         00h
        100030d0 6a              ??         6Ah    j
        100030d1 51              ??         51h    Q
        100030d2 e9              ??         E9h
        100030d3 d1              ??         D1h
        100030d4 fa              ??         FAh
        100030d5 ff              ??         FFh
        100030d6 ff              ??         FFh
        100030d7 66              ??         66h    f
        100030d8 0f              ??         0Fh
        100030d9 1f              ??         1Fh
        100030da 84              ??         84h
        100030db 00              ??         00h
        100030dc 00              ??         00h
        100030dd 00              ??         00h
        100030de 00              ??         00h
        100030df 00              ??         00h
        100030e0 6a              ??         6Ah    j
        100030e1 52              ??         52h    R
        100030e2 e9              ??         E9h
        100030e3 c1              ??         C1h
        100030e4 fa              ??         FAh
        100030e5 ff              ??         FFh
        100030e6 ff              ??         FFh
        100030e7 66              ??         66h    f
        100030e8 0f              ??         0Fh
        100030e9 1f              ??         1Fh
        100030ea 84              ??         84h
        100030eb 00              ??         00h
        100030ec 00              ??         00h
        100030ed 00              ??         00h
        100030ee 00              ??         00h
        100030ef 00              ??         00h
        100030f0 6a              ??         6Ah    j
        100030f1 53              ??         53h    S
        100030f2 e9              ??         E9h
        100030f3 b1              ??         B1h
        100030f4 fa              ??         FAh
        100030f5 ff              ??         FFh
        100030f6 ff              ??         FFh
        100030f7 66              ??         66h    f
        100030f8 0f              ??         0Fh
        100030f9 1f              ??         1Fh
        100030fa 84              ??         84h
        100030fb 00              ??         00h
        100030fc 00              ??         00h
        100030fd 00              ??         00h
        100030fe 00              ??         00h
        100030ff 00              ??         00h
        10003100 6a              ??         6Ah    j
        10003101 54              ??         54h    T
        10003102 e9              ??         E9h
        10003103 a1              ??         A1h
        10003104 fa              ??         FAh
        10003105 ff              ??         FFh
        10003106 ff              ??         FFh
        10003107 66              ??         66h    f
        10003108 0f              ??         0Fh
        10003109 1f              ??         1Fh
        1000310a 84              ??         84h
        1000310b 00              ??         00h
        1000310c 00              ??         00h
        1000310d 00              ??         00h
        1000310e 00              ??         00h
        1000310f 00              ??         00h
        10003110 6a              ??         6Ah    j
        10003111 55              ??         55h    U
        10003112 e9              ??         E9h
        10003113 91              ??         91h
        10003114 fa              ??         FAh
        10003115 ff              ??         FFh
        10003116 ff              ??         FFh
        10003117 66              ??         66h    f
        10003118 0f              ??         0Fh
        10003119 1f              ??         1Fh
        1000311a 84              ??         84h
        1000311b 00              ??         00h
        1000311c 00              ??         00h
        1000311d 00              ??         00h
        1000311e 00              ??         00h
        1000311f 00              ??         00h
        10003120 6a              ??         6Ah    j
        10003121 56              ??         56h    V
        10003122 e9              ??         E9h
        10003123 81              ??         81h
        10003124 fa              ??         FAh
        10003125 ff              ??         FFh
        10003126 ff              ??         FFh
        10003127 66              ??         66h    f
        10003128 0f              ??         0Fh
        10003129 1f              ??         1Fh
        1000312a 84              ??         84h
        1000312b 00              ??         00h
        1000312c 00              ??         00h
        1000312d 00              ??         00h
        1000312e 00              ??         00h
        1000312f 00              ??         00h
        10003130 6a              ??         6Ah    j
        10003131 57              ??         57h    W
        10003132 e9              ??         E9h
        10003133 71              ??         71h    q
        10003134 fa              ??         FAh
        10003135 ff              ??         FFh
        10003136 ff              ??         FFh
        10003137 66              ??         66h    f
        10003138 0f              ??         0Fh
        10003139 1f              ??         1Fh
        1000313a 84              ??         84h
        1000313b 00              ??         00h
        1000313c 00              ??         00h
        1000313d 00              ??         00h
        1000313e 00              ??         00h
        1000313f 00              ??         00h
        10003140 6a              ??         6Ah    j
        10003141 58              ??         58h    X
        10003142 e9              ??         E9h
        10003143 61              ??         61h    a
        10003144 fa              ??         FAh
        10003145 ff              ??         FFh
        10003146 ff              ??         FFh
        10003147 66              ??         66h    f
        10003148 0f              ??         0Fh
        10003149 1f              ??         1Fh
        1000314a 84              ??         84h
        1000314b 00              ??         00h
        1000314c 00              ??         00h
        1000314d 00              ??         00h
        1000314e 00              ??         00h
        1000314f 00              ??         00h
        10003150 6a              ??         6Ah    j
        10003151 59              ??         59h    Y
        10003152 e9              ??         E9h
        10003153 51              ??         51h    Q
        10003154 fa              ??         FAh
        10003155 ff              ??         FFh
        10003156 ff              ??         FFh
        10003157 66              ??         66h    f
        10003158 0f              ??         0Fh
        10003159 1f              ??         1Fh
        1000315a 84              ??         84h
        1000315b 00              ??         00h
        1000315c 00              ??         00h
        1000315d 00              ??         00h
        1000315e 00              ??         00h
        1000315f 00              ??         00h
        10003160 6a              ??         6Ah    j
        10003161 5a              ??         5Ah    Z
        10003162 e9              ??         E9h
        10003163 41              ??         41h    A
        10003164 fa              ??         FAh
        10003165 ff              ??         FFh
        10003166 ff              ??         FFh
        10003167 66              ??         66h    f
        10003168 0f              ??         0Fh
        10003169 1f              ??         1Fh
        1000316a 84              ??         84h
        1000316b 00              ??         00h
        1000316c 00              ??         00h
        1000316d 00              ??         00h
        1000316e 00              ??         00h
        1000316f 00              ??         00h
        10003170 6a              ??         6Ah    j
        10003171 5b              ??         5Bh    [
        10003172 e9              ??         E9h
        10003173 31              ??         31h    1
        10003174 fa              ??         FAh
        10003175 ff              ??         FFh
        10003176 ff              ??         FFh
        10003177 66              ??         66h    f
        10003178 0f              ??         0Fh
        10003179 1f              ??         1Fh
        1000317a 84              ??         84h
        1000317b 00              ??         00h
        1000317c 00              ??         00h
        1000317d 00              ??         00h
        1000317e 00              ??         00h
        1000317f 00              ??         00h
        10003180 6a              ??         6Ah    j
        10003181 5c              ??         5Ch    \
        10003182 e9              ??         E9h
        10003183 21              ??         21h    !
        10003184 fa              ??         FAh
        10003185 ff              ??         FFh
        10003186 ff              ??         FFh
        10003187 66              ??         66h    f
        10003188 0f              ??         0Fh
        10003189 1f              ??         1Fh
        1000318a 84              ??         84h
        1000318b 00              ??         00h
        1000318c 00              ??         00h
        1000318d 00              ??         00h
        1000318e 00              ??         00h
        1000318f 00              ??         00h
        10003190 6a              ??         6Ah    j
        10003191 5d              ??         5Dh    ]
        10003192 e9              ??         E9h
        10003193 11              ??         11h
        10003194 fa              ??         FAh
        10003195 ff              ??         FFh
        10003196 ff              ??         FFh
        10003197 66              ??         66h    f
        10003198 0f              ??         0Fh
        10003199 1f              ??         1Fh
        1000319a 84              ??         84h
        1000319b 00              ??         00h
        1000319c 00              ??         00h
        1000319d 00              ??         00h
        1000319e 00              ??         00h
        1000319f 00              ??         00h
        100031a0 6a              ??         6Ah    j
        100031a1 5e              ??         5Eh    ^
        100031a2 e9              ??         E9h
        100031a3 01              ??         01h
        100031a4 fa              ??         FAh
        100031a5 ff              ??         FFh
        100031a6 ff              ??         FFh
        100031a7 66              ??         66h    f
        100031a8 0f              ??         0Fh
        100031a9 1f              ??         1Fh
        100031aa 84              ??         84h
        100031ab 00              ??         00h
        100031ac 00              ??         00h
        100031ad 00              ??         00h
        100031ae 00              ??         00h
        100031af 00              ??         00h
        100031b0 6a              ??         6Ah    j
        100031b1 5f              ??         5Fh    _
        100031b2 e9              ??         E9h
        100031b3 f1              ??         F1h
        100031b4 f9              ??         F9h
        100031b5 ff              ??         FFh
        100031b6 ff              ??         FFh
        100031b7 66              ??         66h    f
        100031b8 0f              ??         0Fh
        100031b9 1f              ??         1Fh
        100031ba 84              ??         84h
        100031bb 00              ??         00h
        100031bc 00              ??         00h
        100031bd 00              ??         00h
        100031be 00              ??         00h
        100031bf 00              ??         00h
        100031c0 6a              ??         6Ah    j
        100031c1 60              ??         60h    `
        100031c2 e9              ??         E9h
        100031c3 e1              ??         E1h
        100031c4 f9              ??         F9h
        100031c5 ff              ??         FFh
        100031c6 ff              ??         FFh
        100031c7 66              ??         66h    f
        100031c8 0f              ??         0Fh
        100031c9 1f              ??         1Fh
        100031ca 84              ??         84h
        100031cb 00              ??         00h
        100031cc 00              ??         00h
        100031cd 00              ??         00h
        100031ce 00              ??         00h
        100031cf 00              ??         00h
        100031d0 6a              ??         6Ah    j
        100031d1 61              ??         61h    a
        100031d2 e9              ??         E9h
        100031d3 d1              ??         D1h
        100031d4 f9              ??         F9h
        100031d5 ff              ??         FFh
        100031d6 ff              ??         FFh
        100031d7 66              ??         66h    f
        100031d8 0f              ??         0Fh
        100031d9 1f              ??         1Fh
        100031da 84              ??         84h
        100031db 00              ??         00h
        100031dc 00              ??         00h
        100031dd 00              ??         00h
        100031de 00              ??         00h
        100031df 00              ??         00h
        100031e0 6a              ??         6Ah    j
        100031e1 62              ??         62h    b
        100031e2 e9              ??         E9h
        100031e3 c1              ??         C1h
        100031e4 f9              ??         F9h
        100031e5 ff              ??         FFh
        100031e6 ff              ??         FFh
        100031e7 66              ??         66h    f
        100031e8 0f              ??         0Fh
        100031e9 1f              ??         1Fh
        100031ea 84              ??         84h
        100031eb 00              ??         00h
        100031ec 00              ??         00h
        100031ed 00              ??         00h
        100031ee 00              ??         00h
        100031ef 00              ??         00h
        100031f0 6a              ??         6Ah    j
        100031f1 63              ??         63h    c
        100031f2 e9              ??         E9h
        100031f3 b1              ??         B1h
        100031f4 f9              ??         F9h
        100031f5 ff              ??         FFh
        100031f6 ff              ??         FFh
        100031f7 66              ??         66h    f
        100031f8 0f              ??         0Fh
        100031f9 1f              ??         1Fh
        100031fa 84              ??         84h
        100031fb 00              ??         00h
        100031fc 00              ??         00h
        100031fd 00              ??         00h
        100031fe 00              ??         00h
        100031ff 00              ??         00h
        10003200 6a              ??         6Ah    j
        10003201 64              ??         64h    d
        10003202 e9              ??         E9h
        10003203 a1              ??         A1h
        10003204 f9              ??         F9h
        10003205 ff              ??         FFh
        10003206 ff              ??         FFh
        10003207 66              ??         66h    f
        10003208 0f              ??         0Fh
        10003209 1f              ??         1Fh
        1000320a 84              ??         84h
        1000320b 00              ??         00h
        1000320c 00              ??         00h
        1000320d 00              ??         00h
        1000320e 00              ??         00h
        1000320f 00              ??         00h
        10003210 6a              ??         6Ah    j
        10003211 65              ??         65h    e
        10003212 e9              ??         E9h
        10003213 91              ??         91h
        10003214 f9              ??         F9h
        10003215 ff              ??         FFh
        10003216 ff              ??         FFh
        10003217 66              ??         66h    f
        10003218 0f              ??         0Fh
        10003219 1f              ??         1Fh
        1000321a 84              ??         84h
        1000321b 00              ??         00h
        1000321c 00              ??         00h
        1000321d 00              ??         00h
        1000321e 00              ??         00h
        1000321f 00              ??         00h
        10003220 6a              ??         6Ah    j
        10003221 66              ??         66h    f
        10003222 e9              ??         E9h
        10003223 81              ??         81h
        10003224 f9              ??         F9h
        10003225 ff              ??         FFh
        10003226 ff              ??         FFh
        10003227 66              ??         66h    f
        10003228 0f              ??         0Fh
        10003229 1f              ??         1Fh
        1000322a 84              ??         84h
        1000322b 00              ??         00h
        1000322c 00              ??         00h
        1000322d 00              ??         00h
        1000322e 00              ??         00h
        1000322f 00              ??         00h
        10003230 6a              ??         6Ah    j
        10003231 67              ??         67h    g
        10003232 e9              ??         E9h
        10003233 71              ??         71h    q
        10003234 f9              ??         F9h
        10003235 ff              ??         FFh
        10003236 ff              ??         FFh
        10003237 66              ??         66h    f
        10003238 0f              ??         0Fh
        10003239 1f              ??         1Fh
        1000323a 84              ??         84h
        1000323b 00              ??         00h
        1000323c 00              ??         00h
        1000323d 00              ??         00h
        1000323e 00              ??         00h
        1000323f 00              ??         00h
        10003240 6a              ??         6Ah    j
        10003241 68              ??         68h    h
        10003242 e9              ??         E9h
        10003243 61              ??         61h    a
        10003244 f9              ??         F9h
        10003245 ff              ??         FFh
        10003246 ff              ??         FFh
        10003247 66              ??         66h    f
        10003248 0f              ??         0Fh
        10003249 1f              ??         1Fh
        1000324a 84              ??         84h
        1000324b 00              ??         00h
        1000324c 00              ??         00h
        1000324d 00              ??         00h
        1000324e 00              ??         00h
        1000324f 00              ??         00h
        10003250 6a              ??         6Ah    j
        10003251 69              ??         69h    i
        10003252 e9              ??         E9h
        10003253 51              ??         51h    Q
        10003254 f9              ??         F9h
        10003255 ff              ??         FFh
        10003256 ff              ??         FFh
        10003257 66              ??         66h    f
        10003258 0f              ??         0Fh
        10003259 1f              ??         1Fh
        1000325a 84              ??         84h
        1000325b 00              ??         00h
        1000325c 00              ??         00h
        1000325d 00              ??         00h
        1000325e 00              ??         00h
        1000325f 00              ??         00h
        10003260 6a              ??         6Ah    j
        10003261 6a              ??         6Ah    j
        10003262 e9              ??         E9h
        10003263 41              ??         41h    A
        10003264 f9              ??         F9h
        10003265 ff              ??         FFh
        10003266 ff              ??         FFh
        10003267 66              ??         66h    f
        10003268 0f              ??         0Fh
        10003269 1f              ??         1Fh
        1000326a 84              ??         84h
        1000326b 00              ??         00h
        1000326c 00              ??         00h
        1000326d 00              ??         00h
        1000326e 00              ??         00h
        1000326f 00              ??         00h
        10003270 6a              ??         6Ah    j
        10003271 6b              ??         6Bh    k
        10003272 e9              ??         E9h
        10003273 31              ??         31h    1
        10003274 f9              ??         F9h
        10003275 ff              ??         FFh
        10003276 ff              ??         FFh
        10003277 66              ??         66h    f
        10003278 0f              ??         0Fh
        10003279 1f              ??         1Fh
        1000327a 84              ??         84h
        1000327b 00              ??         00h
        1000327c 00              ??         00h
        1000327d 00              ??         00h
        1000327e 00              ??         00h
        1000327f 00              ??         00h
        10003280 6a              ??         6Ah    j
        10003281 6c              ??         6Ch    l
        10003282 e9              ??         E9h
        10003283 21              ??         21h    !
        10003284 f9              ??         F9h
        10003285 ff              ??         FFh
        10003286 ff              ??         FFh
        10003287 66              ??         66h    f
        10003288 0f              ??         0Fh
        10003289 1f              ??         1Fh
        1000328a 84              ??         84h
        1000328b 00              ??         00h
        1000328c 00              ??         00h
        1000328d 00              ??         00h
        1000328e 00              ??         00h
        1000328f 00              ??         00h
        10003290 6a              ??         6Ah    j
        10003291 6d              ??         6Dh    m
        10003292 e9              ??         E9h
        10003293 11              ??         11h
        10003294 f9              ??         F9h
        10003295 ff              ??         FFh
        10003296 ff              ??         FFh
        10003297 66              ??         66h    f
        10003298 0f              ??         0Fh
        10003299 1f              ??         1Fh
        1000329a 84              ??         84h
        1000329b 00              ??         00h
        1000329c 00              ??         00h
        1000329d 00              ??         00h
        1000329e 00              ??         00h
        1000329f 00              ??         00h
        100032a0 6a              ??         6Ah    j
        100032a1 6e              ??         6Eh    n
        100032a2 e9              ??         E9h
        100032a3 01              ??         01h
        100032a4 f9              ??         F9h
        100032a5 ff              ??         FFh
        100032a6 ff              ??         FFh
        100032a7 66              ??         66h    f
        100032a8 0f              ??         0Fh
        100032a9 1f              ??         1Fh
        100032aa 84              ??         84h
        100032ab 00              ??         00h
        100032ac 00              ??         00h
        100032ad 00              ??         00h
        100032ae 00              ??         00h
        100032af 00              ??         00h
        100032b0 6a              ??         6Ah    j
        100032b1 6f              ??         6Fh    o
        100032b2 e9              ??         E9h
        100032b3 f1              ??         F1h
        100032b4 f8              ??         F8h
        100032b5 ff              ??         FFh
        100032b6 ff              ??         FFh
        100032b7 66              ??         66h    f
        100032b8 0f              ??         0Fh
        100032b9 1f              ??         1Fh
        100032ba 84              ??         84h
        100032bb 00              ??         00h
        100032bc 00              ??         00h
        100032bd 00              ??         00h
        100032be 00              ??         00h
        100032bf 00              ??         00h
        100032c0 6a              ??         6Ah    j
        100032c1 70              ??         70h    p
        100032c2 e9              ??         E9h
        100032c3 e1              ??         E1h
        100032c4 f8              ??         F8h
        100032c5 ff              ??         FFh
        100032c6 ff              ??         FFh
        100032c7 66              ??         66h    f
        100032c8 0f              ??         0Fh
        100032c9 1f              ??         1Fh
        100032ca 84              ??         84h
        100032cb 00              ??         00h
        100032cc 00              ??         00h
        100032cd 00              ??         00h
        100032ce 00              ??         00h
        100032cf 00              ??         00h
        100032d0 6a              ??         6Ah    j
        100032d1 71              ??         71h    q
        100032d2 e9              ??         E9h
        100032d3 d1              ??         D1h
        100032d4 f8              ??         F8h
        100032d5 ff              ??         FFh
        100032d6 ff              ??         FFh
        100032d7 66              ??         66h    f
        100032d8 0f              ??         0Fh
        100032d9 1f              ??         1Fh
        100032da 84              ??         84h
        100032db 00              ??         00h
        100032dc 00              ??         00h
        100032dd 00              ??         00h
        100032de 00              ??         00h
        100032df 00              ??         00h
        100032e0 6a              ??         6Ah    j
        100032e1 72              ??         72h    r
        100032e2 e9              ??         E9h
        100032e3 c1              ??         C1h
        100032e4 f8              ??         F8h
        100032e5 ff              ??         FFh
        100032e6 ff              ??         FFh
        100032e7 66              ??         66h    f
        100032e8 0f              ??         0Fh
        100032e9 1f              ??         1Fh
        100032ea 84              ??         84h
        100032eb 00              ??         00h
        100032ec 00              ??         00h
        100032ed 00              ??         00h
        100032ee 00              ??         00h
        100032ef 00              ??         00h
        100032f0 6a              ??         6Ah    j
        100032f1 73              ??         73h    s
        100032f2 e9              ??         E9h
        100032f3 b1              ??         B1h
        100032f4 f8              ??         F8h
        100032f5 ff              ??         FFh
        100032f6 ff              ??         FFh
        100032f7 66              ??         66h    f
        100032f8 0f              ??         0Fh
        100032f9 1f              ??         1Fh
        100032fa 84              ??         84h
        100032fb 00              ??         00h
        100032fc 00              ??         00h
        100032fd 00              ??         00h
        100032fe 00              ??         00h
        100032ff 00              ??         00h
        10003300 6a              ??         6Ah    j
        10003301 74              ??         74h    t
        10003302 e9              ??         E9h
        10003303 a1              ??         A1h
        10003304 f8              ??         F8h
        10003305 ff              ??         FFh
        10003306 ff              ??         FFh
        10003307 66              ??         66h    f
        10003308 0f              ??         0Fh
        10003309 1f              ??         1Fh
        1000330a 84              ??         84h
        1000330b 00              ??         00h
        1000330c 00              ??         00h
        1000330d 00              ??         00h
        1000330e 00              ??         00h
        1000330f 00              ??         00h
        10003310 6a              ??         6Ah    j
        10003311 75              ??         75h    u
        10003312 e9              ??         E9h
        10003313 91              ??         91h
        10003314 f8              ??         F8h
        10003315 ff              ??         FFh
        10003316 ff              ??         FFh
        10003317 66              ??         66h    f
        10003318 0f              ??         0Fh
        10003319 1f              ??         1Fh
        1000331a 84              ??         84h
        1000331b 00              ??         00h
        1000331c 00              ??         00h
        1000331d 00              ??         00h
        1000331e 00              ??         00h
        1000331f 00              ??         00h
        10003320 6a              ??         6Ah    j
        10003321 76              ??         76h    v
        10003322 e9              ??         E9h
        10003323 81              ??         81h
        10003324 f8              ??         F8h
        10003325 ff              ??         FFh
        10003326 ff              ??         FFh
        10003327 66              ??         66h    f
        10003328 0f              ??         0Fh
        10003329 1f              ??         1Fh
        1000332a 84              ??         84h
        1000332b 00              ??         00h
        1000332c 00              ??         00h
        1000332d 00              ??         00h
        1000332e 00              ??         00h
        1000332f 00              ??         00h
        10003330 6a              ??         6Ah    j
        10003331 77              ??         77h    w
        10003332 e9              ??         E9h
        10003333 71              ??         71h    q
        10003334 f8              ??         F8h
        10003335 ff              ??         FFh
        10003336 ff              ??         FFh
        10003337 66              ??         66h    f
        10003338 0f              ??         0Fh
        10003339 1f              ??         1Fh
        1000333a 84              ??         84h
        1000333b 00              ??         00h
        1000333c 00              ??         00h
        1000333d 00              ??         00h
        1000333e 00              ??         00h
        1000333f 00              ??         00h
        10003340 6a              ??         6Ah    j
        10003341 78              ??         78h    x
        10003342 e9              ??         E9h
        10003343 61              ??         61h    a
        10003344 f8              ??         F8h
        10003345 ff              ??         FFh
        10003346 ff              ??         FFh
        10003347 66              ??         66h    f
        10003348 0f              ??         0Fh
        10003349 1f              ??         1Fh
        1000334a 84              ??         84h
        1000334b 00              ??         00h
        1000334c 00              ??         00h
        1000334d 00              ??         00h
        1000334e 00              ??         00h
        1000334f 00              ??         00h
        10003350 6a              ??         6Ah    j
        10003351 79              ??         79h    y
        10003352 e9              ??         E9h
        10003353 51              ??         51h    Q
        10003354 f8              ??         F8h
        10003355 ff              ??         FFh
        10003356 ff              ??         FFh
        10003357 66              ??         66h    f
        10003358 0f              ??         0Fh
        10003359 1f              ??         1Fh
        1000335a 84              ??         84h
        1000335b 00              ??         00h
        1000335c 00              ??         00h
        1000335d 00              ??         00h
        1000335e 00              ??         00h
        1000335f 00              ??         00h
        10003360 6a              ??         6Ah    j
        10003361 7a              ??         7Ah    z
        10003362 e9              ??         E9h
        10003363 41              ??         41h    A
        10003364 f8              ??         F8h
        10003365 ff              ??         FFh
        10003366 ff              ??         FFh
        10003367 66              ??         66h    f
        10003368 0f              ??         0Fh
        10003369 1f              ??         1Fh
        1000336a 84              ??         84h
        1000336b 00              ??         00h
        1000336c 00              ??         00h
        1000336d 00              ??         00h
        1000336e 00              ??         00h
        1000336f 00              ??         00h
        10003370 6a              ??         6Ah    j
        10003371 7b              ??         7Bh    {
        10003372 e9              ??         E9h
        10003373 31              ??         31h    1
        10003374 f8              ??         F8h
        10003375 ff              ??         FFh
        10003376 ff              ??         FFh
        10003377 66              ??         66h    f
        10003378 0f              ??         0Fh
        10003379 1f              ??         1Fh
        1000337a 84              ??         84h
        1000337b 00              ??         00h
        1000337c 00              ??         00h
        1000337d 00              ??         00h
        1000337e 00              ??         00h
        1000337f 00              ??         00h
        10003380 6a              ??         6Ah    j
        10003381 7c              ??         7Ch    |
        10003382 e9              ??         E9h
        10003383 21              ??         21h    !
        10003384 f8              ??         F8h
        10003385 ff              ??         FFh
        10003386 ff              ??         FFh
        10003387 66              ??         66h    f
        10003388 0f              ??         0Fh
        10003389 1f              ??         1Fh
        1000338a 84              ??         84h
        1000338b 00              ??         00h
        1000338c 00              ??         00h
        1000338d 00              ??         00h
        1000338e 00              ??         00h
        1000338f 00              ??         00h
        10003390 6a              ??         6Ah    j
        10003391 7d              ??         7Dh    }
        10003392 e9              ??         E9h
        10003393 11              ??         11h
        10003394 f8              ??         F8h
        10003395 ff              ??         FFh
        10003396 ff              ??         FFh
        10003397 66              ??         66h    f
        10003398 0f              ??         0Fh
        10003399 1f              ??         1Fh
        1000339a 84              ??         84h
        1000339b 00              ??         00h
        1000339c 00              ??         00h
        1000339d 00              ??         00h
        1000339e 00              ??         00h
        1000339f 00              ??         00h
        100033a0 6a              ??         6Ah    j
        100033a1 7e              ??         7Eh    ~
        100033a2 e9              ??         E9h
        100033a3 01              ??         01h
        100033a4 f8              ??         F8h
        100033a5 ff              ??         FFh
        100033a6 ff              ??         FFh
        100033a7 66              ??         66h    f
        100033a8 0f              ??         0Fh
        100033a9 1f              ??         1Fh
        100033aa 84              ??         84h
        100033ab 00              ??         00h
        100033ac 00              ??         00h
        100033ad 00              ??         00h
        100033ae 00              ??         00h
        100033af 00              ??         00h
        100033b0 6a              ??         6Ah    j
        100033b1 7f              ??         7Fh    
        100033b2 e9              ??         E9h
        100033b3 f1              ??         F1h
        100033b4 f7              ??         F7h
        100033b5 ff              ??         FFh
        100033b6 ff              ??         FFh
        100033b7 66              ??         66h    f
        100033b8 0f              ??         0Fh
        100033b9 1f              ??         1Fh
        100033ba 84              ??         84h
        100033bb 00              ??         00h
        100033bc 00              ??         00h
        100033bd 00              ??         00h
        100033be 00              ??         00h
        100033bf 00              ??         00h
        100033c0 68              ??         68h    h
        100033c1 80              ??         80h
        100033c2 00              ??         00h
        100033c3 00              ??         00h
        100033c4 00              ??         00h
        100033c5 e9              ??         E9h
        100033c6 de              ??         DEh
        100033c7 f7              ??         F7h
        100033c8 ff              ??         FFh
        100033c9 ff              ??         FFh
        100033ca 66              ??         66h    f
        100033cb 0f              ??         0Fh
        100033cc 1f              ??         1Fh
        100033cd 44              ??         44h    D
        100033ce 00              ??         00h
        100033cf 00              ??         00h
        100033d0 68              ??         68h    h
        100033d1 81              ??         81h
        100033d2 00              ??         00h
        100033d3 00              ??         00h
        100033d4 00              ??         00h
        100033d5 e9              ??         E9h
        100033d6 ce              ??         CEh
        100033d7 f7              ??         F7h
        100033d8 ff              ??         FFh
        100033d9 ff              ??         FFh
        100033da 66              ??         66h    f
        100033db 0f              ??         0Fh
        100033dc 1f              ??         1Fh
        100033dd 44              ??         44h    D
        100033de 00              ??         00h
        100033df 00              ??         00h
        100033e0 68              ??         68h    h
        100033e1 82              ??         82h
        100033e2 00              ??         00h
        100033e3 00              ??         00h
        100033e4 00              ??         00h
        100033e5 e9              ??         E9h
        100033e6 be              ??         BEh
        100033e7 f7              ??         F7h
        100033e8 ff              ??         FFh
        100033e9 ff              ??         FFh
        100033ea 66              ??         66h    f
        100033eb 0f              ??         0Fh
        100033ec 1f              ??         1Fh
        100033ed 44              ??         44h    D
        100033ee 00              ??         00h
        100033ef 00              ??         00h
        100033f0 68              ??         68h    h
        100033f1 83              ??         83h
        100033f2 00              ??         00h
        100033f3 00              ??         00h
        100033f4 00              ??         00h
        100033f5 e9              ??         E9h
        100033f6 ae              ??         AEh
        100033f7 f7              ??         F7h
        100033f8 ff              ??         FFh
        100033f9 ff              ??         FFh
        100033fa 66              ??         66h    f
        100033fb 0f              ??         0Fh
        100033fc 1f              ??         1Fh
        100033fd 44              ??         44h    D
        100033fe 00              ??         00h
        100033ff 00              ??         00h
        10003400 68              ??         68h    h
        10003401 84              ??         84h
        10003402 00              ??         00h
        10003403 00              ??         00h
        10003404 00              ??         00h
        10003405 e9              ??         E9h
        10003406 9e              ??         9Eh
        10003407 f7              ??         F7h
        10003408 ff              ??         FFh
        10003409 ff              ??         FFh
        1000340a 66              ??         66h    f
        1000340b 0f              ??         0Fh
        1000340c 1f              ??         1Fh
        1000340d 44              ??         44h    D
        1000340e 00              ??         00h
        1000340f 00              ??         00h
        10003410 68              ??         68h    h
        10003411 85              ??         85h
        10003412 00              ??         00h
        10003413 00              ??         00h
        10003414 00              ??         00h
        10003415 e9              ??         E9h
        10003416 8e              ??         8Eh
        10003417 f7              ??         F7h
        10003418 ff              ??         FFh
        10003419 ff              ??         FFh
        1000341a 66              ??         66h    f
        1000341b 0f              ??         0Fh
        1000341c 1f              ??         1Fh
        1000341d 44              ??         44h    D
        1000341e 00              ??         00h
        1000341f 00              ??         00h
        10003420 68              ??         68h    h
        10003421 86              ??         86h
        10003422 00              ??         00h
        10003423 00              ??         00h
        10003424 00              ??         00h
        10003425 e9              ??         E9h
        10003426 7e              ??         7Eh    ~
        10003427 f7              ??         F7h
        10003428 ff              ??         FFh
        10003429 ff              ??         FFh
        1000342a 66              ??         66h    f
        1000342b 0f              ??         0Fh
        1000342c 1f              ??         1Fh
        1000342d 44              ??         44h    D
        1000342e 00              ??         00h
        1000342f 00              ??         00h
        10003430 68              ??         68h    h
        10003431 87              ??         87h
        10003432 00              ??         00h
        10003433 00              ??         00h
        10003434 00              ??         00h
        10003435 e9              ??         E9h
        10003436 6e              ??         6Eh    n
        10003437 f7              ??         F7h
        10003438 ff              ??         FFh
        10003439 ff              ??         FFh
        1000343a 66              ??         66h    f
        1000343b 0f              ??         0Fh
        1000343c 1f              ??         1Fh
        1000343d 44              ??         44h    D
        1000343e 00              ??         00h
        1000343f 00              ??         00h
        10003440 68              ??         68h    h
        10003441 88              ??         88h
        10003442 00              ??         00h
        10003443 00              ??         00h
        10003444 00              ??         00h
        10003445 e9              ??         E9h
        10003446 5e              ??         5Eh    ^
        10003447 f7              ??         F7h
        10003448 ff              ??         FFh
        10003449 ff              ??         FFh
        1000344a 66              ??         66h    f
        1000344b 0f              ??         0Fh
        1000344c 1f              ??         1Fh
        1000344d 44              ??         44h    D
        1000344e 00              ??         00h
        1000344f 00              ??         00h
        10003450 68              ??         68h    h
        10003451 89              ??         89h
        10003452 00              ??         00h
        10003453 00              ??         00h
        10003454 00              ??         00h
        10003455 e9              ??         E9h
        10003456 4e              ??         4Eh    N
        10003457 f7              ??         F7h
        10003458 ff              ??         FFh
        10003459 ff              ??         FFh
        1000345a 66              ??         66h    f
        1000345b 0f              ??         0Fh
        1000345c 1f              ??         1Fh
        1000345d 44              ??         44h    D
        1000345e 00              ??         00h
        1000345f 00              ??         00h
        10003460 68              ??         68h    h
        10003461 8a              ??         8Ah
        10003462 00              ??         00h
        10003463 00              ??         00h
        10003464 00              ??         00h
        10003465 e9              ??         E9h
        10003466 3e              ??         3Eh    >
        10003467 f7              ??         F7h
        10003468 ff              ??         FFh
        10003469 ff              ??         FFh
        1000346a 66              ??         66h    f
        1000346b 0f              ??         0Fh
        1000346c 1f              ??         1Fh
        1000346d 44              ??         44h    D
        1000346e 00              ??         00h
        1000346f 00              ??         00h
        10003470 68              ??         68h    h
        10003471 8b              ??         8Bh
        10003472 00              ??         00h
        10003473 00              ??         00h
        10003474 00              ??         00h
        10003475 e9              ??         E9h
        10003476 2e              ??         2Eh    .
        10003477 f7              ??         F7h
        10003478 ff              ??         FFh
        10003479 ff              ??         FFh
        1000347a 66              ??         66h    f
        1000347b 0f              ??         0Fh
        1000347c 1f              ??         1Fh
        1000347d 44              ??         44h    D
        1000347e 00              ??         00h
        1000347f 00              ??         00h
        10003480 68              ??         68h    h
        10003481 8c              ??         8Ch
        10003482 00              ??         00h
        10003483 00              ??         00h
        10003484 00              ??         00h
        10003485 e9              ??         E9h
        10003486 1e              ??         1Eh
        10003487 f7              ??         F7h
        10003488 ff              ??         FFh
        10003489 ff              ??         FFh
        1000348a 66              ??         66h    f
        1000348b 0f              ??         0Fh
        1000348c 1f              ??         1Fh
        1000348d 44              ??         44h    D
        1000348e 00              ??         00h
        1000348f 00              ??         00h
        10003490 68              ??         68h    h
        10003491 8d              ??         8Dh
        10003492 00              ??         00h
        10003493 00              ??         00h
        10003494 00              ??         00h
        10003495 e9              ??         E9h
        10003496 0e              ??         0Eh
        10003497 f7              ??         F7h
        10003498 ff              ??         FFh
        10003499 ff              ??         FFh
        1000349a 66              ??         66h    f
        1000349b 0f              ??         0Fh
        1000349c 1f              ??         1Fh
        1000349d 44              ??         44h    D
        1000349e 00              ??         00h
        1000349f 00              ??         00h
        100034a0 68              ??         68h    h
        100034a1 8e              ??         8Eh
        100034a2 00              ??         00h
        100034a3 00              ??         00h
        100034a4 00              ??         00h
        100034a5 e9              ??         E9h
        100034a6 fe              ??         FEh
        100034a7 f6              ??         F6h
        100034a8 ff              ??         FFh
        100034a9 ff              ??         FFh
        100034aa 66              ??         66h    f
        100034ab 0f              ??         0Fh
        100034ac 1f              ??         1Fh
        100034ad 44              ??         44h    D
        100034ae 00              ??         00h
        100034af 00              ??         00h
        100034b0 68              ??         68h    h
        100034b1 8f              ??         8Fh
        100034b2 00              ??         00h
        100034b3 00              ??         00h
        100034b4 00              ??         00h
        100034b5 e9              ??         E9h
        100034b6 ee              ??         EEh
        100034b7 f6              ??         F6h
        100034b8 ff              ??         FFh
        100034b9 ff              ??         FFh
        100034ba 66              ??         66h    f
        100034bb 0f              ??         0Fh
        100034bc 1f              ??         1Fh
        100034bd 44              ??         44h    D
        100034be 00              ??         00h
        100034bf 00              ??         00h
        100034c0 68              ??         68h    h
        100034c1 90              ??         90h
        100034c2 00              ??         00h
        100034c3 00              ??         00h
        100034c4 00              ??         00h
        100034c5 e9              ??         E9h
        100034c6 de              ??         DEh
        100034c7 f6              ??         F6h
        100034c8 ff              ??         FFh
        100034c9 ff              ??         FFh
        100034ca 66              ??         66h    f
        100034cb 0f              ??         0Fh
        100034cc 1f              ??         1Fh
        100034cd 44              ??         44h    D
        100034ce 00              ??         00h
        100034cf 00              ??         00h
        100034d0 68              ??         68h    h
        100034d1 91              ??         91h
        100034d2 00              ??         00h
        100034d3 00              ??         00h
        100034d4 00              ??         00h
        100034d5 e9              ??         E9h
        100034d6 ce              ??         CEh
        100034d7 f6              ??         F6h
        100034d8 ff              ??         FFh
        100034d9 ff              ??         FFh
        100034da 66              ??         66h    f
        100034db 0f              ??         0Fh
        100034dc 1f              ??         1Fh
        100034dd 44              ??         44h    D
        100034de 00              ??         00h
        100034df 00              ??         00h
        100034e0 68              ??         68h    h
        100034e1 92              ??         92h
        100034e2 00              ??         00h
        100034e3 00              ??         00h
        100034e4 00              ??         00h
        100034e5 e9              ??         E9h
        100034e6 be              ??         BEh
        100034e7 f6              ??         F6h
        100034e8 ff              ??         FFh
        100034e9 ff              ??         FFh
        100034ea 66              ??         66h    f
        100034eb 0f              ??         0Fh
        100034ec 1f              ??         1Fh
        100034ed 44              ??         44h    D
        100034ee 00              ??         00h
        100034ef 00              ??         00h
        100034f0 68              ??         68h    h
        100034f1 93              ??         93h
        100034f2 00              ??         00h
        100034f3 00              ??         00h
        100034f4 00              ??         00h
        100034f5 e9              ??         E9h
        100034f6 ae              ??         AEh
        100034f7 f6              ??         F6h
        100034f8 ff              ??         FFh
        100034f9 ff              ??         FFh
        100034fa 66              ??         66h    f
        100034fb 0f              ??         0Fh
        100034fc 1f              ??         1Fh
        100034fd 44              ??         44h    D
        100034fe 00              ??         00h
        100034ff 00              ??         00h
        10003500 68              ??         68h    h
        10003501 94              ??         94h
        10003502 00              ??         00h
        10003503 00              ??         00h
        10003504 00              ??         00h
        10003505 e9              ??         E9h
        10003506 9e              ??         9Eh
        10003507 f6              ??         F6h
        10003508 ff              ??         FFh
        10003509 ff              ??         FFh
        1000350a 66              ??         66h    f
        1000350b 0f              ??         0Fh
        1000350c 1f              ??         1Fh
        1000350d 44              ??         44h    D
        1000350e 00              ??         00h
        1000350f 00              ??         00h
        10003510 68              ??         68h    h
        10003511 95              ??         95h
        10003512 00              ??         00h
        10003513 00              ??         00h
        10003514 00              ??         00h
        10003515 e9              ??         E9h
        10003516 8e              ??         8Eh
        10003517 f6              ??         F6h
        10003518 ff              ??         FFh
        10003519 ff              ??         FFh
        1000351a 66              ??         66h    f
        1000351b 0f              ??         0Fh
        1000351c 1f              ??         1Fh
        1000351d 44              ??         44h    D
        1000351e 00              ??         00h
        1000351f 00              ??         00h
        10003520 68              ??         68h    h
        10003521 96              ??         96h
        10003522 00              ??         00h
        10003523 00              ??         00h
        10003524 00              ??         00h
        10003525 e9              ??         E9h
        10003526 7e              ??         7Eh    ~
        10003527 f6              ??         F6h
        10003528 ff              ??         FFh
        10003529 ff              ??         FFh
        1000352a 66              ??         66h    f
        1000352b 0f              ??         0Fh
        1000352c 1f              ??         1Fh
        1000352d 44              ??         44h    D
        1000352e 00              ??         00h
        1000352f 00              ??         00h
        10003530 68              ??         68h    h
        10003531 97              ??         97h
        10003532 00              ??         00h
        10003533 00              ??         00h
        10003534 00              ??         00h
        10003535 e9              ??         E9h
        10003536 6e              ??         6Eh    n
        10003537 f6              ??         F6h
        10003538 ff              ??         FFh
        10003539 ff              ??         FFh
        1000353a 66              ??         66h    f
        1000353b 0f              ??         0Fh
        1000353c 1f              ??         1Fh
        1000353d 44              ??         44h    D
        1000353e 00              ??         00h
        1000353f 00              ??         00h
        10003540 68              ??         68h    h
        10003541 98              ??         98h
        10003542 00              ??         00h
        10003543 00              ??         00h
        10003544 00              ??         00h
        10003545 e9              ??         E9h
        10003546 5e              ??         5Eh    ^
        10003547 f6              ??         F6h
        10003548 ff              ??         FFh
        10003549 ff              ??         FFh
        1000354a 66              ??         66h    f
        1000354b 0f              ??         0Fh
        1000354c 1f              ??         1Fh
        1000354d 44              ??         44h    D
        1000354e 00              ??         00h
        1000354f 00              ??         00h
        10003550 68              ??         68h    h
        10003551 99              ??         99h
        10003552 00              ??         00h
        10003553 00              ??         00h
        10003554 00              ??         00h
        10003555 e9              ??         E9h
        10003556 4e              ??         4Eh    N
        10003557 f6              ??         F6h
        10003558 ff              ??         FFh
        10003559 ff              ??         FFh
        1000355a 66              ??         66h    f
        1000355b 0f              ??         0Fh
        1000355c 1f              ??         1Fh
        1000355d 44              ??         44h    D
        1000355e 00              ??         00h
        1000355f 00              ??         00h
        10003560 68              ??         68h    h
        10003561 9a              ??         9Ah
        10003562 00              ??         00h
        10003563 00              ??         00h
        10003564 00              ??         00h
        10003565 e9              ??         E9h
        10003566 3e              ??         3Eh    >
        10003567 f6              ??         F6h
        10003568 ff              ??         FFh
        10003569 ff              ??         FFh
        1000356a 66              ??         66h    f
        1000356b 0f              ??         0Fh
        1000356c 1f              ??         1Fh
        1000356d 44              ??         44h    D
        1000356e 00              ??         00h
        1000356f 00              ??         00h
        10003570 68              ??         68h    h
        10003571 9b              ??         9Bh
        10003572 00              ??         00h
        10003573 00              ??         00h
        10003574 00              ??         00h
        10003575 e9              ??         E9h
        10003576 2e              ??         2Eh    .
        10003577 f6              ??         F6h
        10003578 ff              ??         FFh
        10003579 ff              ??         FFh
        1000357a 66              ??         66h    f
        1000357b 0f              ??         0Fh
        1000357c 1f              ??         1Fh
        1000357d 44              ??         44h    D
        1000357e 00              ??         00h
        1000357f 00              ??         00h
        10003580 68              ??         68h    h
        10003581 9c              ??         9Ch
        10003582 00              ??         00h
        10003583 00              ??         00h
        10003584 00              ??         00h
        10003585 e9              ??         E9h
        10003586 1e              ??         1Eh
        10003587 f6              ??         F6h
        10003588 ff              ??         FFh
        10003589 ff              ??         FFh
        1000358a 66              ??         66h    f
        1000358b 0f              ??         0Fh
        1000358c 1f              ??         1Fh
        1000358d 44              ??         44h    D
        1000358e 00              ??         00h
        1000358f 00              ??         00h
        10003590 68              ??         68h    h
        10003591 9d              ??         9Dh
        10003592 00              ??         00h
        10003593 00              ??         00h
        10003594 00              ??         00h
        10003595 e9              ??         E9h
        10003596 0e              ??         0Eh
        10003597 f6              ??         F6h
        10003598 ff              ??         FFh
        10003599 ff              ??         FFh
        1000359a 66              ??         66h    f
        1000359b 0f              ??         0Fh
        1000359c 1f              ??         1Fh
        1000359d 44              ??         44h    D
        1000359e 00              ??         00h
        1000359f 00              ??         00h
        100035a0 68              ??         68h    h
        100035a1 9e              ??         9Eh
        100035a2 00              ??         00h
        100035a3 00              ??         00h
        100035a4 00              ??         00h
        100035a5 e9              ??         E9h
        100035a6 fe              ??         FEh
        100035a7 f5              ??         F5h
        100035a8 ff              ??         FFh
        100035a9 ff              ??         FFh
        100035aa 66              ??         66h    f
        100035ab 0f              ??         0Fh
        100035ac 1f              ??         1Fh
        100035ad 44              ??         44h    D
        100035ae 00              ??         00h
        100035af 00              ??         00h
        100035b0 68              ??         68h    h
        100035b1 9f              ??         9Fh
        100035b2 00              ??         00h
        100035b3 00              ??         00h
        100035b4 00              ??         00h
        100035b5 e9              ??         E9h
        100035b6 ee              ??         EEh
        100035b7 f5              ??         F5h
        100035b8 ff              ??         FFh
        100035b9 ff              ??         FFh
        100035ba 66              ??         66h    f
        100035bb 0f              ??         0Fh
        100035bc 1f              ??         1Fh
        100035bd 44              ??         44h    D
        100035be 00              ??         00h
        100035bf 00              ??         00h
        100035c0 68              ??         68h    h
        100035c1 a0              ??         A0h
        100035c2 00              ??         00h
        100035c3 00              ??         00h
        100035c4 00              ??         00h
        100035c5 e9              ??         E9h
        100035c6 de              ??         DEh
        100035c7 f5              ??         F5h
        100035c8 ff              ??         FFh
        100035c9 ff              ??         FFh
        100035ca 66              ??         66h    f
        100035cb 0f              ??         0Fh
        100035cc 1f              ??         1Fh
        100035cd 44              ??         44h    D
        100035ce 00              ??         00h
        100035cf 00              ??         00h
        100035d0 68              ??         68h    h
        100035d1 a1              ??         A1h
        100035d2 00              ??         00h
        100035d3 00              ??         00h
        100035d4 00              ??         00h
        100035d5 e9              ??         E9h
        100035d6 ce              ??         CEh
        100035d7 f5              ??         F5h
        100035d8 ff              ??         FFh
        100035d9 ff              ??         FFh
        100035da 66              ??         66h    f
        100035db 0f              ??         0Fh
        100035dc 1f              ??         1Fh
        100035dd 44              ??         44h    D
        100035de 00              ??         00h
        100035df 00              ??         00h
        100035e0 68              ??         68h    h
        100035e1 a2              ??         A2h
        100035e2 00              ??         00h
        100035e3 00              ??         00h
        100035e4 00              ??         00h
        100035e5 e9              ??         E9h
        100035e6 be              ??         BEh
        100035e7 f5              ??         F5h
        100035e8 ff              ??         FFh
        100035e9 ff              ??         FFh
        100035ea 66              ??         66h    f
        100035eb 0f              ??         0Fh
        100035ec 1f              ??         1Fh
        100035ed 44              ??         44h    D
        100035ee 00              ??         00h
        100035ef 00              ??         00h
        100035f0 68              ??         68h    h
        100035f1 a3              ??         A3h
        100035f2 00              ??         00h
        100035f3 00              ??         00h
        100035f4 00              ??         00h
        100035f5 e9              ??         E9h
        100035f6 ae              ??         AEh
        100035f7 f5              ??         F5h
        100035f8 ff              ??         FFh
        100035f9 ff              ??         FFh
        100035fa 66              ??         66h    f
        100035fb 0f              ??         0Fh
        100035fc 1f              ??         1Fh
        100035fd 44              ??         44h    D
        100035fe 00              ??         00h
        100035ff 00              ??         00h
        10003600 68              ??         68h    h
        10003601 a4              ??         A4h
        10003602 00              ??         00h
        10003603 00              ??         00h
        10003604 00              ??         00h
        10003605 e9              ??         E9h
        10003606 9e              ??         9Eh
        10003607 f5              ??         F5h
        10003608 ff              ??         FFh
        10003609 ff              ??         FFh
        1000360a 66              ??         66h    f
        1000360b 0f              ??         0Fh
        1000360c 1f              ??         1Fh
        1000360d 44              ??         44h    D
        1000360e 00              ??         00h
        1000360f 00              ??         00h
        10003610 68              ??         68h    h
        10003611 a5              ??         A5h
        10003612 00              ??         00h
        10003613 00              ??         00h
        10003614 00              ??         00h
        10003615 e9              ??         E9h
        10003616 8e              ??         8Eh
        10003617 f5              ??         F5h
        10003618 ff              ??         FFh
        10003619 ff              ??         FFh
        1000361a 66              ??         66h    f
        1000361b 0f              ??         0Fh
        1000361c 1f              ??         1Fh
        1000361d 44              ??         44h    D
        1000361e 00              ??         00h
        1000361f 00              ??         00h
        10003620 68              ??         68h    h
        10003621 a6              ??         A6h
        10003622 00              ??         00h
        10003623 00              ??         00h
        10003624 00              ??         00h
        10003625 e9              ??         E9h
        10003626 7e              ??         7Eh    ~
        10003627 f5              ??         F5h
        10003628 ff              ??         FFh
        10003629 ff              ??         FFh
        1000362a 66              ??         66h    f
        1000362b 0f              ??         0Fh
        1000362c 1f              ??         1Fh
        1000362d 44              ??         44h    D
        1000362e 00              ??         00h
        1000362f 00              ??         00h
        10003630 68              ??         68h    h
        10003631 a7              ??         A7h
        10003632 00              ??         00h
        10003633 00              ??         00h
        10003634 00              ??         00h
        10003635 e9              ??         E9h
        10003636 6e              ??         6Eh    n
        10003637 f5              ??         F5h
        10003638 ff              ??         FFh
        10003639 ff              ??         FFh
        1000363a 66              ??         66h    f
        1000363b 0f              ??         0Fh
        1000363c 1f              ??         1Fh
        1000363d 44              ??         44h    D
        1000363e 00              ??         00h
        1000363f 00              ??         00h
        10003640 68              ??         68h    h
        10003641 a8              ??         A8h
        10003642 00              ??         00h
        10003643 00              ??         00h
        10003644 00              ??         00h
        10003645 e9              ??         E9h
        10003646 5e              ??         5Eh    ^
        10003647 f5              ??         F5h
        10003648 ff              ??         FFh
        10003649 ff              ??         FFh
        1000364a 66              ??         66h    f
        1000364b 0f              ??         0Fh
        1000364c 1f              ??         1Fh
        1000364d 44              ??         44h    D
        1000364e 00              ??         00h
        1000364f 00              ??         00h
        10003650 68              ??         68h    h
        10003651 a9              ??         A9h
        10003652 00              ??         00h
        10003653 00              ??         00h
        10003654 00              ??         00h
        10003655 e9              ??         E9h
        10003656 4e              ??         4Eh    N
        10003657 f5              ??         F5h
        10003658 ff              ??         FFh
        10003659 ff              ??         FFh
        1000365a 66              ??         66h    f
        1000365b 0f              ??         0Fh
        1000365c 1f              ??         1Fh
        1000365d 44              ??         44h    D
        1000365e 00              ??         00h
        1000365f 00              ??         00h
        10003660 68              ??         68h    h
        10003661 aa              ??         AAh
        10003662 00              ??         00h
        10003663 00              ??         00h
        10003664 00              ??         00h
        10003665 e9              ??         E9h
        10003666 3e              ??         3Eh    >
        10003667 f5              ??         F5h
        10003668 ff              ??         FFh
        10003669 ff              ??         FFh
        1000366a 66              ??         66h    f
        1000366b 0f              ??         0Fh
        1000366c 1f              ??         1Fh
        1000366d 44              ??         44h    D
        1000366e 00              ??         00h
        1000366f 00              ??         00h
        10003670 68              ??         68h    h
        10003671 ab              ??         ABh
        10003672 00              ??         00h
        10003673 00              ??         00h
        10003674 00              ??         00h
        10003675 e9              ??         E9h
        10003676 2e              ??         2Eh    .
        10003677 f5              ??         F5h
        10003678 ff              ??         FFh
        10003679 ff              ??         FFh
        1000367a 66              ??         66h    f
        1000367b 0f              ??         0Fh
        1000367c 1f              ??         1Fh
        1000367d 44              ??         44h    D
        1000367e 00              ??         00h
        1000367f 00              ??         00h
        10003680 68              ??         68h    h
        10003681 ac              ??         ACh
        10003682 00              ??         00h
        10003683 00              ??         00h
        10003684 00              ??         00h
        10003685 e9              ??         E9h
        10003686 1e              ??         1Eh
        10003687 f5              ??         F5h
        10003688 ff              ??         FFh
        10003689 ff              ??         FFh
        1000368a 66              ??         66h    f
        1000368b 0f              ??         0Fh
        1000368c 1f              ??         1Fh
        1000368d 44              ??         44h    D
        1000368e 00              ??         00h
        1000368f 00              ??         00h
        10003690 68              ??         68h    h
        10003691 ad              ??         ADh
        10003692 00              ??         00h
        10003693 00              ??         00h
        10003694 00              ??         00h
        10003695 e9              ??         E9h
        10003696 0e              ??         0Eh
        10003697 f5              ??         F5h
        10003698 ff              ??         FFh
        10003699 ff              ??         FFh
        1000369a 66              ??         66h    f
        1000369b 0f              ??         0Fh
        1000369c 1f              ??         1Fh
        1000369d 44              ??         44h    D
        1000369e 00              ??         00h
        1000369f 00              ??         00h
        100036a0 68              ??         68h    h
        100036a1 ae              ??         AEh
        100036a2 00              ??         00h
        100036a3 00              ??         00h
        100036a4 00              ??         00h
        100036a5 e9              ??         E9h
        100036a6 fe              ??         FEh
        100036a7 f4              ??         F4h
        100036a8 ff              ??         FFh
        100036a9 ff              ??         FFh
        100036aa 66              ??         66h    f
        100036ab 0f              ??         0Fh
        100036ac 1f              ??         1Fh
        100036ad 44              ??         44h    D
        100036ae 00              ??         00h
        100036af 00              ??         00h
        100036b0 68              ??         68h    h
        100036b1 af              ??         AFh
        100036b2 00              ??         00h
        100036b3 00              ??         00h
        100036b4 00              ??         00h
        100036b5 e9              ??         E9h
        100036b6 ee              ??         EEh
        100036b7 f4              ??         F4h
        100036b8 ff              ??         FFh
        100036b9 ff              ??         FFh
        100036ba 66              ??         66h    f
        100036bb 0f              ??         0Fh
        100036bc 1f              ??         1Fh
        100036bd 44              ??         44h    D
        100036be 00              ??         00h
        100036bf 00              ??         00h
        100036c0 68              ??         68h    h
        100036c1 b0              ??         B0h
        100036c2 00              ??         00h
        100036c3 00              ??         00h
        100036c4 00              ??         00h
        100036c5 e9              ??         E9h
        100036c6 de              ??         DEh
        100036c7 f4              ??         F4h
        100036c8 ff              ??         FFh
        100036c9 ff              ??         FFh
        100036ca 66              ??         66h    f
        100036cb 0f              ??         0Fh
        100036cc 1f              ??         1Fh
        100036cd 44              ??         44h    D
        100036ce 00              ??         00h
        100036cf 00              ??         00h
        100036d0 68              ??         68h    h
        100036d1 b1              ??         B1h
        100036d2 00              ??         00h
        100036d3 00              ??         00h
        100036d4 00              ??         00h
        100036d5 e9              ??         E9h
        100036d6 ce              ??         CEh
        100036d7 f4              ??         F4h
        100036d8 ff              ??         FFh
        100036d9 ff              ??         FFh
        100036da 66              ??         66h    f
        100036db 0f              ??         0Fh
        100036dc 1f              ??         1Fh
        100036dd 44              ??         44h    D
        100036de 00              ??         00h
        100036df 00              ??         00h
        100036e0 68              ??         68h    h
        100036e1 b2              ??         B2h
        100036e2 00              ??         00h
        100036e3 00              ??         00h
        100036e4 00              ??         00h
        100036e5 e9              ??         E9h
        100036e6 be              ??         BEh
        100036e7 f4              ??         F4h
        100036e8 ff              ??         FFh
        100036e9 ff              ??         FFh
        100036ea 66              ??         66h    f
        100036eb 0f              ??         0Fh
        100036ec 1f              ??         1Fh
        100036ed 44              ??         44h    D
        100036ee 00              ??         00h
        100036ef 00              ??         00h
        100036f0 68              ??         68h    h
        100036f1 b3              ??         B3h
        100036f2 00              ??         00h
        100036f3 00              ??         00h
        100036f4 00              ??         00h
        100036f5 e9              ??         E9h
        100036f6 ae              ??         AEh
        100036f7 f4              ??         F4h
        100036f8 ff              ??         FFh
        100036f9 ff              ??         FFh
        100036fa 66              ??         66h    f
        100036fb 0f              ??         0Fh
        100036fc 1f              ??         1Fh
        100036fd 44              ??         44h    D
        100036fe 00              ??         00h
        100036ff 00              ??         00h
        10003700 68              ??         68h    h
        10003701 b4              ??         B4h
        10003702 00              ??         00h
        10003703 00              ??         00h
        10003704 00              ??         00h
        10003705 e9              ??         E9h
        10003706 9e              ??         9Eh
        10003707 f4              ??         F4h
        10003708 ff              ??         FFh
        10003709 ff              ??         FFh
        1000370a 66              ??         66h    f
        1000370b 0f              ??         0Fh
        1000370c 1f              ??         1Fh
        1000370d 44              ??         44h    D
        1000370e 00              ??         00h
        1000370f 00              ??         00h
        10003710 68              ??         68h    h
        10003711 b5              ??         B5h
        10003712 00              ??         00h
        10003713 00              ??         00h
        10003714 00              ??         00h
        10003715 e9              ??         E9h
        10003716 8e              ??         8Eh
        10003717 f4              ??         F4h
        10003718 ff              ??         FFh
        10003719 ff              ??         FFh
        1000371a 66              ??         66h    f
        1000371b 0f              ??         0Fh
        1000371c 1f              ??         1Fh
        1000371d 44              ??         44h    D
        1000371e 00              ??         00h
        1000371f 00              ??         00h
        10003720 68              ??         68h    h
        10003721 b6              ??         B6h
        10003722 00              ??         00h
        10003723 00              ??         00h
        10003724 00              ??         00h
        10003725 e9              ??         E9h
        10003726 7e              ??         7Eh    ~
        10003727 f4              ??         F4h
        10003728 ff              ??         FFh
        10003729 ff              ??         FFh
        1000372a 66              ??         66h    f
        1000372b 0f              ??         0Fh
        1000372c 1f              ??         1Fh
        1000372d 44              ??         44h    D
        1000372e 00              ??         00h
        1000372f 00              ??         00h
        10003730 68              ??         68h    h
        10003731 b7              ??         B7h
        10003732 00              ??         00h
        10003733 00              ??         00h
        10003734 00              ??         00h
        10003735 e9              ??         E9h
        10003736 6e              ??         6Eh    n
        10003737 f4              ??         F4h
        10003738 ff              ??         FFh
        10003739 ff              ??         FFh
        1000373a 66              ??         66h    f
        1000373b 0f              ??         0Fh
        1000373c 1f              ??         1Fh
        1000373d 44              ??         44h    D
        1000373e 00              ??         00h
        1000373f 00              ??         00h
        10003740 68              ??         68h    h
        10003741 b8              ??         B8h
        10003742 00              ??         00h
        10003743 00              ??         00h
        10003744 00              ??         00h
        10003745 e9              ??         E9h
        10003746 5e              ??         5Eh    ^
        10003747 f4              ??         F4h
        10003748 ff              ??         FFh
        10003749 ff              ??         FFh
        1000374a 66              ??         66h    f
        1000374b 0f              ??         0Fh
        1000374c 1f              ??         1Fh
        1000374d 44              ??         44h    D
        1000374e 00              ??         00h
        1000374f 00              ??         00h
        10003750 68              ??         68h    h
        10003751 b9              ??         B9h
        10003752 00              ??         00h
        10003753 00              ??         00h
        10003754 00              ??         00h
        10003755 e9              ??         E9h
        10003756 4e              ??         4Eh    N
        10003757 f4              ??         F4h
        10003758 ff              ??         FFh
        10003759 ff              ??         FFh
        1000375a 66              ??         66h    f
        1000375b 0f              ??         0Fh
        1000375c 1f              ??         1Fh
        1000375d 44              ??         44h    D
        1000375e 00              ??         00h
        1000375f 00              ??         00h
        10003760 68              ??         68h    h
        10003761 ba              ??         BAh
        10003762 00              ??         00h
        10003763 00              ??         00h
        10003764 00              ??         00h
        10003765 e9              ??         E9h
        10003766 3e              ??         3Eh    >
        10003767 f4              ??         F4h
        10003768 ff              ??         FFh
        10003769 ff              ??         FFh
        1000376a 66              ??         66h    f
        1000376b 0f              ??         0Fh
        1000376c 1f              ??         1Fh
        1000376d 44              ??         44h    D
        1000376e 00              ??         00h
        1000376f 00              ??         00h
        10003770 68              ??         68h    h
        10003771 bb              ??         BBh
        10003772 00              ??         00h
        10003773 00              ??         00h
        10003774 00              ??         00h
        10003775 e9              ??         E9h
        10003776 2e              ??         2Eh    .
        10003777 f4              ??         F4h
        10003778 ff              ??         FFh
        10003779 ff              ??         FFh
        1000377a 66              ??         66h    f
        1000377b 0f              ??         0Fh
        1000377c 1f              ??         1Fh
        1000377d 44              ??         44h    D
        1000377e 00              ??         00h
        1000377f 00              ??         00h
        10003780 68              ??         68h    h
        10003781 bc              ??         BCh
        10003782 00              ??         00h
        10003783 00              ??         00h
        10003784 00              ??         00h
        10003785 e9              ??         E9h
        10003786 1e              ??         1Eh
        10003787 f4              ??         F4h
        10003788 ff              ??         FFh
        10003789 ff              ??         FFh
        1000378a 66              ??         66h    f
        1000378b 0f              ??         0Fh
        1000378c 1f              ??         1Fh
        1000378d 44              ??         44h    D
        1000378e 00              ??         00h
        1000378f 00              ??         00h
        10003790 68              ??         68h    h
        10003791 bd              ??         BDh
        10003792 00              ??         00h
        10003793 00              ??         00h
        10003794 00              ??         00h
        10003795 e9              ??         E9h
        10003796 0e              ??         0Eh
        10003797 f4              ??         F4h
        10003798 ff              ??         FFh
        10003799 ff              ??         FFh
        1000379a 66              ??         66h    f
        1000379b 0f              ??         0Fh
        1000379c 1f              ??         1Fh
        1000379d 44              ??         44h    D
        1000379e 00              ??         00h
        1000379f 00              ??         00h
        100037a0 68              ??         68h    h
        100037a1 be              ??         BEh
        100037a2 00              ??         00h
        100037a3 00              ??         00h
        100037a4 00              ??         00h
        100037a5 e9              ??         E9h
        100037a6 fe              ??         FEh
        100037a7 f3              ??         F3h
        100037a8 ff              ??         FFh
        100037a9 ff              ??         FFh
        100037aa 66              ??         66h    f
        100037ab 0f              ??         0Fh
        100037ac 1f              ??         1Fh
        100037ad 44              ??         44h    D
        100037ae 00              ??         00h
        100037af 00              ??         00h
        100037b0 68              ??         68h    h
        100037b1 bf              ??         BFh
        100037b2 00              ??         00h
        100037b3 00              ??         00h
        100037b4 00              ??         00h
        100037b5 e9              ??         E9h
        100037b6 ee              ??         EEh
        100037b7 f3              ??         F3h
        100037b8 ff              ??         FFh
        100037b9 ff              ??         FFh
        100037ba 66              ??         66h    f
        100037bb 0f              ??         0Fh
        100037bc 1f              ??         1Fh
        100037bd 44              ??         44h    D
        100037be 00              ??         00h
        100037bf 00              ??         00h
        100037c0 68              ??         68h    h
        100037c1 c0              ??         C0h
        100037c2 00              ??         00h
        100037c3 00              ??         00h
        100037c4 00              ??         00h
        100037c5 e9              ??         E9h
        100037c6 de              ??         DEh
        100037c7 f3              ??         F3h
        100037c8 ff              ??         FFh
        100037c9 ff              ??         FFh
        100037ca 66              ??         66h    f
        100037cb 0f              ??         0Fh
        100037cc 1f              ??         1Fh
        100037cd 44              ??         44h    D
        100037ce 00              ??         00h
        100037cf 00              ??         00h
        100037d0 68              ??         68h    h
        100037d1 c1              ??         C1h
        100037d2 00              ??         00h
        100037d3 00              ??         00h
        100037d4 00              ??         00h
        100037d5 e9              ??         E9h
        100037d6 ce              ??         CEh
        100037d7 f3              ??         F3h
        100037d8 ff              ??         FFh
        100037d9 ff              ??         FFh
        100037da 66              ??         66h    f
        100037db 0f              ??         0Fh
        100037dc 1f              ??         1Fh
        100037dd 44              ??         44h    D
        100037de 00              ??         00h
        100037df 00              ??         00h
        100037e0 68              ??         68h    h
        100037e1 c2              ??         C2h
        100037e2 00              ??         00h
        100037e3 00              ??         00h
        100037e4 00              ??         00h
        100037e5 e9              ??         E9h
        100037e6 be              ??         BEh
        100037e7 f3              ??         F3h
        100037e8 ff              ??         FFh
        100037e9 ff              ??         FFh
        100037ea 66              ??         66h    f
        100037eb 0f              ??         0Fh
        100037ec 1f              ??         1Fh
        100037ed 44              ??         44h    D
        100037ee 00              ??         00h
        100037ef 00              ??         00h
        100037f0 68              ??         68h    h
        100037f1 c3              ??         C3h
        100037f2 00              ??         00h
        100037f3 00              ??         00h
        100037f4 00              ??         00h
        100037f5 e9              ??         E9h
        100037f6 ae              ??         AEh
        100037f7 f3              ??         F3h
        100037f8 ff              ??         FFh
        100037f9 ff              ??         FFh
        100037fa 66              ??         66h    f
        100037fb 0f              ??         0Fh
        100037fc 1f              ??         1Fh
        100037fd 44              ??         44h    D
        100037fe 00              ??         00h
        100037ff 00              ??         00h
        10003800 68              ??         68h    h
        10003801 c4              ??         C4h
        10003802 00              ??         00h
        10003803 00              ??         00h
        10003804 00              ??         00h
        10003805 e9              ??         E9h
        10003806 9e              ??         9Eh
        10003807 f3              ??         F3h
        10003808 ff              ??         FFh
        10003809 ff              ??         FFh
        1000380a 66              ??         66h    f
        1000380b 0f              ??         0Fh
        1000380c 1f              ??         1Fh
        1000380d 44              ??         44h    D
        1000380e 00              ??         00h
        1000380f 00              ??         00h
        10003810 68              ??         68h    h
        10003811 c5              ??         C5h
        10003812 00              ??         00h
        10003813 00              ??         00h
        10003814 00              ??         00h
        10003815 e9              ??         E9h
        10003816 8e              ??         8Eh
        10003817 f3              ??         F3h
        10003818 ff              ??         FFh
        10003819 ff              ??         FFh
        1000381a 66              ??         66h    f
        1000381b 0f              ??         0Fh
        1000381c 1f              ??         1Fh
        1000381d 44              ??         44h    D
        1000381e 00              ??         00h
        1000381f 00              ??         00h
        10003820 68              ??         68h    h
        10003821 c6              ??         C6h
        10003822 00              ??         00h
        10003823 00              ??         00h
        10003824 00              ??         00h
        10003825 e9              ??         E9h
        10003826 7e              ??         7Eh    ~
        10003827 f3              ??         F3h
        10003828 ff              ??         FFh
        10003829 ff              ??         FFh
        1000382a 66              ??         66h    f
        1000382b 0f              ??         0Fh
        1000382c 1f              ??         1Fh
        1000382d 44              ??         44h    D
        1000382e 00              ??         00h
        1000382f 00              ??         00h
        10003830 68              ??         68h    h
        10003831 c7              ??         C7h
        10003832 00              ??         00h
        10003833 00              ??         00h
        10003834 00              ??         00h
        10003835 e9              ??         E9h
        10003836 6e              ??         6Eh    n
        10003837 f3              ??         F3h
        10003838 ff              ??         FFh
        10003839 ff              ??         FFh
        1000383a 66              ??         66h    f
        1000383b 0f              ??         0Fh
        1000383c 1f              ??         1Fh
        1000383d 44              ??         44h    D
        1000383e 00              ??         00h
        1000383f 00              ??         00h
        10003840 68              ??         68h    h
        10003841 c8              ??         C8h
        10003842 00              ??         00h
        10003843 00              ??         00h
        10003844 00              ??         00h
        10003845 e9              ??         E9h
        10003846 5e              ??         5Eh    ^
        10003847 f3              ??         F3h
        10003848 ff              ??         FFh
        10003849 ff              ??         FFh
        1000384a 66              ??         66h    f
        1000384b 0f              ??         0Fh
        1000384c 1f              ??         1Fh
        1000384d 44              ??         44h    D
        1000384e 00              ??         00h
        1000384f 00              ??         00h
        10003850 68              ??         68h    h
        10003851 c9              ??         C9h
        10003852 00              ??         00h
        10003853 00              ??         00h
        10003854 00              ??         00h
        10003855 e9              ??         E9h
        10003856 4e              ??         4Eh    N
        10003857 f3              ??         F3h
        10003858 ff              ??         FFh
        10003859 ff              ??         FFh
        1000385a 66              ??         66h    f
        1000385b 0f              ??         0Fh
        1000385c 1f              ??         1Fh
        1000385d 44              ??         44h    D
        1000385e 00              ??         00h
        1000385f 00              ??         00h
        10003860 68              ??         68h    h
        10003861 ca              ??         CAh
        10003862 00              ??         00h
        10003863 00              ??         00h
        10003864 00              ??         00h
        10003865 e9              ??         E9h
        10003866 3e              ??         3Eh    >
        10003867 f3              ??         F3h
        10003868 ff              ??         FFh
        10003869 ff              ??         FFh
        1000386a 66              ??         66h    f
        1000386b 0f              ??         0Fh
        1000386c 1f              ??         1Fh
        1000386d 44              ??         44h    D
        1000386e 00              ??         00h
        1000386f 00              ??         00h
        10003870 68              ??         68h    h
        10003871 cb              ??         CBh
        10003872 00              ??         00h
        10003873 00              ??         00h
        10003874 00              ??         00h
        10003875 e9              ??         E9h
        10003876 2e              ??         2Eh    .
        10003877 f3              ??         F3h
        10003878 ff              ??         FFh
        10003879 ff              ??         FFh
        1000387a 66              ??         66h    f
        1000387b 0f              ??         0Fh
        1000387c 1f              ??         1Fh
        1000387d 44              ??         44h    D
        1000387e 00              ??         00h
        1000387f 00              ??         00h
        10003880 68              ??         68h    h
        10003881 cc              ??         CCh
        10003882 00              ??         00h
        10003883 00              ??         00h
        10003884 00              ??         00h
        10003885 e9              ??         E9h
        10003886 1e              ??         1Eh
        10003887 f3              ??         F3h
        10003888 ff              ??         FFh
        10003889 ff              ??         FFh
        1000388a 66              ??         66h    f
        1000388b 0f              ??         0Fh
        1000388c 1f              ??         1Fh
        1000388d 44              ??         44h    D
        1000388e 00              ??         00h
        1000388f 00              ??         00h
        10003890 68              ??         68h    h
        10003891 cd              ??         CDh
        10003892 00              ??         00h
        10003893 00              ??         00h
        10003894 00              ??         00h
        10003895 e9              ??         E9h
        10003896 0e              ??         0Eh
        10003897 f3              ??         F3h
        10003898 ff              ??         FFh
        10003899 ff              ??         FFh
        1000389a 66              ??         66h    f
        1000389b 0f              ??         0Fh
        1000389c 1f              ??         1Fh
        1000389d 44              ??         44h    D
        1000389e 00              ??         00h
        1000389f 00              ??         00h
        100038a0 68              ??         68h    h
        100038a1 ce              ??         CEh
        100038a2 00              ??         00h
        100038a3 00              ??         00h
        100038a4 00              ??         00h
        100038a5 e9              ??         E9h
        100038a6 fe              ??         FEh
        100038a7 f2              ??         F2h
        100038a8 ff              ??         FFh
        100038a9 ff              ??         FFh
        100038aa 66              ??         66h    f
        100038ab 0f              ??         0Fh
        100038ac 1f              ??         1Fh
        100038ad 44              ??         44h    D
        100038ae 00              ??         00h
        100038af 00              ??         00h
        100038b0 68              ??         68h    h
        100038b1 cf              ??         CFh
        100038b2 00              ??         00h
        100038b3 00              ??         00h
        100038b4 00              ??         00h
        100038b5 e9              ??         E9h
        100038b6 ee              ??         EEh
        100038b7 f2              ??         F2h
        100038b8 ff              ??         FFh
        100038b9 ff              ??         FFh
        100038ba 66              ??         66h    f
        100038bb 0f              ??         0Fh
        100038bc 1f              ??         1Fh
        100038bd 44              ??         44h    D
        100038be 00              ??         00h
        100038bf 00              ??         00h
        100038c0 68              ??         68h    h
        100038c1 d0              ??         D0h
        100038c2 00              ??         00h
        100038c3 00              ??         00h
        100038c4 00              ??         00h
        100038c5 e9              ??         E9h
        100038c6 de              ??         DEh
        100038c7 f2              ??         F2h
        100038c8 ff              ??         FFh
        100038c9 ff              ??         FFh
        100038ca 66              ??         66h    f
        100038cb 0f              ??         0Fh
        100038cc 1f              ??         1Fh
        100038cd 44              ??         44h    D
        100038ce 00              ??         00h
        100038cf 00              ??         00h
        100038d0 68              ??         68h    h
        100038d1 d1              ??         D1h
        100038d2 00              ??         00h
        100038d3 00              ??         00h
        100038d4 00              ??         00h
        100038d5 e9              ??         E9h
        100038d6 ce              ??         CEh
        100038d7 f2              ??         F2h
        100038d8 ff              ??         FFh
        100038d9 ff              ??         FFh
        100038da 66              ??         66h    f
        100038db 0f              ??         0Fh
        100038dc 1f              ??         1Fh
        100038dd 44              ??         44h    D
        100038de 00              ??         00h
        100038df 00              ??         00h
        100038e0 68              ??         68h    h
        100038e1 d2              ??         D2h
        100038e2 00              ??         00h
        100038e3 00              ??         00h
        100038e4 00              ??         00h
        100038e5 e9              ??         E9h
        100038e6 be              ??         BEh
        100038e7 f2              ??         F2h
        100038e8 ff              ??         FFh
        100038e9 ff              ??         FFh
        100038ea 66              ??         66h    f
        100038eb 0f              ??         0Fh
        100038ec 1f              ??         1Fh
        100038ed 44              ??         44h    D
        100038ee 00              ??         00h
        100038ef 00              ??         00h
        100038f0 68              ??         68h    h
        100038f1 d3              ??         D3h
        100038f2 00              ??         00h
        100038f3 00              ??         00h
        100038f4 00              ??         00h
        100038f5 e9              ??         E9h
        100038f6 ae              ??         AEh
        100038f7 f2              ??         F2h
        100038f8 ff              ??         FFh
        100038f9 ff              ??         FFh
        100038fa 66              ??         66h    f
        100038fb 0f              ??         0Fh
        100038fc 1f              ??         1Fh
        100038fd 44              ??         44h    D
        100038fe 00              ??         00h
        100038ff 00              ??         00h
        10003900 68              ??         68h    h
        10003901 d4              ??         D4h
        10003902 00              ??         00h
        10003903 00              ??         00h
        10003904 00              ??         00h
        10003905 e9              ??         E9h
        10003906 9e              ??         9Eh
        10003907 f2              ??         F2h
        10003908 ff              ??         FFh
        10003909 ff              ??         FFh
        1000390a 66              ??         66h    f
        1000390b 0f              ??         0Fh
        1000390c 1f              ??         1Fh
        1000390d 44              ??         44h    D
        1000390e 00              ??         00h
        1000390f 00              ??         00h
        10003910 68              ??         68h    h
        10003911 d5              ??         D5h
        10003912 00              ??         00h
        10003913 00              ??         00h
        10003914 00              ??         00h
        10003915 e9              ??         E9h
        10003916 8e              ??         8Eh
        10003917 f2              ??         F2h
        10003918 ff              ??         FFh
        10003919 ff              ??         FFh
        1000391a 66              ??         66h    f
        1000391b 0f              ??         0Fh
        1000391c 1f              ??         1Fh
        1000391d 44              ??         44h    D
        1000391e 00              ??         00h
        1000391f 00              ??         00h
        10003920 68              ??         68h    h
        10003921 d6              ??         D6h
        10003922 00              ??         00h
        10003923 00              ??         00h
        10003924 00              ??         00h
        10003925 e9              ??         E9h
        10003926 7e              ??         7Eh    ~
        10003927 f2              ??         F2h
        10003928 ff              ??         FFh
        10003929 ff              ??         FFh
        1000392a 66              ??         66h    f
        1000392b 0f              ??         0Fh
        1000392c 1f              ??         1Fh
        1000392d 44              ??         44h    D
        1000392e 00              ??         00h
        1000392f 00              ??         00h
        10003930 68              ??         68h    h
        10003931 d7              ??         D7h
        10003932 00              ??         00h
        10003933 00              ??         00h
        10003934 00              ??         00h
        10003935 e9              ??         E9h
        10003936 6e              ??         6Eh    n
        10003937 f2              ??         F2h
        10003938 ff              ??         FFh
        10003939 ff              ??         FFh
        1000393a 66              ??         66h    f
        1000393b 0f              ??         0Fh
        1000393c 1f              ??         1Fh
        1000393d 44              ??         44h    D
        1000393e 00              ??         00h
        1000393f 00              ??         00h
        10003940 68              ??         68h    h
        10003941 d8              ??         D8h
        10003942 00              ??         00h
        10003943 00              ??         00h
        10003944 00              ??         00h
        10003945 e9              ??         E9h
        10003946 5e              ??         5Eh    ^
        10003947 f2              ??         F2h
        10003948 ff              ??         FFh
        10003949 ff              ??         FFh
        1000394a 66              ??         66h    f
        1000394b 0f              ??         0Fh
        1000394c 1f              ??         1Fh
        1000394d 44              ??         44h    D
        1000394e 00              ??         00h
        1000394f 00              ??         00h
        10003950 68              ??         68h    h
        10003951 d9              ??         D9h
        10003952 00              ??         00h
        10003953 00              ??         00h
        10003954 00              ??         00h
        10003955 e9              ??         E9h
        10003956 4e              ??         4Eh    N
        10003957 f2              ??         F2h
        10003958 ff              ??         FFh
        10003959 ff              ??         FFh
        1000395a 66              ??         66h    f
        1000395b 0f              ??         0Fh
        1000395c 1f              ??         1Fh
        1000395d 44              ??         44h    D
        1000395e 00              ??         00h
        1000395f 00              ??         00h
        10003960 68              ??         68h    h
        10003961 da              ??         DAh
        10003962 00              ??         00h
        10003963 00              ??         00h
        10003964 00              ??         00h
        10003965 e9              ??         E9h
        10003966 3e              ??         3Eh    >
        10003967 f2              ??         F2h
        10003968 ff              ??         FFh
        10003969 ff              ??         FFh
        1000396a 66              ??         66h    f
        1000396b 0f              ??         0Fh
        1000396c 1f              ??         1Fh
        1000396d 44              ??         44h    D
        1000396e 00              ??         00h
        1000396f 00              ??         00h
        10003970 68              ??         68h    h
        10003971 db              ??         DBh
        10003972 00              ??         00h
        10003973 00              ??         00h
        10003974 00              ??         00h
        10003975 e9              ??         E9h
        10003976 2e              ??         2Eh    .
        10003977 f2              ??         F2h
        10003978 ff              ??         FFh
        10003979 ff              ??         FFh
        1000397a 66              ??         66h    f
        1000397b 0f              ??         0Fh
        1000397c 1f              ??         1Fh
        1000397d 44              ??         44h    D
        1000397e 00              ??         00h
        1000397f 00              ??         00h
        10003980 68              ??         68h    h
        10003981 dc              ??         DCh
        10003982 00              ??         00h
        10003983 00              ??         00h
        10003984 00              ??         00h
        10003985 e9              ??         E9h
        10003986 1e              ??         1Eh
        10003987 f2              ??         F2h
        10003988 ff              ??         FFh
        10003989 ff              ??         FFh
        1000398a 66              ??         66h    f
        1000398b 0f              ??         0Fh
        1000398c 1f              ??         1Fh
        1000398d 44              ??         44h    D
        1000398e 00              ??         00h
        1000398f 00              ??         00h
        10003990 68              ??         68h    h
        10003991 dd              ??         DDh
        10003992 00              ??         00h
        10003993 00              ??         00h
        10003994 00              ??         00h
        10003995 e9              ??         E9h
        10003996 0e              ??         0Eh
        10003997 f2              ??         F2h
        10003998 ff              ??         FFh
        10003999 ff              ??         FFh
        1000399a 66              ??         66h    f
        1000399b 0f              ??         0Fh
        1000399c 1f              ??         1Fh
        1000399d 44              ??         44h    D
        1000399e 00              ??         00h
        1000399f 00              ??         00h
        100039a0 68              ??         68h    h
        100039a1 de              ??         DEh
        100039a2 00              ??         00h
        100039a3 00              ??         00h
        100039a4 00              ??         00h
        100039a5 e9              ??         E9h
        100039a6 fe              ??         FEh
        100039a7 f1              ??         F1h
        100039a8 ff              ??         FFh
        100039a9 ff              ??         FFh
        100039aa 66              ??         66h    f
        100039ab 0f              ??         0Fh
        100039ac 1f              ??         1Fh
        100039ad 44              ??         44h    D
        100039ae 00              ??         00h
        100039af 00              ??         00h
        100039b0 68              ??         68h    h
        100039b1 df              ??         DFh
        100039b2 00              ??         00h
        100039b3 00              ??         00h
        100039b4 00              ??         00h
        100039b5 e9              ??         E9h
        100039b6 ee              ??         EEh
        100039b7 f1              ??         F1h
        100039b8 ff              ??         FFh
        100039b9 ff              ??         FFh
        100039ba 66              ??         66h    f
        100039bb 0f              ??         0Fh
        100039bc 1f              ??         1Fh
        100039bd 44              ??         44h    D
        100039be 00              ??         00h
        100039bf 00              ??         00h
        100039c0 68              ??         68h    h
        100039c1 e0              ??         E0h
        100039c2 00              ??         00h
        100039c3 00              ??         00h
        100039c4 00              ??         00h
        100039c5 e9              ??         E9h
        100039c6 de              ??         DEh
        100039c7 f1              ??         F1h
        100039c8 ff              ??         FFh
        100039c9 ff              ??         FFh
        100039ca 66              ??         66h    f
        100039cb 0f              ??         0Fh
        100039cc 1f              ??         1Fh
        100039cd 44              ??         44h    D
        100039ce 00              ??         00h
        100039cf 00              ??         00h
        100039d0 68              ??         68h    h
        100039d1 e1              ??         E1h
        100039d2 00              ??         00h
        100039d3 00              ??         00h
        100039d4 00              ??         00h
        100039d5 e9              ??         E9h
        100039d6 ce              ??         CEh
        100039d7 f1              ??         F1h
        100039d8 ff              ??         FFh
        100039d9 ff              ??         FFh
        100039da 66              ??         66h    f
        100039db 0f              ??         0Fh
        100039dc 1f              ??         1Fh
        100039dd 44              ??         44h    D
        100039de 00              ??         00h
        100039df 00              ??         00h
        100039e0 68              ??         68h    h
        100039e1 e2              ??         E2h
        100039e2 00              ??         00h
        100039e3 00              ??         00h
        100039e4 00              ??         00h
        100039e5 e9              ??         E9h
        100039e6 be              ??         BEh
        100039e7 f1              ??         F1h
        100039e8 ff              ??         FFh
        100039e9 ff              ??         FFh
        100039ea 66              ??         66h    f
        100039eb 0f              ??         0Fh
        100039ec 1f              ??         1Fh
        100039ed 44              ??         44h    D
        100039ee 00              ??         00h
        100039ef 00              ??         00h
        100039f0 68              ??         68h    h
        100039f1 e3              ??         E3h
        100039f2 00              ??         00h
        100039f3 00              ??         00h
        100039f4 00              ??         00h
        100039f5 e9              ??         E9h
        100039f6 ae              ??         AEh
        100039f7 f1              ??         F1h
        100039f8 ff              ??         FFh
        100039f9 ff              ??         FFh
        100039fa 66              ??         66h    f
        100039fb 0f              ??         0Fh
        100039fc 1f              ??         1Fh
        100039fd 44              ??         44h    D
        100039fe 00              ??         00h
        100039ff 00              ??         00h
        10003a00 68              ??         68h    h
        10003a01 e4              ??         E4h
        10003a02 00              ??         00h
        10003a03 00              ??         00h
        10003a04 00              ??         00h
        10003a05 e9              ??         E9h
        10003a06 9e              ??         9Eh
        10003a07 f1              ??         F1h
        10003a08 ff              ??         FFh
        10003a09 ff              ??         FFh
        10003a0a 66              ??         66h    f
        10003a0b 0f              ??         0Fh
        10003a0c 1f              ??         1Fh
        10003a0d 44              ??         44h    D
        10003a0e 00              ??         00h
        10003a0f 00              ??         00h
        10003a10 68              ??         68h    h
        10003a11 e5              ??         E5h
        10003a12 00              ??         00h
        10003a13 00              ??         00h
        10003a14 00              ??         00h
        10003a15 e9              ??         E9h
        10003a16 8e              ??         8Eh
        10003a17 f1              ??         F1h
        10003a18 ff              ??         FFh
        10003a19 ff              ??         FFh
        10003a1a 66              ??         66h    f
        10003a1b 0f              ??         0Fh
        10003a1c 1f              ??         1Fh
        10003a1d 44              ??         44h    D
        10003a1e 00              ??         00h
        10003a1f 00              ??         00h
        10003a20 68              ??         68h    h
        10003a21 e6              ??         E6h
        10003a22 00              ??         00h
        10003a23 00              ??         00h
        10003a24 00              ??         00h
        10003a25 e9              ??         E9h
        10003a26 7e              ??         7Eh    ~
        10003a27 f1              ??         F1h
        10003a28 ff              ??         FFh
        10003a29 ff              ??         FFh
        10003a2a 66              ??         66h    f
        10003a2b 0f              ??         0Fh
        10003a2c 1f              ??         1Fh
        10003a2d 44              ??         44h    D
        10003a2e 00              ??         00h
        10003a2f 00              ??         00h
        10003a30 68              ??         68h    h
        10003a31 e7              ??         E7h
        10003a32 00              ??         00h
        10003a33 00              ??         00h
        10003a34 00              ??         00h
        10003a35 e9              ??         E9h
        10003a36 6e              ??         6Eh    n
        10003a37 f1              ??         F1h
        10003a38 ff              ??         FFh
        10003a39 ff              ??         FFh
        10003a3a 66              ??         66h    f
        10003a3b 0f              ??         0Fh
        10003a3c 1f              ??         1Fh
        10003a3d 44              ??         44h    D
        10003a3e 00              ??         00h
        10003a3f 00              ??         00h
        10003a40 68              ??         68h    h
        10003a41 e8              ??         E8h
        10003a42 00              ??         00h
        10003a43 00              ??         00h
        10003a44 00              ??         00h
        10003a45 e9              ??         E9h
        10003a46 5e              ??         5Eh    ^
        10003a47 f1              ??         F1h
        10003a48 ff              ??         FFh
        10003a49 ff              ??         FFh
        10003a4a 66              ??         66h    f
        10003a4b 0f              ??         0Fh
        10003a4c 1f              ??         1Fh
        10003a4d 44              ??         44h    D
        10003a4e 00              ??         00h
        10003a4f 00              ??         00h
        10003a50 68              ??         68h    h
        10003a51 e9              ??         E9h
        10003a52 00              ??         00h
        10003a53 00              ??         00h
        10003a54 00              ??         00h
        10003a55 e9              ??         E9h
        10003a56 4e              ??         4Eh    N
        10003a57 f1              ??         F1h
        10003a58 ff              ??         FFh
        10003a59 ff              ??         FFh
        10003a5a 66              ??         66h    f
        10003a5b 0f              ??         0Fh
        10003a5c 1f              ??         1Fh
        10003a5d 44              ??         44h    D
        10003a5e 00              ??         00h
        10003a5f 00              ??         00h
        10003a60 68              ??         68h    h
        10003a61 ea              ??         EAh
        10003a62 00              ??         00h
        10003a63 00              ??         00h
        10003a64 00              ??         00h
        10003a65 e9              ??         E9h
        10003a66 3e              ??         3Eh    >
        10003a67 f1              ??         F1h
        10003a68 ff              ??         FFh
        10003a69 ff              ??         FFh
        10003a6a 66              ??         66h    f
        10003a6b 0f              ??         0Fh
        10003a6c 1f              ??         1Fh
        10003a6d 44              ??         44h    D
        10003a6e 00              ??         00h
        10003a6f 00              ??         00h
        10003a70 68              ??         68h    h
        10003a71 eb              ??         EBh
        10003a72 00              ??         00h
        10003a73 00              ??         00h
        10003a74 00              ??         00h
        10003a75 e9              ??         E9h
        10003a76 2e              ??         2Eh    .
        10003a77 f1              ??         F1h
        10003a78 ff              ??         FFh
        10003a79 ff              ??         FFh
        10003a7a 66              ??         66h    f
        10003a7b 0f              ??         0Fh
        10003a7c 1f              ??         1Fh
        10003a7d 44              ??         44h    D
        10003a7e 00              ??         00h
        10003a7f 00              ??         00h
        10003a80 68              ??         68h    h
        10003a81 ec              ??         ECh
        10003a82 00              ??         00h
        10003a83 00              ??         00h
        10003a84 00              ??         00h
        10003a85 e9              ??         E9h
        10003a86 1e              ??         1Eh
        10003a87 f1              ??         F1h
        10003a88 ff              ??         FFh
        10003a89 ff              ??         FFh
        10003a8a 66              ??         66h    f
        10003a8b 0f              ??         0Fh
        10003a8c 1f              ??         1Fh
        10003a8d 44              ??         44h    D
        10003a8e 00              ??         00h
        10003a8f 00              ??         00h
        10003a90 68              ??         68h    h
        10003a91 ed              ??         EDh
        10003a92 00              ??         00h
        10003a93 00              ??         00h
        10003a94 00              ??         00h
        10003a95 e9              ??         E9h
        10003a96 0e              ??         0Eh
        10003a97 f1              ??         F1h
        10003a98 ff              ??         FFh
        10003a99 ff              ??         FFh
        10003a9a 66              ??         66h    f
        10003a9b 0f              ??         0Fh
        10003a9c 1f              ??         1Fh
        10003a9d 44              ??         44h    D
        10003a9e 00              ??         00h
        10003a9f 00              ??         00h
        10003aa0 68              ??         68h    h
        10003aa1 ee              ??         EEh
        10003aa2 00              ??         00h
        10003aa3 00              ??         00h
        10003aa4 00              ??         00h
        10003aa5 e9              ??         E9h
        10003aa6 fe              ??         FEh
        10003aa7 f0              ??         F0h
        10003aa8 ff              ??         FFh
        10003aa9 ff              ??         FFh
        10003aaa 66              ??         66h    f
        10003aab 0f              ??         0Fh
        10003aac 1f              ??         1Fh
        10003aad 44              ??         44h    D
        10003aae 00              ??         00h
        10003aaf 00              ??         00h
        10003ab0 68              ??         68h    h
        10003ab1 ef              ??         EFh
        10003ab2 00              ??         00h
        10003ab3 00              ??         00h
        10003ab4 00              ??         00h
        10003ab5 e9              ??         E9h
        10003ab6 ee              ??         EEh
        10003ab7 f0              ??         F0h
        10003ab8 ff              ??         FFh
        10003ab9 ff              ??         FFh
        10003aba 66              ??         66h    f
        10003abb 0f              ??         0Fh
        10003abc 1f              ??         1Fh
        10003abd 44              ??         44h    D
        10003abe 00              ??         00h
        10003abf 00              ??         00h
        10003ac0 68              ??         68h    h
        10003ac1 f0              ??         F0h
        10003ac2 00              ??         00h
        10003ac3 00              ??         00h
        10003ac4 00              ??         00h
        10003ac5 e9              ??         E9h
        10003ac6 de              ??         DEh
        10003ac7 f0              ??         F0h
        10003ac8 ff              ??         FFh
        10003ac9 ff              ??         FFh
        10003aca 66              ??         66h    f
        10003acb 0f              ??         0Fh
        10003acc 1f              ??         1Fh
        10003acd 44              ??         44h    D
        10003ace 00              ??         00h
        10003acf 00              ??         00h
        10003ad0 68              ??         68h    h
        10003ad1 f1              ??         F1h
        10003ad2 00              ??         00h
        10003ad3 00              ??         00h
        10003ad4 00              ??         00h
        10003ad5 e9              ??         E9h
        10003ad6 ce              ??         CEh
        10003ad7 f0              ??         F0h
        10003ad8 ff              ??         FFh
        10003ad9 ff              ??         FFh
        10003ada 66              ??         66h    f
        10003adb 0f              ??         0Fh
        10003adc 1f              ??         1Fh
        10003add 44              ??         44h    D
        10003ade 00              ??         00h
        10003adf 00              ??         00h
        10003ae0 68              ??         68h    h
        10003ae1 f2              ??         F2h
        10003ae2 00              ??         00h
        10003ae3 00              ??         00h
        10003ae4 00              ??         00h
        10003ae5 e9              ??         E9h
        10003ae6 be              ??         BEh
        10003ae7 f0              ??         F0h
        10003ae8 ff              ??         FFh
        10003ae9 ff              ??         FFh
        10003aea 66              ??         66h    f
        10003aeb 0f              ??         0Fh
        10003aec 1f              ??         1Fh
        10003aed 44              ??         44h    D
        10003aee 00              ??         00h
        10003aef 00              ??         00h
        10003af0 68              ??         68h    h
        10003af1 f3              ??         F3h
        10003af2 00              ??         00h
        10003af3 00              ??         00h
        10003af4 00              ??         00h
        10003af5 e9              ??         E9h
        10003af6 ae              ??         AEh
        10003af7 f0              ??         F0h
        10003af8 ff              ??         FFh
        10003af9 ff              ??         FFh
        10003afa 66              ??         66h    f
        10003afb 0f              ??         0Fh
        10003afc 1f              ??         1Fh
        10003afd 44              ??         44h    D
        10003afe 00              ??         00h
        10003aff 00              ??         00h
        10003b00 68              ??         68h    h
        10003b01 f4              ??         F4h
        10003b02 00              ??         00h
        10003b03 00              ??         00h
        10003b04 00              ??         00h
        10003b05 e9              ??         E9h
        10003b06 9e              ??         9Eh
        10003b07 f0              ??         F0h
        10003b08 ff              ??         FFh
        10003b09 ff              ??         FFh
        10003b0a 66              ??         66h    f
        10003b0b 0f              ??         0Fh
        10003b0c 1f              ??         1Fh
        10003b0d 44              ??         44h    D
        10003b0e 00              ??         00h
        10003b0f 00              ??         00h
        10003b10 68              ??         68h    h
        10003b11 f5              ??         F5h
        10003b12 00              ??         00h
        10003b13 00              ??         00h
        10003b14 00              ??         00h
        10003b15 e9              ??         E9h
        10003b16 8e              ??         8Eh
        10003b17 f0              ??         F0h
        10003b18 ff              ??         FFh
        10003b19 ff              ??         FFh
        10003b1a 66              ??         66h    f
        10003b1b 0f              ??         0Fh
        10003b1c 1f              ??         1Fh
        10003b1d 44              ??         44h    D
        10003b1e 00              ??         00h
        10003b1f 00              ??         00h
        10003b20 68              ??         68h    h
        10003b21 f6              ??         F6h
        10003b22 00              ??         00h
        10003b23 00              ??         00h
        10003b24 00              ??         00h
        10003b25 e9              ??         E9h
        10003b26 7e              ??         7Eh    ~
        10003b27 f0              ??         F0h
        10003b28 ff              ??         FFh
        10003b29 ff              ??         FFh
        10003b2a 66              ??         66h    f
        10003b2b 0f              ??         0Fh
        10003b2c 1f              ??         1Fh
        10003b2d 44              ??         44h    D
        10003b2e 00              ??         00h
        10003b2f 00              ??         00h
        10003b30 68              ??         68h    h
        10003b31 f7              ??         F7h
        10003b32 00              ??         00h
        10003b33 00              ??         00h
        10003b34 00              ??         00h
        10003b35 e9              ??         E9h
        10003b36 6e              ??         6Eh    n
        10003b37 f0              ??         F0h
        10003b38 ff              ??         FFh
        10003b39 ff              ??         FFh
        10003b3a 66              ??         66h    f
        10003b3b 0f              ??         0Fh
        10003b3c 1f              ??         1Fh
        10003b3d 44              ??         44h    D
        10003b3e 00              ??         00h
        10003b3f 00              ??         00h
        10003b40 68              ??         68h    h
        10003b41 f8              ??         F8h
        10003b42 00              ??         00h
        10003b43 00              ??         00h
        10003b44 00              ??         00h
        10003b45 e9              ??         E9h
        10003b46 5e              ??         5Eh    ^
        10003b47 f0              ??         F0h
        10003b48 ff              ??         FFh
        10003b49 ff              ??         FFh
        10003b4a 66              ??         66h    f
        10003b4b 0f              ??         0Fh
        10003b4c 1f              ??         1Fh
        10003b4d 44              ??         44h    D
        10003b4e 00              ??         00h
        10003b4f 00              ??         00h
        10003b50 68              ??         68h    h
        10003b51 f9              ??         F9h
        10003b52 00              ??         00h
        10003b53 00              ??         00h
        10003b54 00              ??         00h
        10003b55 e9              ??         E9h
        10003b56 4e              ??         4Eh    N
        10003b57 f0              ??         F0h
        10003b58 ff              ??         FFh
        10003b59 ff              ??         FFh
        10003b5a 66              ??         66h    f
        10003b5b 0f              ??         0Fh
        10003b5c 1f              ??         1Fh
        10003b5d 44              ??         44h    D
        10003b5e 00              ??         00h
        10003b5f 00              ??         00h
        10003b60 68              ??         68h    h
        10003b61 fa              ??         FAh
        10003b62 00              ??         00h
        10003b63 00              ??         00h
        10003b64 00              ??         00h
        10003b65 e9              ??         E9h
        10003b66 3e              ??         3Eh    >
        10003b67 f0              ??         F0h
        10003b68 ff              ??         FFh
        10003b69 ff              ??         FFh
        10003b6a 66              ??         66h    f
        10003b6b 0f              ??         0Fh
        10003b6c 1f              ??         1Fh
        10003b6d 44              ??         44h    D
        10003b6e 00              ??         00h
        10003b6f 00              ??         00h
        10003b70 68              ??         68h    h
        10003b71 fb              ??         FBh
        10003b72 00              ??         00h
        10003b73 00              ??         00h
        10003b74 00              ??         00h
        10003b75 e9              ??         E9h
        10003b76 2e              ??         2Eh    .
        10003b77 f0              ??         F0h
        10003b78 ff              ??         FFh
        10003b79 ff              ??         FFh
        10003b7a 66              ??         66h    f
        10003b7b 0f              ??         0Fh
        10003b7c 1f              ??         1Fh
        10003b7d 44              ??         44h    D
        10003b7e 00              ??         00h
        10003b7f 00              ??         00h
        10003b80 68              ??         68h    h
        10003b81 fc              ??         FCh
        10003b82 00              ??         00h
        10003b83 00              ??         00h
        10003b84 00              ??         00h
        10003b85 e9              ??         E9h
        10003b86 1e              ??         1Eh
        10003b87 f0              ??         F0h
        10003b88 ff              ??         FFh
        10003b89 ff              ??         FFh
        10003b8a 66              ??         66h    f
        10003b8b 0f              ??         0Fh
        10003b8c 1f              ??         1Fh
        10003b8d 44              ??         44h    D
        10003b8e 00              ??         00h
        10003b8f 00              ??         00h
        10003b90 68              ??         68h    h
        10003b91 fd              ??         FDh
        10003b92 00              ??         00h
        10003b93 00              ??         00h
        10003b94 00              ??         00h
        10003b95 e9              ??         E9h
        10003b96 0e              ??         0Eh
        10003b97 f0              ??         F0h
        10003b98 ff              ??         FFh
        10003b99 ff              ??         FFh
        10003b9a 66              ??         66h    f
        10003b9b 0f              ??         0Fh
        10003b9c 1f              ??         1Fh
        10003b9d 44              ??         44h    D
        10003b9e 00              ??         00h
        10003b9f 00              ??         00h
        10003ba0 68              ??         68h    h
        10003ba1 fe              ??         FEh
        10003ba2 00              ??         00h
        10003ba3 00              ??         00h
        10003ba4 00              ??         00h
        10003ba5 e9              ??         E9h
        10003ba6 fe              ??         FEh
        10003ba7 ef              ??         EFh
        10003ba8 ff              ??         FFh
        10003ba9 ff              ??         FFh
        10003baa 66              ??         66h    f
        10003bab 0f              ??         0Fh
        10003bac 1f              ??         1Fh
        10003bad 44              ??         44h    D
        10003bae 00              ??         00h
        10003baf 00              ??         00h
        10003bb0 68              ??         68h    h
        10003bb1 ff              ??         FFh
        10003bb2 00              ??         00h
        10003bb3 00              ??         00h
        10003bb4 00              ??         00h
        10003bb5 e9              ??         E9h
        10003bb6 ee              ??         EEh
        10003bb7 ef              ??         EFh
        10003bb8 ff              ??         FFh
        10003bb9 ff              ??         FFh
        10003bba 6a              ??         6Ah    j
        10003bbb 00              ??         00h
        10003bbc 6a              ??         6Ah    j
        10003bbd 00              ??         00h
        10003bbe 6a              ??         6Ah    j
        10003bbf 00              ??         00h
        10003bc0 6a              ??         6Ah    j
        10003bc1 03              ??         03h
        10003bc2 6a              ??         6Ah    j
        10003bc3 00              ??         00h
        10003bc4 6a              ??         6Ah    j
        10003bc5 00              ??         00h
        10003bc6 50              ??         50h    P
        10003bc7 48              ??         48h    H
        10003bc8 8d              ??         8Dh
        10003bc9 05              ??         05h
        10003bca e2              ??         E2h
        10003bcb 08              ??         08h
        10003bcc 00              ??         00h
        10003bcd 00              ??         00h
        10003bce e9              ??         E9h
        10003bcf 2d              ??         2Dh    -
        10003bd0 ef              ??         EFh
        10003bd1 ff              ??         FFh
        10003bd2 ff              ??         FFh
        10003bd3 66              ??         66h    f
        10003bd4 2e              ??         2Eh    .
        10003bd5 0f              ??         0Fh
        10003bd6 1f              ??         1Fh
        10003bd7 84              ??         84h
        10003bd8 00              ??         00h
        10003bd9 00              ??         00h
        10003bda 00              ??         00h
        10003bdb 00              ??         00h
        10003bdc 00              ??         00h
        10003bdd 0f              ??         0Fh
        10003bde 1f              ??         1Fh
        10003bdf 00              ??         00h
                             DAT_10003be0                                    XREF[1]:     FUN_10001ad0:10001b97(*)  
        10003be0 40              ??         40h    @                                         ?  ->  10002540
        10003be1 25              ??         25h    %
        10003be2 00              ??         00h
        10003be3 10              ??         10h
        10003be4 00              ??         00h
        10003be5 00              ??         00h
        10003be6 00              ??         00h
        10003be7 00              ??         00h
        10003be8 38              ??         38h    8                                         ?  ->  10002638
        10003be9 26              ??         26h    &
        10003bea 00              ??         00h
        10003beb 10              ??         10h
        10003bec 00              ??         00h
        10003bed 00              ??         00h
        10003bee 00              ??         00h
        10003bef 00              ??         00h
        10003bf0 60              ??         60h    `                                         ?  ->  10002660
        10003bf1 26              ??         26h    &
        10003bf2 00              ??         00h
        10003bf3 10              ??         10h
        10003bf4 00              ??         00h
        10003bf5 00              ??         00h
        10003bf6 00              ??         00h
        10003bf7 00              ??         00h
        10003bf8 f2              ??         F2h                                              ?  ->  100026f2
        10003bf9 26              ??         26h    &
        10003bfa 00              ??         00h
        10003bfb 10              ??         10h
        10003bfc 00              ??         00h
        10003bfd 00              ??         00h
        10003bfe 00              ??         00h
        10003bff 00              ??         00h
        10003c00 38              ??         38h    8                                         ?  ->  10002738
        10003c01 27              ??         27h    '
        10003c02 00              ??         00h
        10003c03 10              ??         10h
        10003c04 00              ??         00h
        10003c05 00              ??         00h
        10003c06 00              ??         00h
        10003c07 00              ??         00h
        10003c08 00              ??         00h                                              ?  ->  10002f00
        10003c09 2f              ??         2Fh    /
        10003c0a 00              ??         00h
        10003c0b 10              ??         10h
        10003c0c 00              ??         00h
        10003c0d 00              ??         00h
        10003c0e 00              ??         00h
        10003c0f 00              ??         00h
        10003c10 ba              ??         BAh                                              ?  ->  100020ba
        10003c11 20              ??         20h     
        10003c12 00              ??         00h
        10003c13 10              ??         10h
        10003c14 00              ??         00h
        10003c15 00              ??         00h
        10003c16 00              ??         00h
        10003c17 00              ??         00h
        10003c18 28              ??         28h    (                                         ?  ->  10002128
        10003c19 21              ??         21h    !
        10003c1a 00              ??         00h
        10003c1b 10              ??         10h
        10003c1c 00              ??         00h
        10003c1d 00              ??         00h
        10003c1e 00              ??         00h
        10003c1f 00              ??         00h
        10003c20 c0              ??         C0h                                              ?  ->  100010c0
        10003c21 10              ??         10h
        10003c22 00              ??         00h
        10003c23 10              ??         10h
        10003c24 00              ??         00h
        10003c25 00              ??         00h
        10003c26 00              ??         00h
        10003c27 00              ??         00h
        10003c28 48              ??         48h    H
        10003c29 8d              ??         8Dh
        10003c2a 05              ??         05h
        10003c2b 11              ??         11h
        10003c2c 00              ??         00h
        10003c2d 00              ??         00h
        10003c2e 00              ??         00h
        10003c2f 67              ??         67h    g
        10003c30 48              ??         48h    H
        10003c31 8d              ??         8Dh
        10003c32 0c              ??         0Ch
        10003c33 8d              ??         8Dh
        10003c34 00              ??         00h
        10003c35 00              ??         00h
        10003c36 00              ??         00h
        10003c37 00              ??         00h
        10003c38 48              ??         48h    H
        10003c39 01              ??         01h
        10003c3a c8              ??         C8h
        10003c3b ff              ??         FFh
        10003c3c e0              ??         E0h
        10003c3d 0f              ??         0Fh
        10003c3e 1f              ??         1Fh
        10003c3f 00              ??         00h
        10003c40 90              ??         90h
        10003c41 cd              ??         CDh
        10003c42 00              ??         00h
        10003c43 c3              ??         C3h
        10003c44 90              ??         90h
        10003c45 cd              ??         CDh
        10003c46 01              ??         01h
        10003c47 c3              ??         C3h
        10003c48 90              ??         90h
        10003c49 cd              ??         CDh
        10003c4a 02              ??         02h
        10003c4b c3              ??         C3h
        10003c4c 90              ??         90h
        10003c4d cd              ??         CDh
        10003c4e 03              ??         03h
        10003c4f c3              ??         C3h
        10003c50 90              ??         90h
        10003c51 cd              ??         CDh
        10003c52 04              ??         04h
        10003c53 c3              ??         C3h
        10003c54 90              ??         90h
        10003c55 cd              ??         CDh
        10003c56 05              ??         05h
        10003c57 c3              ??         C3h
        10003c58 90              ??         90h
        10003c59 cd              ??         CDh
        10003c5a 06              ??         06h
        10003c5b c3              ??         C3h
        10003c5c 90              ??         90h
        10003c5d cd              ??         CDh
        10003c5e 07              ??         07h
        10003c5f c3              ??         C3h
        10003c60 90              ??         90h
        10003c61 cd              ??         CDh
        10003c62 08              ??         08h
        10003c63 c3              ??         C3h
        10003c64 90              ??         90h
        10003c65 cd              ??         CDh
        10003c66 09              ??         09h
        10003c67 c3              ??         C3h
        10003c68 90              ??         90h
        10003c69 cd              ??         CDh
        10003c6a 0a              ??         0Ah
        10003c6b c3              ??         C3h
        10003c6c 90              ??         90h
        10003c6d cd              ??         CDh
        10003c6e 0b              ??         0Bh
        10003c6f c3              ??         C3h
        10003c70 90              ??         90h
        10003c71 cd              ??         CDh
        10003c72 0c              ??         0Ch
        10003c73 c3              ??         C3h
        10003c74 90              ??         90h
        10003c75 cd              ??         CDh
        10003c76 0d              ??         0Dh
        10003c77 c3              ??         C3h
        10003c78 90              ??         90h
        10003c79 cd              ??         CDh
        10003c7a 0e              ??         0Eh
        10003c7b c3              ??         C3h
        10003c7c 90              ??         90h
        10003c7d cd              ??         CDh
        10003c7e 0f              ??         0Fh
        10003c7f c3              ??         C3h
        10003c80 90              ??         90h
        10003c81 cd              ??         CDh
        10003c82 10              ??         10h
        10003c83 c3              ??         C3h
        10003c84 90              ??         90h
        10003c85 cd              ??         CDh
        10003c86 11              ??         11h
        10003c87 c3              ??         C3h
        10003c88 90              ??         90h
        10003c89 cd              ??         CDh
        10003c8a 12              ??         12h
        10003c8b c3              ??         C3h
        10003c8c 90              ??         90h
        10003c8d cd              ??         CDh
        10003c8e 13              ??         13h
        10003c8f c3              ??         C3h
        10003c90 90              ??         90h
        10003c91 cd              ??         CDh
        10003c92 14              ??         14h
        10003c93 c3              ??         C3h
        10003c94 90              ??         90h
        10003c95 cd              ??         CDh
        10003c96 15              ??         15h
        10003c97 c3              ??         C3h
        10003c98 90              ??         90h
        10003c99 cd              ??         CDh
        10003c9a 16              ??         16h
        10003c9b c3              ??         C3h
        10003c9c 90              ??         90h
        10003c9d cd              ??         CDh
        10003c9e 17              ??         17h
        10003c9f c3              ??         C3h
        10003ca0 90              ??         90h
        10003ca1 cd              ??         CDh
        10003ca2 18              ??         18h
        10003ca3 c3              ??         C3h
        10003ca4 90              ??         90h
        10003ca5 cd              ??         CDh
        10003ca6 19              ??         19h
        10003ca7 c3              ??         C3h
        10003ca8 90              ??         90h
        10003ca9 cd              ??         CDh
        10003caa 1a              ??         1Ah
        10003cab c3              ??         C3h
        10003cac 90              ??         90h
        10003cad cd              ??         CDh
        10003cae 1b              ??         1Bh
        10003caf c3              ??         C3h
        10003cb0 90              ??         90h
        10003cb1 cd              ??         CDh
        10003cb2 1c              ??         1Ch
        10003cb3 c3              ??         C3h
        10003cb4 90              ??         90h
        10003cb5 cd              ??         CDh
        10003cb6 1d              ??         1Dh
        10003cb7 c3              ??         C3h
        10003cb8 90              ??         90h
        10003cb9 cd              ??         CDh
        10003cba 1e              ??         1Eh
        10003cbb c3              ??         C3h
        10003cbc 90              ??         90h
        10003cbd cd              ??         CDh
        10003cbe 1f              ??         1Fh
        10003cbf c3              ??         C3h
        10003cc0 90              ??         90h
        10003cc1 cd              ??         CDh
        10003cc2 20              ??         20h     
        10003cc3 c3              ??         C3h
        10003cc4 90              ??         90h
        10003cc5 cd              ??         CDh
        10003cc6 21              ??         21h    !
        10003cc7 c3              ??         C3h
        10003cc8 90              ??         90h
        10003cc9 cd              ??         CDh
        10003cca 22              ??         22h    "
        10003ccb c3              ??         C3h
        10003ccc 90              ??         90h
        10003ccd cd              ??         CDh
        10003cce 23              ??         23h    #
        10003ccf c3              ??         C3h
        10003cd0 90              ??         90h
        10003cd1 cd              ??         CDh
        10003cd2 24              ??         24h    $
        10003cd3 c3              ??         C3h
        10003cd4 90              ??         90h
        10003cd5 cd              ??         CDh
        10003cd6 25              ??         25h    %
        10003cd7 c3              ??         C3h
        10003cd8 90              ??         90h
        10003cd9 cd              ??         CDh
        10003cda 26              ??         26h    &
        10003cdb c3              ??         C3h
        10003cdc 90              ??         90h
        10003cdd cd              ??         CDh
        10003cde 27              ??         27h    '
        10003cdf c3              ??         C3h
        10003ce0 90              ??         90h
        10003ce1 cd              ??         CDh
        10003ce2 28              ??         28h    (
        10003ce3 c3              ??         C3h
        10003ce4 90              ??         90h
        10003ce5 cd              ??         CDh
        10003ce6 29              ??         29h    )
        10003ce7 c3              ??         C3h
        10003ce8 90              ??         90h
        10003ce9 cd              ??         CDh
        10003cea 2a              ??         2Ah    *
        10003ceb c3              ??         C3h
        10003cec 90              ??         90h
        10003ced cd              ??         CDh
        10003cee 2b              ??         2Bh    +
        10003cef c3              ??         C3h
        10003cf0 90              ??         90h
        10003cf1 cd              ??         CDh
        10003cf2 2c              ??         2Ch    ,
        10003cf3 c3              ??         C3h
        10003cf4 90              ??         90h
        10003cf5 cd              ??         CDh
        10003cf6 2d              ??         2Dh    -
        10003cf7 c3              ??         C3h
        10003cf8 90              ??         90h
        10003cf9 cd              ??         CDh
        10003cfa 2e              ??         2Eh    .
        10003cfb c3              ??         C3h
        10003cfc 90              ??         90h
        10003cfd cd              ??         CDh
        10003cfe 2f              ??         2Fh    /
        10003cff c3              ??         C3h
        10003d00 90              ??         90h
        10003d01 cd              ??         CDh
        10003d02 30              ??         30h    0
        10003d03 c3              ??         C3h
        10003d04 90              ??         90h
        10003d05 cd              ??         CDh
        10003d06 31              ??         31h    1
        10003d07 c3              ??         C3h
        10003d08 90              ??         90h
        10003d09 cd              ??         CDh
        10003d0a 32              ??         32h    2
        10003d0b c3              ??         C3h
        10003d0c 90              ??         90h
        10003d0d cd              ??         CDh
        10003d0e 33              ??         33h    3
        10003d0f c3              ??         C3h
        10003d10 90              ??         90h
        10003d11 cd              ??         CDh
        10003d12 34              ??         34h    4
        10003d13 c3              ??         C3h
        10003d14 90              ??         90h
        10003d15 cd              ??         CDh
        10003d16 35              ??         35h    5
        10003d17 c3              ??         C3h
        10003d18 90              ??         90h
        10003d19 cd              ??         CDh
        10003d1a 36              ??         36h    6
        10003d1b c3              ??         C3h
        10003d1c 90              ??         90h
        10003d1d cd              ??         CDh
        10003d1e 37              ??         37h    7
        10003d1f c3              ??         C3h
        10003d20 90              ??         90h
        10003d21 cd              ??         CDh
        10003d22 38              ??         38h    8
        10003d23 c3              ??         C3h
        10003d24 90              ??         90h
        10003d25 cd              ??         CDh
        10003d26 39              ??         39h    9
        10003d27 c3              ??         C3h
        10003d28 90              ??         90h
        10003d29 cd              ??         CDh
        10003d2a 3a              ??         3Ah    :
        10003d2b c3              ??         C3h
        10003d2c 90              ??         90h
        10003d2d cd              ??         CDh
        10003d2e 3b              ??         3Bh    ;
        10003d2f c3              ??         C3h
        10003d30 90              ??         90h
        10003d31 cd              ??         CDh
        10003d32 3c              ??         3Ch    <
        10003d33 c3              ??         C3h
        10003d34 90              ??         90h
        10003d35 cd              ??         CDh
        10003d36 3d              ??         3Dh    =
        10003d37 c3              ??         C3h
        10003d38 90              ??         90h
        10003d39 cd              ??         CDh
        10003d3a 3e              ??         3Eh    >
        10003d3b c3              ??         C3h
        10003d3c 90              ??         90h
        10003d3d cd              ??         CDh
        10003d3e 3f              ??         3Fh    ?
        10003d3f c3              ??         C3h
        10003d40 90              ??         90h
        10003d41 cd              ??         CDh
        10003d42 40              ??         40h    @
        10003d43 c3              ??         C3h
        10003d44 90              ??         90h
        10003d45 cd              ??         CDh
        10003d46 41              ??         41h    A
        10003d47 c3              ??         C3h
        10003d48 90              ??         90h
        10003d49 cd              ??         CDh
        10003d4a 42              ??         42h    B
        10003d4b c3              ??         C3h
        10003d4c 90              ??         90h
        10003d4d cd              ??         CDh
        10003d4e 43              ??         43h    C
        10003d4f c3              ??         C3h
        10003d50 90              ??         90h
        10003d51 cd              ??         CDh
        10003d52 44              ??         44h    D
        10003d53 c3              ??         C3h
        10003d54 90              ??         90h
        10003d55 cd              ??         CDh
        10003d56 45              ??         45h    E
        10003d57 c3              ??         C3h
        10003d58 90              ??         90h
        10003d59 cd              ??         CDh
        10003d5a 46              ??         46h    F
        10003d5b c3              ??         C3h
        10003d5c 90              ??         90h
        10003d5d cd              ??         CDh
        10003d5e 47              ??         47h    G
        10003d5f c3              ??         C3h
        10003d60 90              ??         90h
        10003d61 cd              ??         CDh
        10003d62 48              ??         48h    H
        10003d63 c3              ??         C3h
        10003d64 90              ??         90h
        10003d65 cd              ??         CDh
        10003d66 49              ??         49h    I
        10003d67 c3              ??         C3h
        10003d68 90              ??         90h
        10003d69 cd              ??         CDh
        10003d6a 4a              ??         4Ah    J
        10003d6b c3              ??         C3h
        10003d6c 90              ??         90h
        10003d6d cd              ??         CDh
        10003d6e 4b              ??         4Bh    K
        10003d6f c3              ??         C3h
        10003d70 90              ??         90h
        10003d71 cd              ??         CDh
        10003d72 4c              ??         4Ch    L
        10003d73 c3              ??         C3h
        10003d74 90              ??         90h
        10003d75 cd              ??         CDh
        10003d76 4d              ??         4Dh    M
        10003d77 c3              ??         C3h
        10003d78 90              ??         90h
        10003d79 cd              ??         CDh
        10003d7a 4e              ??         4Eh    N
        10003d7b c3              ??         C3h
        10003d7c 90              ??         90h
        10003d7d cd              ??         CDh
        10003d7e 4f              ??         4Fh    O
        10003d7f c3              ??         C3h
        10003d80 90              ??         90h
        10003d81 cd              ??         CDh
        10003d82 50              ??         50h    P
        10003d83 c3              ??         C3h
        10003d84 90              ??         90h
        10003d85 cd              ??         CDh
        10003d86 51              ??         51h    Q
        10003d87 c3              ??         C3h
        10003d88 90              ??         90h
        10003d89 cd              ??         CDh
        10003d8a 52              ??         52h    R
        10003d8b c3              ??         C3h
        10003d8c 90              ??         90h
        10003d8d cd              ??         CDh
        10003d8e 53              ??         53h    S
        10003d8f c3              ??         C3h
        10003d90 90              ??         90h
        10003d91 cd              ??         CDh
        10003d92 54              ??         54h    T
        10003d93 c3              ??         C3h
        10003d94 90              ??         90h
        10003d95 cd              ??         CDh
        10003d96 55              ??         55h    U
        10003d97 c3              ??         C3h
        10003d98 90              ??         90h
        10003d99 cd              ??         CDh
        10003d9a 56              ??         56h    V
        10003d9b c3              ??         C3h
        10003d9c 90              ??         90h
        10003d9d cd              ??         CDh
        10003d9e 57              ??         57h    W
        10003d9f c3              ??         C3h
        10003da0 90              ??         90h
        10003da1 cd              ??         CDh
        10003da2 58              ??         58h    X
        10003da3 c3              ??         C3h
        10003da4 90              ??         90h
        10003da5 cd              ??         CDh
        10003da6 59              ??         59h    Y
        10003da7 c3              ??         C3h
        10003da8 90              ??         90h
        10003da9 cd              ??         CDh
        10003daa 5a              ??         5Ah    Z
        10003dab c3              ??         C3h
        10003dac 90              ??         90h
        10003dad cd              ??         CDh
        10003dae 5b              ??         5Bh    [
        10003daf c3              ??         C3h
        10003db0 90              ??         90h
        10003db1 cd              ??         CDh
        10003db2 5c              ??         5Ch    \
        10003db3 c3              ??         C3h
        10003db4 90              ??         90h
        10003db5 cd              ??         CDh
        10003db6 5d              ??         5Dh    ]
        10003db7 c3              ??         C3h
        10003db8 90              ??         90h
        10003db9 cd              ??         CDh
        10003dba 5e              ??         5Eh    ^
        10003dbb c3              ??         C3h
        10003dbc 90              ??         90h
        10003dbd cd              ??         CDh
        10003dbe 5f              ??         5Fh    _
        10003dbf c3              ??         C3h
        10003dc0 90              ??         90h
        10003dc1 cd              ??         CDh
        10003dc2 60              ??         60h    `
        10003dc3 c3              ??         C3h
        10003dc4 90              ??         90h
        10003dc5 cd              ??         CDh
        10003dc6 61              ??         61h    a
        10003dc7 c3              ??         C3h
        10003dc8 90              ??         90h
        10003dc9 cd              ??         CDh
        10003dca 62              ??         62h    b
        10003dcb c3              ??         C3h
        10003dcc 90              ??         90h
        10003dcd cd              ??         CDh
        10003dce 63              ??         63h    c
        10003dcf c3              ??         C3h
        10003dd0 90              ??         90h
        10003dd1 cd              ??         CDh
        10003dd2 64              ??         64h    d
        10003dd3 c3              ??         C3h
        10003dd4 90              ??         90h
        10003dd5 cd              ??         CDh
        10003dd6 65              ??         65h    e
        10003dd7 c3              ??         C3h
        10003dd8 90              ??         90h
        10003dd9 cd              ??         CDh
        10003dda 66              ??         66h    f
        10003ddb c3              ??         C3h
        10003ddc 90              ??         90h
        10003ddd cd              ??         CDh
        10003dde 67              ??         67h    g
        10003ddf c3              ??         C3h
        10003de0 90              ??         90h
        10003de1 cd              ??         CDh
        10003de2 68              ??         68h    h
        10003de3 c3              ??         C3h
        10003de4 90              ??         90h
        10003de5 cd              ??         CDh
        10003de6 69              ??         69h    i
        10003de7 c3              ??         C3h
        10003de8 90              ??         90h
        10003de9 cd              ??         CDh
        10003dea 6a              ??         6Ah    j
        10003deb c3              ??         C3h
        10003dec 90              ??         90h
        10003ded cd              ??         CDh
        10003dee 6b              ??         6Bh    k
        10003def c3              ??         C3h
        10003df0 90              ??         90h
        10003df1 cd              ??         CDh
        10003df2 6c              ??         6Ch    l
        10003df3 c3              ??         C3h
        10003df4 90              ??         90h
        10003df5 cd              ??         CDh
        10003df6 6d              ??         6Dh    m
        10003df7 c3              ??         C3h
        10003df8 90              ??         90h
        10003df9 cd              ??         CDh
        10003dfa 6e              ??         6Eh    n
        10003dfb c3              ??         C3h
        10003dfc 90              ??         90h
        10003dfd cd              ??         CDh
        10003dfe 6f              ??         6Fh    o
        10003dff c3              ??         C3h
        10003e00 90              ??         90h
        10003e01 cd              ??         CDh
        10003e02 70              ??         70h    p
        10003e03 c3              ??         C3h
        10003e04 90              ??         90h
        10003e05 cd              ??         CDh
        10003e06 71              ??         71h    q
        10003e07 c3              ??         C3h
        10003e08 90              ??         90h
        10003e09 cd              ??         CDh
        10003e0a 72              ??         72h    r
        10003e0b c3              ??         C3h
        10003e0c 90              ??         90h
        10003e0d cd              ??         CDh
        10003e0e 73              ??         73h    s
        10003e0f c3              ??         C3h
        10003e10 90              ??         90h
        10003e11 cd              ??         CDh
        10003e12 74              ??         74h    t
        10003e13 c3              ??         C3h
        10003e14 90              ??         90h
        10003e15 cd              ??         CDh
        10003e16 75              ??         75h    u
        10003e17 c3              ??         C3h
        10003e18 90              ??         90h
        10003e19 cd              ??         CDh
        10003e1a 76              ??         76h    v
        10003e1b c3              ??         C3h
        10003e1c 90              ??         90h
        10003e1d cd              ??         CDh
        10003e1e 77              ??         77h    w
        10003e1f c3              ??         C3h
        10003e20 90              ??         90h
        10003e21 cd              ??         CDh
        10003e22 78              ??         78h    x
        10003e23 c3              ??         C3h
        10003e24 90              ??         90h
        10003e25 cd              ??         CDh
        10003e26 79              ??         79h    y
        10003e27 c3              ??         C3h
        10003e28 90              ??         90h
        10003e29 cd              ??         CDh
        10003e2a 7a              ??         7Ah    z
        10003e2b c3              ??         C3h
        10003e2c 90              ??         90h
        10003e2d cd              ??         CDh
        10003e2e 7b              ??         7Bh    {
        10003e2f c3              ??         C3h
        10003e30 90              ??         90h
        10003e31 cd              ??         CDh
        10003e32 7c              ??         7Ch    |
        10003e33 c3              ??         C3h
        10003e34 90              ??         90h
        10003e35 cd              ??         CDh
        10003e36 7d              ??         7Dh    }
        10003e37 c3              ??         C3h
        10003e38 90              ??         90h
        10003e39 cd              ??         CDh
        10003e3a 7e              ??         7Eh    ~
        10003e3b c3              ??         C3h
        10003e3c 90              ??         90h
        10003e3d cd              ??         CDh
        10003e3e 7f              ??         7Fh    
        10003e3f c3              ??         C3h
        10003e40 90              ??         90h
        10003e41 cd              ??         CDh
        10003e42 80              ??         80h
        10003e43 c3              ??         C3h
        10003e44 90              ??         90h
        10003e45 cd              ??         CDh
        10003e46 81              ??         81h
        10003e47 c3              ??         C3h
        10003e48 90              ??         90h
        10003e49 cd              ??         CDh
        10003e4a 82              ??         82h
        10003e4b c3              ??         C3h
        10003e4c 90              ??         90h
        10003e4d cd              ??         CDh
        10003e4e 83              ??         83h
        10003e4f c3              ??         C3h
        10003e50 90              ??         90h
        10003e51 cd              ??         CDh
        10003e52 84              ??         84h
        10003e53 c3              ??         C3h
        10003e54 90              ??         90h
        10003e55 cd              ??         CDh
        10003e56 85              ??         85h
        10003e57 c3              ??         C3h
        10003e58 90              ??         90h
        10003e59 cd              ??         CDh
        10003e5a 86              ??         86h
        10003e5b c3              ??         C3h
        10003e5c 90              ??         90h
        10003e5d cd              ??         CDh
        10003e5e 87              ??         87h
        10003e5f c3              ??         C3h
        10003e60 90              ??         90h
        10003e61 cd              ??         CDh
        10003e62 88              ??         88h
        10003e63 c3              ??         C3h
        10003e64 90              ??         90h
        10003e65 cd              ??         CDh
        10003e66 89              ??         89h
        10003e67 c3              ??         C3h
        10003e68 90              ??         90h
        10003e69 cd              ??         CDh
        10003e6a 8a              ??         8Ah
        10003e6b c3              ??         C3h
        10003e6c 90              ??         90h
        10003e6d cd              ??         CDh
        10003e6e 8b              ??         8Bh
        10003e6f c3              ??         C3h
        10003e70 90              ??         90h
        10003e71 cd              ??         CDh
        10003e72 8c              ??         8Ch
        10003e73 c3              ??         C3h
        10003e74 90              ??         90h
        10003e75 cd              ??         CDh
        10003e76 8d              ??         8Dh
        10003e77 c3              ??         C3h
        10003e78 90              ??         90h
        10003e79 cd              ??         CDh
        10003e7a 8e              ??         8Eh
        10003e7b c3              ??         C3h
        10003e7c 90              ??         90h
        10003e7d cd              ??         CDh
        10003e7e 8f              ??         8Fh
        10003e7f c3              ??         C3h
        10003e80 90              ??         90h
        10003e81 cd              ??         CDh
        10003e82 90              ??         90h
        10003e83 c3              ??         C3h
        10003e84 90              ??         90h
        10003e85 cd              ??         CDh
        10003e86 91              ??         91h
        10003e87 c3              ??         C3h
        10003e88 90              ??         90h
        10003e89 cd              ??         CDh
        10003e8a 92              ??         92h
        10003e8b c3              ??         C3h
        10003e8c 90              ??         90h
        10003e8d cd              ??         CDh
        10003e8e 93              ??         93h
        10003e8f c3              ??         C3h
        10003e90 90              ??         90h
        10003e91 cd              ??         CDh
        10003e92 94              ??         94h
        10003e93 c3              ??         C3h
        10003e94 90              ??         90h
        10003e95 cd              ??         CDh
        10003e96 95              ??         95h
        10003e97 c3              ??         C3h
        10003e98 90              ??         90h
        10003e99 cd              ??         CDh
        10003e9a 96              ??         96h
        10003e9b c3              ??         C3h
        10003e9c 90              ??         90h
        10003e9d cd              ??         CDh
        10003e9e 97              ??         97h
        10003e9f c3              ??         C3h
        10003ea0 90              ??         90h
        10003ea1 cd              ??         CDh
        10003ea2 98              ??         98h
        10003ea3 c3              ??         C3h
        10003ea4 90              ??         90h
        10003ea5 cd              ??         CDh
        10003ea6 99              ??         99h
        10003ea7 c3              ??         C3h
        10003ea8 90              ??         90h
        10003ea9 cd              ??         CDh
        10003eaa 9a              ??         9Ah
        10003eab c3              ??         C3h
        10003eac 90              ??         90h
        10003ead cd              ??         CDh
        10003eae 9b              ??         9Bh
        10003eaf c3              ??         C3h
        10003eb0 90              ??         90h
        10003eb1 cd              ??         CDh
        10003eb2 9c              ??         9Ch
        10003eb3 c3              ??         C3h
        10003eb4 90              ??         90h
        10003eb5 cd              ??         CDh
        10003eb6 9d              ??         9Dh
        10003eb7 c3              ??         C3h
        10003eb8 90              ??         90h
        10003eb9 cd              ??         CDh
        10003eba 9e              ??         9Eh
        10003ebb c3              ??         C3h
        10003ebc 90              ??         90h
        10003ebd cd              ??         CDh
        10003ebe 9f              ??         9Fh
        10003ebf c3              ??         C3h
        10003ec0 90              ??         90h
        10003ec1 cd              ??         CDh
        10003ec2 a0              ??         A0h
        10003ec3 c3              ??         C3h
        10003ec4 90              ??         90h
        10003ec5 cd              ??         CDh
        10003ec6 a1              ??         A1h
        10003ec7 c3              ??         C3h
        10003ec8 90              ??         90h
        10003ec9 cd              ??         CDh
        10003eca a2              ??         A2h
        10003ecb c3              ??         C3h
        10003ecc 90              ??         90h
        10003ecd cd              ??         CDh
        10003ece a3              ??         A3h
        10003ecf c3              ??         C3h
        10003ed0 90              ??         90h
        10003ed1 cd              ??         CDh
        10003ed2 a4              ??         A4h
        10003ed3 c3              ??         C3h
        10003ed4 90              ??         90h
        10003ed5 cd              ??         CDh
        10003ed6 a5              ??         A5h
        10003ed7 c3              ??         C3h
        10003ed8 90              ??         90h
        10003ed9 cd              ??         CDh
        10003eda a6              ??         A6h
        10003edb c3              ??         C3h
        10003edc 90              ??         90h
        10003edd cd              ??         CDh
        10003ede a7              ??         A7h
        10003edf c3              ??         C3h
        10003ee0 90              ??         90h
        10003ee1 cd              ??         CDh
        10003ee2 a8              ??         A8h
        10003ee3 c3              ??         C3h
        10003ee4 90              ??         90h
        10003ee5 cd              ??         CDh
        10003ee6 a9              ??         A9h
        10003ee7 c3              ??         C3h
        10003ee8 90              ??         90h
        10003ee9 cd              ??         CDh
        10003eea aa              ??         AAh
        10003eeb c3              ??         C3h
        10003eec 90              ??         90h
        10003eed cd              ??         CDh
        10003eee ab              ??         ABh
        10003eef c3              ??         C3h
        10003ef0 90              ??         90h
        10003ef1 cd              ??         CDh
        10003ef2 ac              ??         ACh
        10003ef3 c3              ??         C3h
        10003ef4 90              ??         90h
        10003ef5 cd              ??         CDh
        10003ef6 ad              ??         ADh
        10003ef7 c3              ??         C3h
        10003ef8 90              ??         90h
        10003ef9 cd              ??         CDh
        10003efa ae              ??         AEh
        10003efb c3              ??         C3h
        10003efc 90              ??         90h
        10003efd cd              ??         CDh
        10003efe af              ??         AFh
        10003eff c3              ??         C3h
        10003f00 90              ??         90h
        10003f01 cd              ??         CDh
        10003f02 b0              ??         B0h
        10003f03 c3              ??         C3h
        10003f04 90              ??         90h
        10003f05 cd              ??         CDh
        10003f06 b1              ??         B1h
        10003f07 c3              ??         C3h
        10003f08 90              ??         90h
        10003f09 cd              ??         CDh
        10003f0a b2              ??         B2h
        10003f0b c3              ??         C3h
        10003f0c 90              ??         90h
        10003f0d cd              ??         CDh
        10003f0e b3              ??         B3h
        10003f0f c3              ??         C3h
        10003f10 90              ??         90h
        10003f11 cd              ??         CDh
        10003f12 b4              ??         B4h
        10003f13 c3              ??         C3h
        10003f14 90              ??         90h
        10003f15 cd              ??         CDh
        10003f16 b5              ??         B5h
        10003f17 c3              ??         C3h
        10003f18 90              ??         90h
        10003f19 cd              ??         CDh
        10003f1a b6              ??         B6h
        10003f1b c3              ??         C3h
        10003f1c 90              ??         90h
        10003f1d cd              ??         CDh
        10003f1e b7              ??         B7h
        10003f1f c3              ??         C3h
        10003f20 90              ??         90h
        10003f21 cd              ??         CDh
        10003f22 b8              ??         B8h
        10003f23 c3              ??         C3h
        10003f24 90              ??         90h
        10003f25 cd              ??         CDh
        10003f26 b9              ??         B9h
        10003f27 c3              ??         C3h
        10003f28 90              ??         90h
        10003f29 cd              ??         CDh
        10003f2a ba              ??         BAh
        10003f2b c3              ??         C3h
        10003f2c 90              ??         90h
        10003f2d cd              ??         CDh
        10003f2e bb              ??         BBh
        10003f2f c3              ??         C3h
        10003f30 90              ??         90h
        10003f31 cd              ??         CDh
        10003f32 bc              ??         BCh
        10003f33 c3              ??         C3h
        10003f34 90              ??         90h
        10003f35 cd              ??         CDh
        10003f36 bd              ??         BDh
        10003f37 c3              ??         C3h
        10003f38 90              ??         90h
        10003f39 cd              ??         CDh
        10003f3a be              ??         BEh
        10003f3b c3              ??         C3h
        10003f3c 90              ??         90h
        10003f3d cd              ??         CDh
        10003f3e bf              ??         BFh
        10003f3f c3              ??         C3h
        10003f40 90              ??         90h
        10003f41 cd              ??         CDh
        10003f42 c0              ??         C0h
        10003f43 c3              ??         C3h
        10003f44 90              ??         90h
        10003f45 cd              ??         CDh
        10003f46 c1              ??         C1h
        10003f47 c3              ??         C3h
        10003f48 90              ??         90h
        10003f49 cd              ??         CDh
        10003f4a c2              ??         C2h
        10003f4b c3              ??         C3h
        10003f4c 90              ??         90h
        10003f4d cd              ??         CDh
        10003f4e c3              ??         C3h
        10003f4f c3              ??         C3h
        10003f50 90              ??         90h
        10003f51 cd              ??         CDh
        10003f52 c4              ??         C4h
        10003f53 c3              ??         C3h
        10003f54 90              ??         90h
        10003f55 cd              ??         CDh
        10003f56 c5              ??         C5h
        10003f57 c3              ??         C3h
        10003f58 90              ??         90h
        10003f59 cd              ??         CDh
        10003f5a c6              ??         C6h
        10003f5b c3              ??         C3h
        10003f5c 90              ??         90h
        10003f5d cd              ??         CDh
        10003f5e c7              ??         C7h
        10003f5f c3              ??         C3h
        10003f60 90              ??         90h
        10003f61 cd              ??         CDh
        10003f62 c8              ??         C8h
        10003f63 c3              ??         C3h
        10003f64 90              ??         90h
        10003f65 cd              ??         CDh
        10003f66 c9              ??         C9h
        10003f67 c3              ??         C3h
        10003f68 90              ??         90h
        10003f69 cd              ??         CDh
        10003f6a ca              ??         CAh
        10003f6b c3              ??         C3h
        10003f6c 90              ??         90h
        10003f6d cd              ??         CDh
        10003f6e cb              ??         CBh
        10003f6f c3              ??         C3h
        10003f70 90              ??         90h
        10003f71 cd              ??         CDh
        10003f72 cc              ??         CCh
        10003f73 c3              ??         C3h
        10003f74 90              ??         90h
        10003f75 cd              ??         CDh
        10003f76 cd              ??         CDh
        10003f77 c3              ??         C3h
        10003f78 90              ??         90h
        10003f79 cd              ??         CDh
        10003f7a ce              ??         CEh
        10003f7b c3              ??         C3h
        10003f7c 90              ??         90h
        10003f7d cd              ??         CDh
        10003f7e cf              ??         CFh
        10003f7f c3              ??         C3h
        10003f80 90              ??         90h
        10003f81 cd              ??         CDh
        10003f82 d0              ??         D0h
        10003f83 c3              ??         C3h
        10003f84 90              ??         90h
        10003f85 cd              ??         CDh
        10003f86 d1              ??         D1h
        10003f87 c3              ??         C3h
        10003f88 90              ??         90h
        10003f89 cd              ??         CDh
        10003f8a d2              ??         D2h
        10003f8b c3              ??         C3h
        10003f8c 90              ??         90h
        10003f8d cd              ??         CDh
        10003f8e d3              ??         D3h
        10003f8f c3              ??         C3h
        10003f90 90              ??         90h
        10003f91 cd              ??         CDh
        10003f92 d4              ??         D4h
        10003f93 c3              ??         C3h
        10003f94 90              ??         90h
        10003f95 cd              ??         CDh
        10003f96 d5              ??         D5h
        10003f97 c3              ??         C3h
        10003f98 90              ??         90h
        10003f99 cd              ??         CDh
        10003f9a d6              ??         D6h
        10003f9b c3              ??         C3h
        10003f9c 90              ??         90h
        10003f9d cd              ??         CDh
        10003f9e d7              ??         D7h
        10003f9f c3              ??         C3h
        10003fa0 90              ??         90h
        10003fa1 cd              ??         CDh
        10003fa2 d8              ??         D8h
        10003fa3 c3              ??         C3h
        10003fa4 90              ??         90h
        10003fa5 cd              ??         CDh
        10003fa6 d9              ??         D9h
        10003fa7 c3              ??         C3h
        10003fa8 90              ??         90h
        10003fa9 cd              ??         CDh
        10003faa da              ??         DAh
        10003fab c3              ??         C3h
        10003fac 90              ??         90h
        10003fad cd              ??         CDh
        10003fae db              ??         DBh
        10003faf c3              ??         C3h
        10003fb0 90              ??         90h
        10003fb1 cd              ??         CDh
        10003fb2 dc              ??         DCh
        10003fb3 c3              ??         C3h
        10003fb4 90              ??         90h
        10003fb5 cd              ??         CDh
        10003fb6 dd              ??         DDh
        10003fb7 c3              ??         C3h
        10003fb8 90              ??         90h
        10003fb9 cd              ??         CDh
        10003fba de              ??         DEh
        10003fbb c3              ??         C3h
        10003fbc 90              ??         90h
        10003fbd cd              ??         CDh
        10003fbe df              ??         DFh
        10003fbf c3              ??         C3h
        10003fc0 90              ??         90h
        10003fc1 cd              ??         CDh
        10003fc2 e0              ??         E0h
        10003fc3 c3              ??         C3h
        10003fc4 90              ??         90h
        10003fc5 cd              ??         CDh
        10003fc6 e1              ??         E1h
        10003fc7 c3              ??         C3h
        10003fc8 90              ??         90h
        10003fc9 cd              ??         CDh
        10003fca e2              ??         E2h
        10003fcb c3              ??         C3h
        10003fcc 90              ??         90h
        10003fcd cd              ??         CDh
        10003fce e3              ??         E3h
        10003fcf c3              ??         C3h
        10003fd0 90              ??         90h
        10003fd1 cd              ??         CDh
        10003fd2 e4              ??         E4h
        10003fd3 c3              ??         C3h
        10003fd4 90              ??         90h
        10003fd5 cd              ??         CDh
        10003fd6 e5              ??         E5h
        10003fd7 c3              ??         C3h
        10003fd8 90              ??         90h
        10003fd9 cd              ??         CDh
        10003fda e6              ??         E6h
        10003fdb c3              ??         C3h
        10003fdc 90              ??         90h
        10003fdd cd              ??         CDh
        10003fde e7              ??         E7h
        10003fdf c3              ??         C3h
        10003fe0 90              ??         90h
        10003fe1 cd              ??         CDh
        10003fe2 e8              ??         E8h
        10003fe3 c3              ??         C3h
        10003fe4 90              ??         90h
        10003fe5 cd              ??         CDh
        10003fe6 e9              ??         E9h
        10003fe7 c3              ??         C3h
        10003fe8 90              ??         90h
        10003fe9 cd              ??         CDh
        10003fea ea              ??         EAh
        10003feb c3              ??         C3h
        10003fec 90              ??         90h
        10003fed cd              ??         CDh
        10003fee eb              ??         EBh
        10003fef c3              ??         C3h
        10003ff0 90              ??         90h
        10003ff1 cd              ??         CDh
        10003ff2 ec              ??         ECh
        10003ff3 c3              ??         C3h
        10003ff4 90              ??         90h
        10003ff5 cd              ??         CDh
        10003ff6 ed              ??         EDh
        10003ff7 c3              ??         C3h
        10003ff8 90              ??         90h
        10003ff9 cd              ??         CDh
        10003ffa ee              ??         EEh
        10003ffb c3              ??         C3h
        10003ffc 90              ??         90h
        10003ffd cd              ??         CDh
        10003ffe ef              ??         EFh
        10003fff c3              ??         C3h
        10004000 90              ??         90h
        10004001 cd              ??         CDh
        10004002 f0              ??         F0h
        10004003 c3              ??         C3h
        10004004 90              ??         90h
        10004005 cd              ??         CDh
        10004006 f1              ??         F1h
        10004007 c3              ??         C3h
        10004008 90              ??         90h
        10004009 cd              ??         CDh
        1000400a f2              ??         F2h
        1000400b c3              ??         C3h
        1000400c 90              ??         90h
        1000400d cd              ??         CDh
        1000400e f3              ??         F3h
        1000400f c3              ??         C3h
        10004010 90              ??         90h
        10004011 cd              ??         CDh
        10004012 f4              ??         F4h
        10004013 c3              ??         C3h
        10004014 90              ??         90h
        10004015 cd              ??         CDh
        10004016 f5              ??         F5h
        10004017 c3              ??         C3h
        10004018 90              ??         90h
        10004019 cd              ??         CDh
        1000401a f6              ??         F6h
        1000401b c3              ??         C3h
        1000401c 90              ??         90h
        1000401d cd              ??         CDh
        1000401e f7              ??         F7h
        1000401f c3              ??         C3h
        10004020 90              ??         90h
        10004021 cd              ??         CDh
        10004022 f8              ??         F8h
        10004023 c3              ??         C3h
        10004024 90              ??         90h
        10004025 cd              ??         CDh
        10004026 f9              ??         F9h
        10004027 c3              ??         C3h
        10004028 90              ??         90h
        10004029 cd              ??         CDh
        1000402a fa              ??         FAh
        1000402b c3              ??         C3h
        1000402c 90              ??         90h
        1000402d cd              ??         CDh
        1000402e fb              ??         FBh
        1000402f c3              ??         C3h
        10004030 90              ??         90h
        10004031 cd              ??         CDh
        10004032 fc              ??         FCh
        10004033 c3              ??         C3h
        10004034 90              ??         90h
        10004035 cd              ??         CDh
        10004036 fd              ??         FDh
        10004037 c3              ??         C3h
        10004038 90              ??         90h
        10004039 cd              ??         CDh
        1000403a fe              ??         FEh
        1000403b c3              ??         C3h
        1000403c 90              ??         90h
        1000403d cd              ??         CDh
        1000403e ff              ??         FFh
        1000403f c3              ??         C3h
        10004040 51              ??         51h    Q
        10004041 52              ??         52h    R
        10004042 55              ??         55h    U
        10004043 53              ??         53h    S
        10004044 56              ??         56h    V
        10004045 57              ??         57h    W
        10004046 41              ??         41h    A
        10004047 50              ??         50h    P
        10004048 41              ??         41h    A
        10004049 51              ??         51h    Q
        1000404a 41              ??         41h    A
        1000404b 52              ??         52h    R
        1000404c 41              ??         41h    A
        1000404d 53              ??         53h    S
        1000404e 41              ??         41h    A
        1000404f 54              ??         54h    T
        10004050 41              ??         41h    A
        10004051 55              ??         55h    U
        10004052 41              ??         41h    A
        10004053 56              ??         56h    V
        10004054 41              ??         41h    A
        10004055 57              ??         57h    W
        10004056 48              ??         48h    H
        10004057 89              ??         89h
        10004058 cb              ??         CBh
        10004059 8c              ??         8Ch
        1000405a 8b              ??         8Bh
        1000405b f8              ??         F8h
        1000405c 07              ??         07h
        1000405d 00              ??         00h
        1000405e 00              ??         00h
        1000405f 8c              ??         8Ch
        10004060 9b              ??         9Bh
        10004061 30              ??         30h    0
        10004062 03              ??         03h
        10004063 00              ??         00h
        10004064 00              ??         00h
        10004065 8c              ??         8Ch
        10004066 83              ??         83h
        10004067 38              ??         38h    8
        10004068 03              ??         03h
        10004069 00              ??         00h
        1000406a 00              ??         00h
        1000406b 8c              ??         8Ch
        1000406c a3              ??         A3h
        1000406d 40              ??         40h    @
        1000406e 03              ??         03h
        1000406f 00              ??         00h
        10004070 00              ??         00h
        10004071 8c              ??         8Ch
        10004072 ab              ??         ABh
        10004073 48              ??         48h    H
        10004074 03              ??         03h
        10004075 00              ??         00h
        10004076 00              ??         00h
        10004077 48              ??         48h    H
        10004078 89              ??         89h
        10004079 a3              ??         A3h
        1000407a 20              ??         20h     
        1000407b 01              ??         01h
        1000407c 00              ??         00h
        1000407d 00              ??         00h
        1000407e 8c              ??         8Ch
        1000407f 93              ??         93h
        10004080 28              ??         28h    (
        10004081 01              ??         01h
        10004082 00              ??         00h
        10004083 00              ??         00h
        10004084 0f              ??         0Fh
        10004085 20              ??         20h     
        10004086 c0              ??         C0h
        10004087 48              ??         48h    H
        10004088 89              ??         89h
        10004089 83              ??         83h
        1000408a e0              ??         E0h
        1000408b 00              ??         00h
        1000408c 00              ??         00h
        1000408d 00              ??         00h
        1000408e 0f              ??         0Fh
        1000408f 20              ??         20h     
        10004090 d8              ??         D8h
        10004091 48              ??         48h    H
        10004092 89              ??         89h
        10004093 83              ??         83h
        10004094 e8              ??         E8h
        10004095 00              ??         00h
        10004096 00              ??         00h
        10004097 00              ??         00h
        10004098 0f              ??         0Fh
        10004099 20              ??         20h     
        1000409a e0              ??         E0h
        1000409b 48              ??         48h    H
        1000409c 89              ??         89h
        1000409d 83              ??         83h
        1000409e f0              ??         F0h
        1000409f 00              ??         00h
        100040a0 00              ??         00h
        100040a1 00              ??         00h
        100040a2 0f              ??         0Fh
        100040a3 01              ??         01h
        100040a4 8b              ??         8Bh
        100040a5 60              ??         60h    `
        100040a6 03              ??         03h
        100040a7 00              ??         00h
        100040a8 00              ??         00h
        100040a9 0f              ??         0Fh
        100040aa 01              ??         01h
        100040ab 83              ??         83h
        100040ac 70              ??         70h    p
        100040ad 03              ??         03h
        100040ae 00              ??         00h
        100040af 00              ??         00h
        100040b0 0f              ??         0Fh
        100040b1 00              ??         00h
        100040b2 8b              ??         8Bh
        100040b3 50              ??         50h    P
        100040b4 03              ??         03h
        100040b5 00              ??         00h
        100040b6 00              ??         00h
        100040b7 0f              ??         0Fh
        100040b8 00              ??         00h
        100040b9 83              ??         83h
        100040ba 58              ??         58h    X
        100040bb 03              ??         03h
        100040bc 00              ??         00h
        100040bd 00              ??         00h
        100040be 0f              ??         0Fh
        100040bf 20              ??         20h     
        100040c0 e2              ??         E2h
        100040c1 48              ??         48h    H
        100040c2 89              ??         89h
        100040c3 d1              ??         D1h
        100040c4 48              ??         48h    H
        100040c5 81              ??         81h
        100040c6 ca              ??         CAh
        100040c7 80              ??         80h
        100040c8 00              ??         00h
        100040c9 00              ??         00h
        100040ca 00              ??         00h
        100040cb 48              ??         48h    H
        100040cc 81              ??         81h
        100040cd e1              ??         E1h
        100040ce 7f              ??         7Fh    
        100040cf ff              ??         FFh
        100040d0 ff              ??         FFh
        100040d1 ff              ??         FFh
        100040d2 0f              ??         0Fh
        100040d3 22              ??         22h    "
        100040d4 e1              ??         E1h
        100040d5 48              ??         48h    H
        100040d6 8b              ??         8Bh
        100040d7 83              ??         83h
        100040d8 10              ??         10h
        100040d9 08              ??         08h
        100040da 00              ??         00h
        100040db 00              ??         00h
        100040dc 0f              ??         0Fh
        100040dd 22              ??         22h    "
        100040de d8              ??         D8h
        100040df 0f              ??         0Fh
        100040e0 22              ??         22h    "
        100040e1 e2              ??         E2h
        100040e2 0f              ??         0Fh
        100040e3 01              ??         01h
        100040e4 9b              ??         9Bh
        100040e5 a0              ??         A0h
        100040e6 03              ??         03h
        100040e7 00              ??         00h
        100040e8 00              ??         00h
        100040e9 0f              ??         0Fh
        100040ea 01              ??         01h
        100040eb 93              ??         93h
        100040ec b0              ??         B0h
        100040ed 03              ??         03h
        100040ee 00              ??         00h
        100040ef 00              ??         00h
        100040f0 66              ??         66h    f
        100040f1 31              ??         31h    1
        100040f2 c0              ??         C0h
        100040f3 0f              ??         0Fh
        100040f4 00              ??         00h
        100040f5 d0              ??         D0h
        100040f6 66              ??         66h    f
        100040f7 8b              ??         8Bh
        100040f8 83              ??         83h
        100040f9 90              ??         90h
        100040fa 03              ??         03h
        100040fb 00              ??         00h
        100040fc 00              ??         00h
        100040fd 48              ??         48h    H
        100040fe 89              ??         89h
        100040ff c1              ??         C1h
        10004100 48              ??         48h    H
        10004101 81              ??         81h
        10004102 e1              ??         E1h
        10004103 f8              ??         F8h
        10004104 ff              ??         FFh
        10004105 00              ??         00h
        10004106 00              ??         00h
        10004107 48              ??         48h    H
        10004108 03              ??         03h
        10004109 8b              ??         8Bh
        1000410a b2              ??         B2h
        1000410b 03              ??         03h
        1000410c 00              ??         00h
        1000410d 00              ??         00h
        1000410e 81              ??         81h
        1000410f 61              ??         61h    a
        10004110 04              ??         04h
        10004111 ff              ??         FFh
        10004112 fd              ??         FDh
        10004113 ff              ??         FFh
        10004114 ff              ??         FFh
        10004115 0f              ??         0Fh
        10004116 00              ??         00h
        10004117 d8              ??         D8h
        10004118 8e              ??         8Eh
        10004119 93              ??         93h
        1000411a 88              ??         88h
        1000411b 03              ??         03h
        1000411c 00              ??         00h
        1000411d 00              ??         00h
        1000411e 48              ??         48h    H
        1000411f 8b              ??         8Bh
        10004120 a3              ??         A3h
        10004121 98              ??         98h
        10004122 03              ??         03h
        10004123 00              ??         00h
        10004124 00              ??         00h
        10004125 48              ??         48h    H
        10004126 0f              ??         0Fh
        10004127 b7              ??         B7h
        10004128 83              ??         83h
        10004129 08              ??         08h
        1000412a 08              ??         08h
        1000412b 00              ??         00h
        1000412c 00              ??         00h
        1000412d 50              ??         50h    P
        1000412e 48              ??         48h    H
        1000412f 8b              ??         8Bh
        10004130 83              ??         83h
        10004131 00              ??         00h
        10004132 08              ??         08h
        10004133 00              ??         00h
        10004134 00              ??         00h
        10004135 50              ??         50h    P
        10004136 48              ??         48h    H
        10004137 cb              ??         CBh
        10004138 66              ??         66h    f
        10004139 8b              ??         8Bh
        1000413a 83              ??         83h
        1000413b 88              ??         88h
        1000413c 03              ??         03h
        1000413d 00              ??         00h
        1000413e 00              ??         00h
        1000413f 8e              ??         8Eh
        10004140 d8              ??         D8h
        10004141 8e              ??         8Eh
        10004142 c0              ??         C0h
        10004143 8e              ??         8Eh
        10004144 d0              ??         D0h
        10004145 48              ??         48h    H
        10004146 8b              ??         8Bh
        10004147 83              ??         83h
        10004148 d0              ??         D0h
        10004149 07              ??         07h
        1000414a 00              ??         00h
        1000414b 00              ??         00h
        1000414c 48              ??         48h    H
        1000414d a9              ??         A9h
        1000414e ff              ??         FFh
        1000414f 00              ??         00h
        10004150 00              ??         00h
        10004151 00              ??         00h
        10004152 74              ??         74h    t
        10004153 08              ??         08h
        10004154 25              ??         25h    %
        10004155 ff              ??         FFh
        10004156 df              ??         DFh
        10004157 ff              ??         FFh
        10004158 ff              ??         FFh
        10004159 0f              ??         0Fh
        1000415a 23              ??         23h    #
        1000415b f8              ??         F8h
        1000415c 48              ??         48h    H
        1000415d 89              ??         89h
        1000415e d9              ??         D9h
        1000415f c3              ??         C3h
        10004160 48              ??         48h    H
        10004161 89              ??         89h
        10004162 cb              ??         CBh
        10004163 48              ??         48h    H
        10004164 89              ??         89h
        10004165 a3              ??         A3h
        10004166 98              ??         98h
        10004167 03              ??         03h
        10004168 00              ??         00h
        10004169 00              ??         00h
        1000416a 0f              ??         0Fh
        1000416b 21              ??         21h    !
        1000416c f8              ??         F8h
        1000416d 48              ??         48h    H
        1000416e 89              ??         89h
        1000416f 83              ??         83h
        10004170 d0              ??         D0h
        10004171 07              ??         07h
        10004172 00              ??         00h
        10004173 00              ??         00h
        10004174 48              ??         48h    H
        10004175 a9              ??         A9h
        10004176 ff              ??         FFh
        10004177 00              ??         00h
        10004178 00              ??         00h
        10004179 00              ??         00h
        1000417a 74              ??         74h    t
        1000417b 06              ??         06h
        1000417c 48              ??         48h    H
        1000417d 31              ??         31h    1
        1000417e c0              ??         C0h
        1000417f 0f              ??         0Fh
        10004180 23              ??         23h    #
        10004181 f8              ??         F8h
        10004182 48              ??         48h    H
        10004183 8b              ??         8Bh
        10004184 83              ??         83h
        10004185 f0              ??         F0h
        10004186 00              ??         00h
        10004187 00              ??         00h
        10004188 00              ??         00h
        10004189 48              ??         48h    H
        1000418a 89              ??         89h
        1000418b c1              ??         C1h
        1000418c 48              ??         48h    H
        1000418d 25              ??         25h    %
        1000418e 7f              ??         7Fh    
        1000418f ff              ??         FFh
        10004190 ff              ??         FFh
        10004191 ff              ??         FFh
        10004192 0f              ??         0Fh
        10004193 22              ??         22h    "
        10004194 e0              ??         E0h
        10004195 48              ??         48h    H
        10004196 8b              ??         8Bh
        10004197 83              ??         83h
        10004198 e8              ??         E8h
        10004199 00              ??         00h
        1000419a 00              ??         00h
        1000419b 00              ??         00h
        1000419c 0f              ??         0Fh
        1000419d 22              ??         22h    "
        1000419e d8              ??         D8h
        1000419f 0f              ??         0Fh
        100041a0 22              ??         22h    "
        100041a1 e1              ??         E1h
        100041a2 0f              ??         0Fh
        100041a3 01              ??         01h
        100041a4 9b              ??         9Bh
        100041a5 60              ??         60h    `
        100041a6 03              ??         03h
        100041a7 00              ??         00h
        100041a8 00              ??         00h
        100041a9 0f              ??         0Fh
        100041aa 01              ??         01h
        100041ab 93              ??         93h
        100041ac 70              ??         70h    p
        100041ad 03              ??         03h
        100041ae 00              ??         00h
        100041af 00              ??         00h
        100041b0 66              ??         66h    f
        100041b1 8b              ??         8Bh
        100041b2 83              ??         83h
        100041b3 50              ??         50h    P
        100041b4 03              ??         03h
        100041b5 00              ??         00h
        100041b6 00              ??         00h
        100041b7 48              ??         48h    H
        100041b8 89              ??         89h
        100041b9 c1              ??         C1h
        100041ba 48              ??         48h    H
        100041bb 81              ??         81h
        100041bc e1              ??         E1h
        100041bd f8              ??         F8h
        100041be ff              ??         FFh
        100041bf 00              ??         00h
        100041c0 00              ??         00h
        100041c1 48              ??         48h    H
        100041c2 03              ??         03h
        100041c3 8b              ??         8Bh
        100041c4 72              ??         72h    r
        100041c5 03              ??         03h
        100041c6 00              ??         00h
        100041c7 00              ??         00h
        100041c8 81              ??         81h
        100041c9 61              ??         61h    a
        100041ca 04              ??         04h
        100041cb ff              ??         FFh
        100041cc fd              ??         FDh
        100041cd ff              ??         FFh
        100041ce ff              ??         FFh
        100041cf 0f              ??         0Fh
        100041d0 00              ??         00h
        100041d1 d8              ??         D8h
        100041d2 48              ??         48h    H
        100041d3 8b              ??         8Bh
        100041d4 a3              ??         A3h
        100041d5 20              ??         20h     
        100041d6 01              ??         01h
        100041d7 00              ??         00h
        100041d8 00              ??         00h
        100041d9 8e              ??         8Eh
        100041da 93              ??         93h
        100041db 28              ??         28h    (
        100041dc 01              ??         01h
        100041dd 00              ??         00h
        100041de 00              ??         00h
        100041df 48              ??         48h    H
        100041e0 0f              ??         0Fh
        100041e1 b7              ??         B7h
        100041e2 83              ??         83h
        100041e3 f8              ??         F8h
        100041e4 07              ??         07h
        100041e5 00              ??         00h
        100041e6 00              ??         00h
        100041e7 50              ??         50h    P
        100041e8 48              ??         48h    H
        100041e9 8b              ??         8Bh
        100041ea 83              ??         83h
        100041eb f0              ??         F0h
        100041ec 07              ??         07h
        100041ed 00              ??         00h
        100041ee 00              ??         00h
        100041ef 50              ??         50h    P
        100041f0 48              ??         48h    H
        100041f1 cb              ??         CBh
        100041f2 0f              ??         0Fh
        100041f3 00              ??         00h
        100041f4 93              ??         93h
        100041f5 58              ??         58h    X
        100041f6 03              ??         03h
        100041f7 00              ??         00h
        100041f8 00              ??         00h
        100041f9 8e              ??         8Eh
        100041fa 9b              ??         9Bh
        100041fb 30              ??         30h    0
        100041fc 03              ??         03h
        100041fd 00              ??         00h
        100041fe 00              ??         00h
        100041ff 8e              ??         8Eh
        10004200 83              ??         83h
        10004201 38              ??         38h    8
        10004202 03              ??         03h
        10004203 00              ??         00h
        10004204 00              ??         00h
        10004205 8e              ??         8Eh
        10004206 a3              ??         A3h
        10004207 40              ??         40h    @
        10004208 03              ??         03h
        10004209 00              ??         00h
        1000420a 00              ??         00h
        1000420b 8e              ??         8Eh
        1000420c ab              ??         ABh
        1000420d 48              ??         48h    H
        1000420e 03              ??         03h
        1000420f 00              ??         00h
        10004210 00              ??         00h
        10004211 8e              ??         8Eh
        10004212 93              ??         93h
        10004213 28              ??         28h    (
        10004214 01              ??         01h
        10004215 00              ??         00h
        10004216 00              ??         00h
        10004217 48              ??         48h    H
        10004218 8b              ??         8Bh
        10004219 83              ??         83h
        1000421a e0              ??         E0h
        1000421b 00              ??         00h
        1000421c 00              ??         00h
        1000421d 00              ??         00h
        1000421e 0f              ??         0Fh
        1000421f 22              ??         22h    "
        10004220 c0              ??         C0h
        10004221 41              ??         41h    A
        10004222 5f              ??         5Fh    _
        10004223 41              ??         41h    A
        10004224 5e              ??         5Eh    ^
        10004225 41              ??         41h    A
        10004226 5d              ??         5Dh    ]
        10004227 41              ??         41h    A
        10004228 5c              ??         5Ch    \
        10004229 41              ??         41h    A
        1000422a 5b              ??         5Bh    [
        1000422b 41              ??         41h    A
        1000422c 5a              ??         5Ah    Z
        1000422d 41              ??         41h    A
        1000422e 59              ??         59h    Y
        1000422f 41              ??         41h    A
        10004230 58              ??         58h    X
        10004231 5f              ??         5Fh    _
        10004232 5e              ??         5Eh    ^
        10004233 5b              ??         5Bh    [
        10004234 5d              ??         5Dh    ]
        10004235 5a              ??         5Ah    Z
        10004236 59              ??         59h    Y
        10004237 c3              ??         C3h
        10004238 48              ??         48h    H
        10004239 89              ??         89h
        1000423a cb              ??         CBh
        1000423b 48              ??         48h    H
        1000423c 89              ??         89h
        1000423d d4              ??         D4h
        1000423e e9              ??         E9h
        1000423f 17              ??         17h
        10004240 e9              ??         E9h
        10004241 ff              ??         FFh
        10004242 ff              ??         FFh
        10004243 66              ??         66h    f
        10004244 2e              ??         2Eh    .
        10004245 0f              ??         0Fh
        10004246 1f              ??         1Fh
        10004247 84              ??         84h
        10004248 00              ??         00h
        10004249 00              ??         00h
        1000424a 00              ??         00h
        1000424b 00              ??         00h
        1000424c 00              ??         00h
        1000424d 0f              ??         0Fh
        1000424e 1f              ??         1Fh
        1000424f 00              ??         00h
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             undefined __fastcall FUN_10004250(undefined8 param_1, un
             undefined         AL:1           <RETURN>
             undefined8        XMM0_Qa:8      param_1
             undefined8        XMM1_Qa:8      param_2
             undefined8        XMM2_Qa:8      param_3
             undefined8        XMM3_Qa:8      param_4
             longlong          RCX:8          param_5
                             FUN_10004250                                    XREF[2]:     FUN_100042b0:100042cf(c), 
                                                                                          FUN_100042f0:1000430f(c)  
        10004250 44 8b 41 20     MOV        R8D,dword ptr [param_5 + 0x20]
        10004254 48 8d 81        LEA        RAX,[param_5 + 0x440]
                 40 04 00 00
        1000425b 45 85 c0        TEST       R8D,R8D
        1000425e 74 14           JZ         LAB_10004274
        10004260 0f ae 00        FXSAVE     [RAX]
        10004263 8b 51 20        MOV        EDX,dword ptr [param_5 + 0x20]
        10004266 48 8d 81        LEA        RAX,[param_5 + 0x130]
                 30 01 00 00
        1000426d 85 d2           TEST       EDX,EDX
        1000426f 75 13           JNZ        LAB_10004284
                             LAB_10004271                                    XREF[1]:     10004282(j)  
        10004271 dd 20           FRSTOR     [RAX]
        10004273 c3              RET
                             LAB_10004274                                    XREF[1]:     1000425e(j)  
        10004274 dd 30           FNSAVE     [RAX]
        10004276 8b 51 20        MOV        EDX,dword ptr [param_5 + 0x20]
        10004279 48 8d 81        LEA        RAX,[param_5 + 0x130]
                 30 01 00 00
        10004280 85 d2           TEST       EDX,EDX
        10004282 74 ed           JZ         LAB_10004271
                             LAB_10004284                                    XREF[1]:     1000426f(j)  
        10004284 0f ae 08        FXRSTOR    [RAX]
        10004287 c3              RET
        10004288 0f              ??         0Fh
        10004289 1f              ??         1Fh
        1000428a 84              ??         84h
        1000428b 00              ??         00h
        1000428c 00              ??         00h
        1000428d 00              ??         00h
        1000428e 00              ??         00h
        1000428f 00              ??         00h
        10004290 0f              ??         0Fh
        10004291 20              ??         20h     
        10004292 c0              ??         C0h
        10004293 a8              ??         A8h
        10004294 0c              ??         0Ch
        10004295 75              ??         75h    u
        10004296 09              ??         09h
        10004297 eb              ??         EBh
        10004298 b7              ??         B7h
        10004299 0f              ??         0Fh
        1000429a 1f              ??         1Fh
        1000429b 80              ??         80h
        1000429c 00              ??         00h
        1000429d 00              ??         00h
        1000429e 00              ??         00h
        1000429f 00              ??         00h
        100042a0 c3              ??         C3h
        100042a1 0f              ??         0Fh
        100042a2 1f              ??         1Fh
        100042a3 44              ??         44h    D
        100042a4 00              ??         00h
        100042a5 00              ??         00h
        100042a6 66              ??         66h    f
        100042a7 2e              ??         2Eh    .
        100042a8 0f              ??         0Fh
        100042a9 1f              ??         1Fh
        100042aa 84              ??         84h
        100042ab 00              ??         00h
        100042ac 00              ??         00h
        100042ad 00              ??         00h
        100042ae 00              ??         00h
        100042af 00              ??         00h
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             undefined __fastcall FUN_100042b0(undefined8 param_1, un
             undefined         AL:1           <RETURN>
             undefined8        XMM0_Qa:8      param_1
             undefined8        XMM1_Qa:8      param_2
             undefined8        XMM2_Qa:8      param_3
             undefined8        XMM3_Qa:8      param_4
             longlong          RCX:8          param_5
             undefined8        RDX:8          param_6
                             FUN_100042b0                                    XREF[16]:    10004533(c), 10004583(c), 
                                                                                          100045d3(c), 10004623(c), 
                                                                                          10004673(c), 100046c3(c), 
                                                                                          10004713(c), 10004763(c), 
                                                                                          100047b3(c), 10004803(c), 
                                                                                          10004853(c), 100048a3(c), 
                                                                                          100048f3(c), 10004943(c), 
                                                                                          10004993(c), 100049e3(c)  
        100042b0 48 83 ec 28     SUB        RSP,0x28
        100042b4 49 89 c9        MOV        R9,param_5
        100042b7 48 89 91        MOV        qword ptr [param_5 + 0x430],param_6
                 30 04 00 00
        100042be c7 81 28        MOV        dword ptr [param_5 + 0x428],0x2
                 04 00 00 
                 02 00 00 00
        100042c8 0f 20 c0        MOV        RAX,CR0
        100042cb a8 0c           TEST       AL,0xc
        100042cd 75 05           JNZ        LAB_100042d4
        100042cf e8 7c ff        CALL       FUN_10004250                                     undefined FUN_10004250(undefined
                 ff ff
                             LAB_100042d4                                    XREF[1]:     100042cd(j)  
        100042d4 49 8b 81        MOV        RAX,qword ptr [R9 + 0x98]
                 98 00 00 00
        100042db 4c 89 c9        MOV        param_5,R9
        100042de 48 83 c4 28     ADD        RSP,0x28
        100042e2 48 ff e0        JMP        RAX
        100042e5 90              align      align(1)
        100042e6 66              ??         66h    f
        100042e7 2e              ??         2Eh    .
        100042e8 0f              ??         0Fh
        100042e9 1f              ??         1Fh
        100042ea 84              ??         84h
        100042eb 00              ??         00h
        100042ec 00              ??         00h
        100042ed 00              ??         00h
        100042ee 00              ??         00h
        100042ef 00              ??         00h
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             undefined __fastcall FUN_100042f0(undefined8 param_1, un
             undefined         AL:1           <RETURN>
             undefined8        XMM0_Qa:8      param_1
             undefined8        XMM1_Qa:8      param_2
             undefined8        XMM2_Qa:8      param_3
             undefined8        XMM3_Qa:8      param_4
             longlong          RCX:8          param_5
             undefined8        RDX:8          param_6
                             FUN_100042f0                                    XREF[16]:    1000453e(c), 1000458e(c), 
                                                                                          100045de(c), 1000462e(c), 
                                                                                          1000467e(c), 100046ce(c), 
                                                                                          1000471e(c), 1000476e(c), 
                                                                                          100047be(c), 1000480e(c), 
                                                                                          1000485e(c), 100048ae(c), 
                                                                                          100048fe(c), 1000494e(c), 
                                                                                          1000499e(c), 100049ee(c)  
        100042f0 48 83 ec 28     SUB        RSP,0x28
        100042f4 49 89 c9        MOV        R9,param_5
        100042f7 48 89 91        MOV        qword ptr [param_5 + 0x430],param_6
                 30 04 00 00
        100042fe c7 81 28        MOV        dword ptr [param_5 + 0x428],0x0
                 04 00 00 
                 00 00 00 00
        10004308 0f 20 c0        MOV        RAX,CR0
        1000430b a8 0c           TEST       AL,0xc
        1000430d 75 05           JNZ        LAB_10004314
        1000430f e8 3c ff        CALL       FUN_10004250                                     undefined FUN_10004250(undefined
                 ff ff
                             LAB_10004314                                    XREF[1]:     1000430d(j)  
        10004314 49 8b 81        MOV        RAX,qword ptr [R9 + 0x98]
                 98 00 00 00
        1000431b 4c 89 c9        MOV        param_5,R9
        1000431e 48 83 c4 28     ADD        RSP,0x28
        10004322 48 ff e0        JMP        RAX
        10004325 90              align      align(1)
        10004326 66              ??         66h    f
        10004327 2e              ??         2Eh    .
        10004328 0f              ??         0Fh
        10004329 1f              ??         1Fh
        1000432a 84              ??         84h
        1000432b 00              ??         00h
        1000432c 00              ??         00h
        1000432d 00              ??         00h
        1000432e 00              ??         00h
        1000432f 00              ??         00h
        10004330 48              ??         48h    H
        10004331 83              ??         83h
        10004332 ec              ??         ECh
        10004333 28              ??         28h    (
        10004334 49              ??         49h    I
        10004335 89              ??         89h
        10004336 c9              ??         C9h
        10004337 48              ??         48h    H
        10004338 89              ??         89h
        10004339 91              ??         91h
        1000433a 30              ??         30h    0
        1000433b 04              ??         04h
        1000433c 00              ??         00h
        1000433d 00              ??         00h
        1000433e c7              ??         C7h
        1000433f 81              ??         81h
        10004340 28              ??         28h    (
        10004341 04              ??         04h
        10004342 00              ??         00h
        10004343 00              ??         00h
        10004344 01              ??         01h
        10004345 00              ??         00h
        10004346 00              ??         00h
        10004347 00              ??         00h
        10004348 0f              ??         0Fh
        10004349 20              ??         20h     
        1000434a c0              ??         C0h
        1000434b a8              ??         A8h
        1000434c 0c              ??         0Ch
        1000434d 75              ??         75h    u
        1000434e 05              ??         05h
        1000434f e8              ??         E8h
        10004350 fc              ??         FCh
        10004351 fe              ??         FEh
        10004352 ff              ??         FFh
        10004353 ff              ??         FFh
        10004354 49              ??         49h    I
        10004355 8b              ??         8Bh
        10004356 81              ??         81h
        10004357 98              ??         98h
        10004358 00              ??         00h
        10004359 00              ??         00h
        1000435a 00              ??         00h
        1000435b 4c              ??         4Ch    L
        1000435c 89              ??         89h
        1000435d c9              ??         C9h
        1000435e 48              ??         48h    H
        1000435f 83              ??         83h
        10004360 c4              ??         C4h
        10004361 28              ??         28h    (
        10004362 48              ??         48h    H
        10004363 ff              ??         FFh
        10004364 e0              ??         E0h
        10004365 90              ??         90h
        10004366 66              ??         66h    f
        10004367 2e              ??         2Eh    .
        10004368 0f              ??         0Fh
        10004369 1f              ??         1Fh
        1000436a 84              ??         84h
        1000436b 00              ??         00h
        1000436c 00              ??         00h
        1000436d 00              ??         00h
        1000436e 00              ??         00h
        1000436f 00              ??         00h
        10004370 48              ??         48h    H
        10004371 83              ??         83h
        10004372 ec              ??         ECh
        10004373 28              ??         28h    (
        10004374 0f              ??         0Fh
        10004375 b7              ??         B7h
        10004376 82              ??         82h
        10004377 b0              ??         B0h
        10004378 00              ??         00h
        10004379 00              ??         00h
        1000437a 00              ??         00h
        1000437b c7              ??         C7h
        1000437c 81              ??         81h
        1000437d b4              ??         B4h
        1000437e 07              ??         07h
        1000437f 00              ??         00h
        10004380 00              ??         00h
        10004381 01              ??         01h
        10004382 00              ??         00h
        10004383 00              ??         00h
        10004384 00              ??         00h
        10004385 83              ??         83h
        10004386 e0              ??         E0h
        10004387 03              ??         03h
        10004388 66              ??         66h    f
        10004389 83              ??         83h
        1000438a f8              ??         F8h
        1000438b 03              ??         03h
        1000438c 74              ??         74h    t
        1000438d 12              ??         12h
        1000438e e8              ??         E8h
        1000438f 1d              ??         1Dh
        10004390 ff              ??         FFh
        10004391 ff              ??         FFh
        10004392 ff              ??         FFh
        10004393 90              ??         90h
        10004394 48              ??         48h    H
        10004395 83              ??         83h
        10004396 c4              ??         C4h
        10004397 28              ??         28h    (
        10004398 c3              ??         C3h
        10004399 0f              ??         0Fh
        1000439a 1f              ??         1Fh
        1000439b 80              ??         80h
        1000439c 00              ??         00h
        1000439d 00              ??         00h
        1000439e 00              ??         00h
        1000439f 00              ??         00h
        100043a0 0f              ??         0Fh
        100043a1 21              ??         21h    !
        100043a2 f0              ??         F0h
        100043a3 48              ??         48h    H
        100043a4 89              ??         89h
        100043a5 81              ??         81h
        100043a6 a0              ??         A0h
        100043a7 07              ??         07h
        100043a8 00              ??         00h
        100043a9 00              ??         00h
        100043aa e8              ??         E8h
        100043ab 41              ??         41h    A
        100043ac ff              ??         FFh
        100043ad ff              ??         FFh
        100043ae ff              ??         FFh
        100043af 90              ??         90h
        100043b0 48              ??         48h    H
        100043b1 83              ??         83h
        100043b2 c4              ??         C4h
        100043b3 28              ??         28h    (
        100043b4 c3              ??         C3h
        100043b5 90              ??         90h
        100043b6 66              ??         66h    f
        100043b7 2e              ??         2Eh    .
        100043b8 0f              ??         0Fh
        100043b9 1f              ??         1Fh
        100043ba 84              ??         84h
        100043bb 00              ??         00h
        100043bc 00              ??         00h
        100043bd 00              ??         00h
        100043be 00              ??         00h
        100043bf 00              ??         00h
        100043c0 48              ??         48h    H
        100043c1 83              ??         83h
        100043c2 ec              ??         ECh
        100043c3 28              ??         28h    (
        100043c4 48              ??         48h    H
        100043c5 89              ??         89h
        100043c6 c8              ??         C8h
        100043c7 0f              ??         0Fh
        100043c8 b7              ??         B7h
        100043c9 8a              ??         8Ah
        100043ca b0              ??         B0h
        100043cb 00              ??         00h
        100043cc 00              ??         00h
        100043cd 00              ??         00h
        100043ce 83              ??         83h
        100043cf e1              ??         E1h
        100043d0 03              ??         03h
        100043d1 66              ??         66h    f
        100043d2 83              ??         83h
        100043d3 f9              ??         F9h
        100043d4 03              ??         03h
        100043d5 75              ??         75h    u
        100043d6 69              ??         69h    i
        100043d7 4c              ??         4Ch    L
        100043d8 8d              ??         8Dh
        100043d9 80              ??         80h
        100043da 30              ??         30h    0
        100043db 01              ??         01h
        100043dc 00              ??         00h
        100043dd 00              ??         00h
        100043de 0f              ??         0Fh
        100043df 20              ??         20h     
        100043e0 c1              ??         C1h
        100043e1 48              ??         48h    H
        100043e2 83              ??         83h
        100043e3 e1              ??         E1h
        100043e4 f3              ??         F3h
        100043e5 0f              ??         0Fh
        100043e6 22              ??         22h    "
        100043e7 c1              ??         C1h
        100043e8 44              ??         44h    D
        100043e9 8b              ??         8Bh
        100043ea 48              ??         48h    H
        100043eb 20              ??         20h     
        100043ec 45              ??         45h    E
        100043ed 85              ??         85h
        100043ee c9              ??         C9h
        100043ef 75              ??         75h    u
        100043f0 2f              ??         2Fh    /
        100043f1 41              ??         41h    A
        100043f2 dd              ??         DDh
        100043f3 30              ??         30h    0
        100043f4 44              ??         44h    D
        100043f5 8b              ??         8Bh
        100043f6 40              ??         40h    @
        100043f7 20              ??         20h     
        100043f8 48              ??         48h    H
        100043f9 8d              ??         8Dh
        100043fa 88              ??         88h
        100043fb 40              ??         40h    @
        100043fc 04              ??         04h
        100043fd 00              ??         00h
        100043fe 00              ??         00h
        100043ff 45              ??         45h    E
        10004400 85              ??         85h
        10004401 c0              ??         C0h
        10004402 74              ??         74h    t
        10004403 30              ??         30h    0
        10004404 0f              ??         0Fh
        10004405 ae              ??         AEh
        10004406 09              ??         09h
        10004407 48              ??         48h    H
        10004408 89              ??         89h
        10004409 c1              ??         C1h
        1000440a ff              ??         FFh
        1000440b 90              ??         90h
        1000440c a8              ??         A8h
        1000440d 00              ??         00h
        1000440e 00              ??         00h
        1000440f 00              ??         00h
        10004410 90              ??         90h
        10004411 48              ??         48h    H
        10004412 83              ??         83h
        10004413 c4              ??         C4h
        10004414 28              ??         28h    (
        10004415 c3              ??         C3h
        10004416 66              ??         66h    f
        10004417 2e              ??         2Eh    .
        10004418 0f              ??         0Fh
        10004419 1f              ??         1Fh
        1000441a 84              ??         84h
        1000441b 00              ??         00h
        1000441c 00              ??         00h
        1000441d 00              ??         00h
        1000441e 00              ??         00h
        1000441f 00              ??         00h
        10004420 41              ??         41h    A
        10004421 0f              ??         0Fh
        10004422 ae              ??         AEh
        10004423 00              ??         00h
        10004424 44              ??         44h    D
        10004425 8b              ??         8Bh
        10004426 40              ??         40h    @
        10004427 20              ??         20h     
        10004428 48              ??         48h    H
        10004429 8d              ??         8Dh
        1000442a 88              ??         88h
        1000442b 40              ??         40h    @
        1000442c 04              ??         04h
        1000442d 00              ??         00h
        1000442e 00              ??         00h
        1000442f 45              ??         45h    E
        10004430 85              ??         85h
        10004431 c0              ??         C0h
        10004432 75              ??         75h    u
        10004433 d0              ??         D0h
        10004434 dd              ??         DDh
        10004435 21              ??         21h    !
        10004436 eb              ??         EBh
        10004437 cf              ??         CFh
        10004438 0f              ??         0Fh
        10004439 1f              ??         1Fh
        1000443a 84              ??         84h
        1000443b 00              ??         00h
        1000443c 00              ??         00h
        1000443d 00              ??         00h
        1000443e 00              ??         00h
        1000443f 00              ??         00h
        10004440 48              ??         48h    H
        10004441 89              ??         89h
        10004442 c1              ??         C1h
        10004443 e8              ??         E8h
        10004444 68              ??         68h    h
        10004445 fe              ??         FEh
        10004446 ff              ??         FFh
        10004447 ff              ??         FFh
        10004448 90              ??         90h
        10004449 48              ??         48h    H
        1000444a 83              ??         83h
        1000444b c4              ??         C4h
        1000444c 28              ??         28h    (
        1000444d c3              ??         C3h
        1000444e 66              ??         66h    f
        1000444f 90              ??         90h
        10004450 48              ??         48h    H
        10004451 83              ??         83h
        10004452 ec              ??         ECh
        10004453 28              ??         28h    (
        10004454 0f              ??         0Fh
        10004455 b7              ??         B7h
        10004456 82              ??         82h
        10004457 b0              ??         B0h
        10004458 00              ??         00h
        10004459 00              ??         00h
        1000445a 00              ??         00h
        1000445b c7              ??         C7h
        1000445c 81              ??         81h
        1000445d b4              ??         B4h
        1000445e 07              ??         07h
        1000445f 00              ??         00h
        10004460 00              ??         00h
        10004461 0e              ??         0Eh
        10004462 00              ??         00h
        10004463 00              ??         00h
        10004464 00              ??         00h
        10004465 83              ??         83h
        10004466 e0              ??         E0h
        10004467 03              ??         03h
        10004468 66              ??         66h    f
        10004469 83              ??         83h
        1000446a f8              ??         F8h
        1000446b 03              ??         03h
        1000446c 74              ??         74h    t
        1000446d 12              ??         12h
        1000446e e8              ??         E8h
        1000446f 3d              ??         3Dh    =
        10004470 fe              ??         FEh
        10004471 ff              ??         FFh
        10004472 ff              ??         FFh
        10004473 90              ??         90h
        10004474 48              ??         48h    H
        10004475 83              ??         83h
        10004476 c4              ??         C4h
        10004477 28              ??         28h    (
        10004478 c3              ??         C3h
        10004479 0f              ??         0Fh
        1000447a 1f              ??         1Fh
        1000447b 80              ??         80h
        1000447c 00              ??         00h
        1000447d 00              ??         00h
        1000447e 00              ??         00h
        1000447f 00              ??         00h
        10004480 0f              ??         0Fh
        10004481 20              ??         20h     
        10004482 d0              ??         D0h
        10004483 48              ??         48h    H
        10004484 89              ??         89h
        10004485 81              ??         81h
        10004486 58              ??         58h    X
        10004487 07              ??         07h
        10004488 00              ??         00h
        10004489 00              ??         00h
        1000448a 48              ??         48h    H
        1000448b 8b              ??         8Bh
        1000448c 82              ??         82h
        1000448d a0              ??         A0h
        1000448e 00              ??         00h
        1000448f 00              ??         00h
        10004490 00              ??         00h
        10004491 89              ??         89h
        10004492 81              ??         81h
        10004493 b0              ??         B0h
        10004494 07              ??         07h
        10004495 00              ??         00h
        10004496 00              ??         00h
        10004497 e8              ??         E8h
        10004498 54              ??         54h    T
        10004499 fe              ??         FEh
        1000449a ff              ??         FFh
        1000449b ff              ??         FFh
        1000449c 90              ??         90h
        1000449d 48              ??         48h    H
        1000449e 83              ??         83h
        1000449f c4              ??         C4h
        100044a0 28              ??         28h    (
        100044a1 c3              ??         C3h
        100044a2 0f              ??         0Fh
        100044a3 1f              ??         1Fh
        100044a4 40              ??         40h    @
        100044a5 00              ??         00h
        100044a6 66              ??         66h    f
        100044a7 2e              ??         2Eh    .
        100044a8 0f              ??         0Fh
        100044a9 1f              ??         1Fh
        100044aa 84              ??         84h
        100044ab 00              ??         00h
        100044ac 00              ??         00h
        100044ad 00              ??         00h
        100044ae 00              ??         00h
        100044af 00              ??         00h
        100044b0 48              ??         48h    H
        100044b1 83              ??         83h
        100044b2 ec              ??         ECh
        100044b3 28              ??         28h    (
        100044b4 48              ??         48h    H
        100044b5 8b              ??         8Bh
        100044b6 81              ??         81h
        100044b7 c8              ??         C8h
        100044b8 06              ??         06h
        100044b9 00              ??         00h
        100044ba 00              ??         00h
        100044bb c7              ??         C7h
        100044bc 81              ??         81h
        100044bd b4              ??         B4h
        100044be 07              ??         07h
        100044bf 00              ??         00h
        100044c0 00              ??         00h
        100044c1 30              ??         30h    0
        100044c2 00              ??         00h
        100044c3 00              ??         00h
        100044c4 00              ??         00h
        100044c5 48              ??         48h    H
        100044c6 89              ??         89h
        100044c7 82              ??         82h
        100044c8 b8              ??         B8h
        100044c9 00              ??         00h
        100044ca 00              ??         00h
        100044cb 00              ??         00h
        100044cc e8              ??         E8h
        100044cd 1f              ??         1Fh
        100044ce fe              ??         FEh
        100044cf ff              ??         FFh
        100044d0 ff              ??         FFh
        100044d1 90              ??         90h
        100044d2 48              ??         48h    H
        100044d3 83              ??         83h
        100044d4 c4              ??         C4h
        100044d5 28              ??         28h    (
        100044d6 c3              ??         C3h
        100044d7 66              ??         66h    f
        100044d8 0f              ??         0Fh
        100044d9 1f              ??         1Fh
        100044da 84              ??         84h
        100044db 00              ??         00h
        100044dc 00              ??         00h
        100044dd 00              ??         00h
        100044de 00              ??         00h
        100044df 00              ??         00h
        100044e0 48              ??         48h    H
        100044e1 83              ??         83h
        100044e2 ec              ??         ECh
        100044e3 28              ??         28h    (
        100044e4 48              ??         48h    H
        100044e5 8b              ??         8Bh
        100044e6 82              ??         82h
        100044e7 a0              ??         A0h
        100044e8 00              ??         00h
        100044e9 00              ??         00h
        100044ea 00              ??         00h
        100044eb 89              ??         89h
        100044ec 81              ??         81h
        100044ed b4              ??         B4h
        100044ee 07              ??         07h
        100044ef 00              ??         00h
        100044f0 00              ??         00h
        100044f1 e8              ??         E8h
        100044f2 3a              ??         3Ah    :
        100044f3 fe              ??         FEh
        100044f4 ff              ??         FFh
        100044f5 ff              ??         FFh
        100044f6 90              ??         90h
        100044f7 48              ??         48h    H
        100044f8 83              ??         83h
        100044f9 c4              ??         C4h
        100044fa 28              ??         28h    (
        100044fb c3              ??         C3h
        100044fc 0f              ??         0Fh
        100044fd 1f              ??         1Fh
        100044fe 40              ??         40h    @
        100044ff 00              ??         00h
        10004500 56              ??         56h    V
        10004501 53              PUSH       RBX
        10004502 48 83 ec 28     SUB        RSP,0x28
        10004506 48 8b 82        MOV        RAX,qword ptr [RDX + 0xa0]
                 a0 00 00 00
        1000450d 48 89 cb        MOV        RBX,RCX
        10004510 48 89 d6        MOV        RSI,RDX
        10004513 c7 81 b4        MOV        dword ptr [RCX + 0x7b4],0x0
                 07 00 00 
                 00 00 00 00
        1000451d 89 81 b0        MOV        dword ptr [RCX + 0x7b0],EAX
                 07 00 00
        10004523 0f b7 82        MOVZX      EAX,word ptr [RDX + 0xb0]
                 b0 00 00 00
        1000452a 83 e0 03        AND        EAX,0x3
        1000452d 66 83 f8 03     CMP        AX,0x3
        10004531 74 05           JZ         LAB_10004538
        10004533 e8 78 fd        CALL       FUN_100042b0                                     undefined FUN_100042b0(undefined
                 ff ff
                             LAB_10004538                                    XREF[1]:     10004531(j)  
        10004538 48 89 f2        MOV        RDX,RSI
        1000453b 48 89 d9        MOV        RCX,RBX
        1000453e e8 ad fd        CALL       FUN_100042f0                                     undefined FUN_100042f0(undefined
                 ff ff
        10004543 90              NOP
        10004544 48 83 c4 28     ADD        RSP,0x28
        10004548 5b              POP        RBX
        10004549 5e              POP        RSI
        1000454a c3              RET
        1000454b 0f              ??         0Fh
        1000454c 1f              ??         1Fh
        1000454d 44              ??         44h    D
        1000454e 00              ??         00h
        1000454f 00              ??         00h
        10004550 56              ??         56h    V
        10004551 53              PUSH       RBX
        10004552 48 83 ec 28     SUB        RSP,0x28
        10004556 48 8b 82        MOV        RAX,qword ptr [RDX + 0xa0]
                 a0 00 00 00
        1000455d 48 89 cb        MOV        RBX,RCX
        10004560 48 89 d6        MOV        RSI,RDX
        10004563 c7 81 b4        MOV        dword ptr [RCX + 0x7b4],0x3
                 07 00 00 
                 03 00 00 00
        1000456d 89 81 b0        MOV        dword ptr [RCX + 0x7b0],EAX
                 07 00 00
        10004573 0f b7 82        MOVZX      EAX,word ptr [RDX + 0xb0]
                 b0 00 00 00
        1000457a 83 e0 03        AND        EAX,0x3
        1000457d 66 83 f8 03     CMP        AX,0x3
        10004581 74 05           JZ         LAB_10004588
        10004583 e8 28 fd        CALL       FUN_100042b0                                     undefined FUN_100042b0(undefined
                 ff ff
                             LAB_10004588                                    XREF[1]:     10004581(j)  
        10004588 48 89 f2        MOV        RDX,RSI
        1000458b 48 89 d9        MOV        RCX,RBX
        1000458e e8 5d fd        CALL       FUN_100042f0                                     undefined FUN_100042f0(undefined
                 ff ff
        10004593 90              NOP
        10004594 48 83 c4 28     ADD        RSP,0x28
        10004598 5b              POP        RBX
        10004599 5e              POP        RSI
        1000459a c3              RET
        1000459b 0f              ??         0Fh
        1000459c 1f              ??         1Fh
        1000459d 44              ??         44h    D
        1000459e 00              ??         00h
        1000459f 00              ??         00h
        100045a0 56              ??         56h    V
        100045a1 53              PUSH       RBX
        100045a2 48 83 ec 28     SUB        RSP,0x28
        100045a6 48 8b 82        MOV        RAX,qword ptr [RDX + 0xa0]
                 a0 00 00 00
        100045ad 48 89 cb        MOV        RBX,RCX
        100045b0 48 89 d6        MOV        RSI,RDX
        100045b3 c7 81 b4        MOV        dword ptr [RCX + 0x7b4],0x4
                 07 00 00 
                 04 00 00 00
        100045bd 89 81 b0        MOV        dword ptr [RCX + 0x7b0],EAX
                 07 00 00
        100045c3 0f b7 82        MOVZX      EAX,word ptr [RDX + 0xb0]
                 b0 00 00 00
        100045ca 83 e0 03        AND        EAX,0x3
        100045cd 66 83 f8 03     CMP        AX,0x3
        100045d1 74 05           JZ         LAB_100045d8
        100045d3 e8 d8 fc        CALL       FUN_100042b0                                     undefined FUN_100042b0(undefined
                 ff ff
                             LAB_100045d8                                    XREF[1]:     100045d1(j)  
        100045d8 48 89 f2        MOV        RDX,RSI
        100045db 48 89 d9        MOV        RCX,RBX
        100045de e8 0d fd        CALL       FUN_100042f0                                     undefined FUN_100042f0(undefined
                 ff ff
        100045e3 90              NOP
        100045e4 48 83 c4 28     ADD        RSP,0x28
        100045e8 5b              POP        RBX
        100045e9 5e              POP        RSI
        100045ea c3              RET
        100045eb 0f              ??         0Fh
        100045ec 1f              ??         1Fh
        100045ed 44              ??         44h    D
        100045ee 00              ??         00h
        100045ef 00              ??         00h
        100045f0 56              ??         56h    V
        100045f1 53              PUSH       RBX
        100045f2 48 83 ec 28     SUB        RSP,0x28
        100045f6 48 8b 82        MOV        RAX,qword ptr [RDX + 0xa0]
                 a0 00 00 00
        100045fd 48 89 cb        MOV        RBX,RCX
        10004600 48 89 d6        MOV        RSI,RDX
        10004603 c7 81 b4        MOV        dword ptr [RCX + 0x7b4],0x5
                 07 00 00 
                 05 00 00 00
        1000460d 89 81 b0        MOV        dword ptr [RCX + 0x7b0],EAX
                 07 00 00
        10004613 0f b7 82        MOVZX      EAX,word ptr [RDX + 0xb0]
                 b0 00 00 00
        1000461a 83 e0 03        AND        EAX,0x3
        1000461d 66 83 f8 03     CMP        AX,0x3
        10004621 74 05           JZ         LAB_10004628
        10004623 e8 88 fc        CALL       FUN_100042b0                                     undefined FUN_100042b0(undefined
                 ff ff
                             LAB_10004628                                    XREF[1]:     10004621(j)  
        10004628 48 89 f2        MOV        RDX,RSI
        1000462b 48 89 d9        MOV        RCX,RBX
        1000462e e8 bd fc        CALL       FUN_100042f0                                     undefined FUN_100042f0(undefined
                 ff ff
        10004633 90              NOP
        10004634 48 83 c4 28     ADD        RSP,0x28
        10004638 5b              POP        RBX
        10004639 5e              POP        RSI
        1000463a c3              RET
        1000463b 0f              ??         0Fh
        1000463c 1f              ??         1Fh
        1000463d 44              ??         44h    D
        1000463e 00              ??         00h
        1000463f 00              ??         00h
        10004640 56              ??         56h    V
        10004641 53              PUSH       RBX
        10004642 48 83 ec 28     SUB        RSP,0x28
        10004646 48 8b 82        MOV        RAX,qword ptr [RDX + 0xa0]
                 a0 00 00 00
        1000464d 48 89 cb        MOV        RBX,RCX
        10004650 48 89 d6        MOV        RSI,RDX
        10004653 c7 81 b4        MOV        dword ptr [RCX + 0x7b4],0x6
                 07 00 00 
                 06 00 00 00
        1000465d 89 81 b0        MOV        dword ptr [RCX + 0x7b0],EAX
                 07 00 00
        10004663 0f b7 82        MOVZX      EAX,word ptr [RDX + 0xb0]
                 b0 00 00 00
        1000466a 83 e0 03        AND        EAX,0x3
        1000466d 66 83 f8 03     CMP        AX,0x3
        10004671 74 05           JZ         LAB_10004678
        10004673 e8 38 fc        CALL       FUN_100042b0                                     undefined FUN_100042b0(undefined
                 ff ff
                             LAB_10004678                                    XREF[1]:     10004671(j)  
        10004678 48 89 f2        MOV        RDX,RSI
        1000467b 48 89 d9        MOV        RCX,RBX
        1000467e e8 6d fc        CALL       FUN_100042f0                                     undefined FUN_100042f0(undefined
                 ff ff
        10004683 90              NOP
        10004684 48 83 c4 28     ADD        RSP,0x28
        10004688 5b              POP        RBX
        10004689 5e              POP        RSI
        1000468a c3              RET
        1000468b 0f              ??         0Fh
        1000468c 1f              ??         1Fh
        1000468d 44              ??         44h    D
        1000468e 00              ??         00h
        1000468f 00              ??         00h
        10004690 56              ??         56h    V
        10004691 53              PUSH       RBX
        10004692 48 83 ec 28     SUB        RSP,0x28
        10004696 48 8b 82        MOV        RAX,qword ptr [RDX + 0xa0]
                 a0 00 00 00
        1000469d 48 89 cb        MOV        RBX,RCX
        100046a0 48 89 d6        MOV        RSI,RDX
        100046a3 c7 81 b4        MOV        dword ptr [RCX + 0x7b4],0x8
                 07 00 00 
                 08 00 00 00
        100046ad 89 81 b0        MOV        dword ptr [RCX + 0x7b0],EAX
                 07 00 00
        100046b3 0f b7 82        MOVZX      EAX,word ptr [RDX + 0xb0]
                 b0 00 00 00
        100046ba 83 e0 03        AND        EAX,0x3
        100046bd 66 83 f8 03     CMP        AX,0x3
        100046c1 74 05           JZ         LAB_100046c8
        100046c3 e8 e8 fb        CALL       FUN_100042b0                                     undefined FUN_100042b0(undefined
                 ff ff
                             LAB_100046c8                                    XREF[1]:     100046c1(j)  
        100046c8 48 89 f2        MOV        RDX,RSI
        100046cb 48 89 d9        MOV        RCX,RBX
        100046ce e8 1d fc        CALL       FUN_100042f0                                     undefined FUN_100042f0(undefined
                 ff ff
        100046d3 90              NOP
        100046d4 48 83 c4 28     ADD        RSP,0x28
        100046d8 5b              POP        RBX
        100046d9 5e              POP        RSI
        100046da c3              RET
        100046db 0f              ??         0Fh
        100046dc 1f              ??         1Fh
        100046dd 44              ??         44h    D
        100046de 00              ??         00h
        100046df 00              ??         00h
        100046e0 56              ??         56h    V
        100046e1 53              PUSH       RBX
        100046e2 48 83 ec 28     SUB        RSP,0x28
        100046e6 48 8b 82        MOV        RAX,qword ptr [RDX + 0xa0]
                 a0 00 00 00
        100046ed 48 89 cb        MOV        RBX,RCX
        100046f0 48 89 d6        MOV        RSI,RDX
        100046f3 c7 81 b4        MOV        dword ptr [RCX + 0x7b4],0x9
                 07 00 00 
                 09 00 00 00
        100046fd 89 81 b0        MOV        dword ptr [RCX + 0x7b0],EAX
                 07 00 00
        10004703 0f b7 82        MOVZX      EAX,word ptr [RDX + 0xb0]
                 b0 00 00 00
        1000470a 83 e0 03        AND        EAX,0x3
        1000470d 66 83 f8 03     CMP        AX,0x3
        10004711 74 05           JZ         LAB_10004718
        10004713 e8 98 fb        CALL       FUN_100042b0                                     undefined FUN_100042b0(undefined
                 ff ff
                             LAB_10004718                                    XREF[1]:     10004711(j)  
        10004718 48 89 f2        MOV        RDX,RSI
        1000471b 48 89 d9        MOV        RCX,RBX
        1000471e e8 cd fb        CALL       FUN_100042f0                                     undefined FUN_100042f0(undefined
                 ff ff
        10004723 90              NOP
        10004724 48 83 c4 28     ADD        RSP,0x28
        10004728 5b              POP        RBX
        10004729 5e              POP        RSI
        1000472a c3              RET
        1000472b 0f              ??         0Fh
        1000472c 1f              ??         1Fh
        1000472d 44              ??         44h    D
        1000472e 00              ??         00h
        1000472f 00              ??         00h
        10004730 56              ??         56h    V
        10004731 53              PUSH       RBX
        10004732 48 83 ec 28     SUB        RSP,0x28
        10004736 48 8b 82        MOV        RAX,qword ptr [RDX + 0xa0]
                 a0 00 00 00
        1000473d 48 89 cb        MOV        RBX,RCX
        10004740 48 89 d6        MOV        RSI,RDX
        10004743 c7 81 b4        MOV        dword ptr [RCX + 0x7b4],0xa
                 07 00 00 
                 0a 00 00 00
        1000474d 89 81 b0        MOV        dword ptr [RCX + 0x7b0],EAX
                 07 00 00
        10004753 0f b7 82        MOVZX      EAX,word ptr [RDX + 0xb0]
                 b0 00 00 00
        1000475a 83 e0 03        AND        EAX,0x3
        1000475d 66 83 f8 03     CMP        AX,0x3
        10004761 74 05           JZ         LAB_10004768
        10004763 e8 48 fb        CALL       FUN_100042b0                                     undefined FUN_100042b0(undefined
                 ff ff
                             LAB_10004768                                    XREF[1]:     10004761(j)  
        10004768 48 89 f2        MOV        RDX,RSI
        1000476b 48 89 d9        MOV        RCX,RBX
        1000476e e8 7d fb        CALL       FUN_100042f0                                     undefined FUN_100042f0(undefined
                 ff ff
        10004773 90              NOP
        10004774 48 83 c4 28     ADD        RSP,0x28
        10004778 5b              POP        RBX
        10004779 5e              POP        RSI
        1000477a c3              RET
        1000477b 0f              ??         0Fh
        1000477c 1f              ??         1Fh
        1000477d 44              ??         44h    D
        1000477e 00              ??         00h
        1000477f 00              ??         00h
        10004780 56              ??         56h    V
        10004781 53              PUSH       RBX
        10004782 48 83 ec 28     SUB        RSP,0x28
        10004786 48 8b 82        MOV        RAX,qword ptr [RDX + 0xa0]
                 a0 00 00 00
        1000478d 48 89 cb        MOV        RBX,RCX
        10004790 48 89 d6        MOV        RSI,RDX
        10004793 c7 81 b4        MOV        dword ptr [RCX + 0x7b4],0xb
                 07 00 00 
                 0b 00 00 00
        1000479d 89 81 b0        MOV        dword ptr [RCX + 0x7b0],EAX
                 07 00 00
        100047a3 0f b7 82        MOVZX      EAX,word ptr [RDX + 0xb0]
                 b0 00 00 00
        100047aa 83 e0 03        AND        EAX,0x3
        100047ad 66 83 f8 03     CMP        AX,0x3
        100047b1 74 05           JZ         LAB_100047b8
        100047b3 e8 f8 fa        CALL       FUN_100042b0                                     undefined FUN_100042b0(undefined
                 ff ff
                             LAB_100047b8                                    XREF[1]:     100047b1(j)  
        100047b8 48 89 f2        MOV        RDX,RSI
        100047bb 48 89 d9        MOV        RCX,RBX
        100047be e8 2d fb        CALL       FUN_100042f0                                     undefined FUN_100042f0(undefined
                 ff ff
        100047c3 90              NOP
        100047c4 48 83 c4 28     ADD        RSP,0x28
        100047c8 5b              POP        RBX
        100047c9 5e              POP        RSI
        100047ca c3              RET
        100047cb 0f              ??         0Fh
        100047cc 1f              ??         1Fh
        100047cd 44              ??         44h    D
        100047ce 00              ??         00h
        100047cf 00              ??         00h
        100047d0 56              ??         56h    V
        100047d1 53              PUSH       RBX
        100047d2 48 83 ec 28     SUB        RSP,0x28
        100047d6 48 8b 82        MOV        RAX,qword ptr [RDX + 0xa0]
                 a0 00 00 00
        100047dd 48 89 cb        MOV        RBX,RCX
        100047e0 48 89 d6        MOV        RSI,RDX
        100047e3 c7 81 b4        MOV        dword ptr [RCX + 0x7b4],0xc
                 07 00 00 
                 0c 00 00 00
        100047ed 89 81 b0        MOV        dword ptr [RCX + 0x7b0],EAX
                 07 00 00
        100047f3 0f b7 82        MOVZX      EAX,word ptr [RDX + 0xb0]
                 b0 00 00 00
        100047fa 83 e0 03        AND        EAX,0x3
        100047fd 66 83 f8 03     CMP        AX,0x3
        10004801 74 05           JZ         LAB_10004808
        10004803 e8 a8 fa        CALL       FUN_100042b0                                     undefined FUN_100042b0(undefined
                 ff ff
                             LAB_10004808                                    XREF[1]:     10004801(j)  
        10004808 48 89 f2        MOV        RDX,RSI
        1000480b 48 89 d9        MOV        RCX,RBX
        1000480e e8 dd fa        CALL       FUN_100042f0                                     undefined FUN_100042f0(undefined
                 ff ff
        10004813 90              NOP
        10004814 48 83 c4 28     ADD        RSP,0x28
        10004818 5b              POP        RBX
        10004819 5e              POP        RSI
        1000481a c3              RET
        1000481b 0f              ??         0Fh
        1000481c 1f              ??         1Fh
        1000481d 44              ??         44h    D
        1000481e 00              ??         00h
        1000481f 00              ??         00h
        10004820 56              ??         56h    V
        10004821 53              PUSH       RBX
        10004822 48 83 ec 28     SUB        RSP,0x28
        10004826 48 8b 82        MOV        RAX,qword ptr [RDX + 0xa0]
                 a0 00 00 00
        1000482d 48 89 cb        MOV        RBX,RCX
        10004830 48 89 d6        MOV        RSI,RDX
        10004833 c7 81 b4        MOV        dword ptr [RCX + 0x7b4],0xd
                 07 00 00 
                 0d 00 00 00
        1000483d 89 81 b0        MOV        dword ptr [RCX + 0x7b0],EAX
                 07 00 00
        10004843 0f b7 82        MOVZX      EAX,word ptr [RDX + 0xb0]
                 b0 00 00 00
        1000484a 83 e0 03        AND        EAX,0x3
        1000484d 66 83 f8 03     CMP        AX,0x3
        10004851 74 05           JZ         LAB_10004858
        10004853 e8 58 fa        CALL       FUN_100042b0                                     undefined FUN_100042b0(undefined
                 ff ff
                             LAB_10004858                                    XREF[1]:     10004851(j)  
        10004858 48 89 f2        MOV        RDX,RSI
        1000485b 48 89 d9        MOV        RCX,RBX
        1000485e e8 8d fa        CALL       FUN_100042f0                                     undefined FUN_100042f0(undefined
                 ff ff
        10004863 90              NOP
        10004864 48 83 c4 28     ADD        RSP,0x28
        10004868 5b              POP        RBX
        10004869 5e              POP        RSI
        1000486a c3              RET
        1000486b 0f              ??         0Fh
        1000486c 1f              ??         1Fh
        1000486d 44              ??         44h    D
        1000486e 00              ??         00h
        1000486f 00              ??         00h
        10004870 56              ??         56h    V
        10004871 53              PUSH       RBX
        10004872 48 83 ec 28     SUB        RSP,0x28
        10004876 48 8b 82        MOV        RAX,qword ptr [RDX + 0xa0]
                 a0 00 00 00
        1000487d 48 89 cb        MOV        RBX,RCX
        10004880 48 89 d6        MOV        RSI,RDX
        10004883 c7 81 b4        MOV        dword ptr [RCX + 0x7b4],0xf
                 07 00 00 
                 0f 00 00 00
        1000488d 89 81 b0        MOV        dword ptr [RCX + 0x7b0],EAX
                 07 00 00
        10004893 0f b7 82        MOVZX      EAX,word ptr [RDX + 0xb0]
                 b0 00 00 00
        1000489a 83 e0 03        AND        EAX,0x3
        1000489d 66 83 f8 03     CMP        AX,0x3
        100048a1 74 05           JZ         LAB_100048a8
        100048a3 e8 08 fa        CALL       FUN_100042b0                                     undefined FUN_100042b0(undefined
                 ff ff
                             LAB_100048a8                                    XREF[1]:     100048a1(j)  
        100048a8 48 89 f2        MOV        RDX,RSI
        100048ab 48 89 d9        MOV        RCX,RBX
        100048ae e8 3d fa        CALL       FUN_100042f0                                     undefined FUN_100042f0(undefined
                 ff ff
        100048b3 90              NOP
        100048b4 48 83 c4 28     ADD        RSP,0x28
        100048b8 5b              POP        RBX
        100048b9 5e              POP        RSI
        100048ba c3              RET
        100048bb 0f              ??         0Fh
        100048bc 1f              ??         1Fh
        100048bd 44              ??         44h    D
        100048be 00              ??         00h
        100048bf 00              ??         00h
        100048c0 56              ??         56h    V
        100048c1 53              PUSH       RBX
        100048c2 48 83 ec 28     SUB        RSP,0x28
        100048c6 48 8b 82        MOV        RAX,qword ptr [RDX + 0xa0]
                 a0 00 00 00
        100048cd 48 89 cb        MOV        RBX,RCX
        100048d0 48 89 d6        MOV        RSI,RDX
        100048d3 c7 81 b4        MOV        dword ptr [RCX + 0x7b4],0x10
                 07 00 00 
                 10 00 00 00
        100048dd 89 81 b0        MOV        dword ptr [RCX + 0x7b0],EAX
                 07 00 00
        100048e3 0f b7 82        MOVZX      EAX,word ptr [RDX + 0xb0]
                 b0 00 00 00
        100048ea 83 e0 03        AND        EAX,0x3
        100048ed 66 83 f8 03     CMP        AX,0x3
        100048f1 74 05           JZ         LAB_100048f8
        100048f3 e8 b8 f9        CALL       FUN_100042b0                                     undefined FUN_100042b0(undefined
                 ff ff
                             LAB_100048f8                                    XREF[1]:     100048f1(j)  
        100048f8 48 89 f2        MOV        RDX,RSI
        100048fb 48 89 d9        MOV        RCX,RBX
        100048fe e8 ed f9        CALL       FUN_100042f0                                     undefined FUN_100042f0(undefined
                 ff ff
        10004903 90              NOP
        10004904 48 83 c4 28     ADD        RSP,0x28
        10004908 5b              POP        RBX
        10004909 5e              POP        RSI
        1000490a c3              RET
        1000490b 0f              ??         0Fh
        1000490c 1f              ??         1Fh
        1000490d 44              ??         44h    D
        1000490e 00              ??         00h
        1000490f 00              ??         00h
        10004910 56              ??         56h    V
        10004911 53              PUSH       RBX
        10004912 48 83 ec 28     SUB        RSP,0x28
        10004916 48 8b 82        MOV        RAX,qword ptr [RDX + 0xa0]
                 a0 00 00 00
        1000491d 48 89 cb        MOV        RBX,RCX
        10004920 48 89 d6        MOV        RSI,RDX
        10004923 c7 81 b4        MOV        dword ptr [RCX + 0x7b4],0x11
                 07 00 00 
                 11 00 00 00
        1000492d 89 81 b0        MOV        dword ptr [RCX + 0x7b0],EAX
                 07 00 00
        10004933 0f b7 82        MOVZX      EAX,word ptr [RDX + 0xb0]
                 b0 00 00 00
        1000493a 83 e0 03        AND        EAX,0x3
        1000493d 66 83 f8 03     CMP        AX,0x3
        10004941 74 05           JZ         LAB_10004948
        10004943 e8 68 f9        CALL       FUN_100042b0                                     undefined FUN_100042b0(undefined
                 ff ff
                             LAB_10004948                                    XREF[1]:     10004941(j)  
        10004948 48 89 f2        MOV        RDX,RSI
        1000494b 48 89 d9        MOV        RCX,RBX
        1000494e e8 9d f9        CALL       FUN_100042f0                                     undefined FUN_100042f0(undefined
                 ff ff
        10004953 90              NOP
        10004954 48 83 c4 28     ADD        RSP,0x28
        10004958 5b              POP        RBX
        10004959 5e              POP        RSI
        1000495a c3              RET
        1000495b 0f              ??         0Fh
        1000495c 1f              ??         1Fh
        1000495d 44              ??         44h    D
        1000495e 00              ??         00h
        1000495f 00              ??         00h
        10004960 56              ??         56h    V
        10004961 53              PUSH       RBX
        10004962 48 83 ec 28     SUB        RSP,0x28
        10004966 48 8b 82        MOV        RAX,qword ptr [RDX + 0xa0]
                 a0 00 00 00
        1000496d 48 89 cb        MOV        RBX,RCX
        10004970 48 89 d6        MOV        RSI,RDX
        10004973 c7 81 b4        MOV        dword ptr [RCX + 0x7b4],0x12
                 07 00 00 
                 12 00 00 00
        1000497d 89 81 b0        MOV        dword ptr [RCX + 0x7b0],EAX
                 07 00 00
        10004983 0f b7 82        MOVZX      EAX,word ptr [RDX + 0xb0]
                 b0 00 00 00
        1000498a 83 e0 03        AND        EAX,0x3
        1000498d 66 83 f8 03     CMP        AX,0x3
        10004991 74 05           JZ         LAB_10004998
        10004993 e8 18 f9        CALL       FUN_100042b0                                     undefined FUN_100042b0(undefined
                 ff ff
                             LAB_10004998                                    XREF[1]:     10004991(j)  
        10004998 48 89 f2        MOV        RDX,RSI
        1000499b 48 89 d9        MOV        RCX,RBX
        1000499e e8 4d f9        CALL       FUN_100042f0                                     undefined FUN_100042f0(undefined
                 ff ff
        100049a3 90              NOP
        100049a4 48 83 c4 28     ADD        RSP,0x28
        100049a8 5b              POP        RBX
        100049a9 5e              POP        RSI
        100049aa c3              RET
        100049ab 0f              ??         0Fh
        100049ac 1f              ??         1Fh
        100049ad 44              ??         44h    D
        100049ae 00              ??         00h
        100049af 00              ??         00h
        100049b0 56              ??         56h    V
        100049b1 53              PUSH       RBX
        100049b2 48 83 ec 28     SUB        RSP,0x28
        100049b6 48 8b 82        MOV        RAX,qword ptr [RDX + 0xa0]
                 a0 00 00 00
        100049bd 48 89 cb        MOV        RBX,RCX
        100049c0 48 89 d6        MOV        RSI,RDX
        100049c3 c7 81 b4        MOV        dword ptr [RCX + 0x7b4],0x13
                 07 00 00 
                 13 00 00 00
        100049cd 89 81 b0        MOV        dword ptr [RCX + 0x7b0],EAX
                 07 00 00
        100049d3 0f b7 82        MOVZX      EAX,word ptr [RDX + 0xb0]
                 b0 00 00 00
        100049da 83 e0 03        AND        EAX,0x3
        100049dd 66 83 f8 03     CMP        AX,0x3
        100049e1 74 05           JZ         LAB_100049e8
        100049e3 e8 c8 f8        CALL       FUN_100042b0                                     undefined FUN_100042b0(undefined
                 ff ff
                             LAB_100049e8                                    XREF[1]:     100049e1(j)  
        100049e8 48 89 f2        MOV        RDX,RSI
        100049eb 48 89 d9        MOV        RCX,RBX
        100049ee e8 fd f8        CALL       FUN_100042f0                                     undefined FUN_100042f0(undefined
                 ff ff
        100049f3 90              NOP
        100049f4 48 83 c4 28     ADD        RSP,0x28
        100049f8 5b              POP        RBX
        100049f9 5e              POP        RSI
        100049fa c3              RET
        100049fb 0f              ??         0Fh
        100049fc 1f              ??         1Fh
        100049fd 44              ??         44h    D
        100049fe 00              ??         00h
        100049ff 00              ??         00h
        10004a00 f6              ??         F6h
        10004a01 81              ??         81h
        10004a02 4a              ??         4Ah    J
        10004a03 07              ??         07h
        10004a04 00              ??         00h
        10004a05 00              ??         00h
        10004a06 04              ??         04h
        10004a07 48              ??         48h    H
        10004a08 8b              ??         8Bh
        10004a09 81              ??         81h
        10004a0a e0              ??         E0h
        10004a0b 00              ??         00h
        10004a0c 00              ??         00h
        10004a0d 00              ??         00h
        10004a0e 49              ??         49h    I
        10004a0f 89              ??         89h
        10004a10 c8              ??         C8h
        10004a11 0f              ??         0Fh
        10004a12 84              ??         84h
        10004a13 f9              ??         F9h
        10004a14 01              ??         01h
        10004a15 00              ??         00h
        10004a16 00              ??         00h
        10004a17 48              ??         48h    H
        10004a18 0d              ??         0Dh
        10004a19 0a              ??         0Ah
        10004a1a 00              ??         00h
        10004a1b 04              ??         04h
        10004a1c 00              ??         00h
        10004a1d 0f              ??         0Fh
        10004a1e 22              ??         22h    "
        10004a1f c0              ??         C0h
        10004a20 49              ??         49h    I
        10004a21 8b              ??         8Bh
        10004a22 80              ??         80h
        10004a23 f0              ??         F0h
        10004a24 00              ??         00h
        10004a25 00              ??         00h
        10004a26 00              ??         00h
        10004a27 49              ??         49h    I
        10004a28 8b              ??         8Bh
        10004a29 90              ??         90h
        10004a2a 68              ??         68h    h
        10004a2b 07              ??         07h
        10004a2c 00              ??         00h
        10004a2d 00              ??         00h
        10004a2e 48              ??         48h    H
        10004a2f 89              ??         89h
        10004a30 c1              ??         C1h
        10004a31 48              ??         48h    H
        10004a32 83              ??         83h
        10004a33 e0              ??         E0h
        10004a34 fb              ??         FBh
        10004a35 48              ??         48h    H
        10004a36 83              ??         83h
        10004a37 c9              ??         C9h
        10004a38 04              ??         04h
        10004a39 f6              ??         F6h
        10004a3a c2              ??         C2h
        10004a3b 04              ??         04h
        10004a3c 48              ??         48h    H
        10004a3d 0f              ??         0Fh
        10004a3e 45              ??         45h    E
        10004a3f c1              ??         C1h
        10004a40 48              ??         48h    H
        10004a41 89              ??         89h
        10004a42 c1              ??         C1h
        10004a43 80              ??         80h
        10004a44 e4              ??         E4h
        10004a45 f7              ??         F7h
        10004a46 80              ??         80h
        10004a47 cd              ??         CDh
        10004a48 08              ??         08h
        10004a49 80              ??         80h
        10004a4a e6              ??         E6h
        10004a4b 08              ??         08h
        10004a4c 48              ??         48h    H
        10004a4d 0f              ??         0Fh
        10004a4e 45              ??         45h    E
        10004a4f c1              ??         C1h
        10004a50 0f              ??         0Fh
        10004a51 22              ??         22h    "
        10004a52 e0              ??         E0h
        10004a53 49              ??         49h    I
        10004a54 8b              ??         8Bh
        10004a55 80              ??         80h
        10004a56 40              ??         40h    @
        10004a57 06              ??         06h
        10004a58 00              ??         00h
        10004a59 00              ??         00h
        10004a5a b9              ??         B9h
        10004a5b 00              ??         00h
        10004a5c 01              ??         01h
        10004a5d 00              ??         00h
        10004a5e c0              ??         C0h
        10004a5f 49              ??         49h    I
        10004a60 89              ??         89h
        10004a61 80              ??         80h
        10004a62 c8              ??         C8h
        10004a63 4f              ??         4Fh    O
        10004a64 00              ??         00h
        10004a65 00              ??         00h
        10004a66 49              ??         49h    I
        10004a67 8b              ??         8Bh
        10004a68 80              ??         80h
        10004a69 48              ??         48h    H
        10004a6a 06              ??         06h
        10004a6b 00              ??         00h
        10004a6c 00              ??         00h
        10004a6d 49              ??         49h    I
        10004a6e 89              ??         89h
        10004a6f 80              ??         80h
        10004a70 c0              ??         C0h
        10004a71 4f              ??         4Fh    O
        10004a72 00              ??         00h
        10004a73 00              ??         00h
        10004a74 49              ??         49h    I
        10004a75 8b              ??         8Bh
        10004a76 80              ??         80h
        10004a77 50              ??         50h    P
        10004a78 06              ??         06h
        10004a79 00              ??         00h
        10004a7a 00              ??         00h
        10004a7b 49              ??         49h    I
        10004a7c 89              ??         89h
        10004a7d 80              ??         80h
        10004a7e b8              ??         B8h
        10004a7f 4f              ??         4Fh    O
        10004a80 00              ??         00h
        10004a81 00              ??         00h
        10004a82 49              ??         49h    I
        10004a83 8b              ??         8Bh
        10004a84 80              ??         80h
        10004a85 58              ??         58h    X
        10004a86 06              ??         06h
        10004a87 00              ??         00h
        10004a88 00              ??         00h
        10004a89 49              ??         49h    I
        10004a8a 89              ??         89h
        10004a8b 80              ??         80h
        10004a8c b0              ??         B0h
        10004a8d 4f              ??         4Fh    O
        10004a8e 00              ??         00h
        10004a8f 00              ??         00h
        10004a90 49              ??         49h    I
        10004a91 8b              ??         8Bh
        10004a92 80              ??         80h
        10004a93 60              ??         60h    `
        10004a94 06              ??         06h
        10004a95 00              ??         00h
        10004a96 00              ??         00h
        10004a97 49              ??         49h    I
        10004a98 89              ??         89h
        10004a99 80              ??         80h
        10004a9a a8              ??         A8h
        10004a9b 4f              ??         4Fh    O
        10004a9c 00              ??         00h
        10004a9d 00              ??         00h
        10004a9e 49              ??         49h    I
        10004a9f 8b              ??         8Bh
        10004aa0 80              ??         80h
        10004aa1 68              ??         68h    h
        10004aa2 06              ??         06h
        10004aa3 00              ??         00h
        10004aa4 00              ??         00h
        10004aa5 49              ??         49h    I
        10004aa6 89              ??         89h
        10004aa7 80              ??         80h
        10004aa8 a0              ??         A0h
        10004aa9 4f              ??         4Fh    O
        10004aaa 00              ??         00h
        10004aab 00              ??         00h
        10004aac 49              ??         49h    I
        10004aad 8b              ??         8Bh
        10004aae 80              ??         80h
        10004aaf 70              ??         70h    p
        10004ab0 06              ??         06h
        10004ab1 00              ??         00h
        10004ab2 00              ??         00h
        10004ab3 49              ??         49h    I
        10004ab4 89              ??         89h
        10004ab5 80              ??         80h
        10004ab6 98              ??         98h
        10004ab7 4f              ??         4Fh    O
        10004ab8 00              ??         00h
        10004ab9 00              ??         00h
        10004aba 49              ??         49h    I
        10004abb 8b              ??         8Bh
        10004abc 80              ??         80h
        10004abd 78              ??         78h    x
        10004abe 06              ??         06h
        10004abf 00              ??         00h
        10004ac0 00              ??         00h
        10004ac1 49              ??         49h    I
        10004ac2 89              ??         89h
        10004ac3 80              ??         80h
        10004ac4 90              ??         90h
        10004ac5 4f              ??         4Fh    O
        10004ac6 00              ??         00h
        10004ac7 00              ??         00h
        10004ac8 49              ??         49h    I
        10004ac9 8b              ??         8Bh
        10004aca 80              ??         80h
        10004acb 80              ??         80h
        10004acc 06              ??         06h
        10004acd 00              ??         00h
        10004ace 00              ??         00h
        10004acf 49              ??         49h    I
        10004ad0 89              ??         89h
        10004ad1 80              ??         80h
        10004ad2 88              ??         88h
        10004ad3 4f              ??         4Fh    O
        10004ad4 00              ??         00h
        10004ad5 00              ??         00h
        10004ad6 49              ??         49h    I
        10004ad7 8b              ??         8Bh
        10004ad8 80              ??         80h
        10004ad9 88              ??         88h
        10004ada 06              ??         06h
        10004adb 00              ??         00h
        10004adc 00              ??         00h
        10004add 49              ??         49h    I
        10004ade 89              ??         89h
        10004adf 80              ??         80h
        10004ae0 80              ??         80h
        10004ae1 4f              ??         4Fh    O
        10004ae2 00              ??         00h
        10004ae3 00              ??         00h
        10004ae4 49              ??         49h    I
        10004ae5 8b              ??         8Bh
        10004ae6 80              ??         80h
        10004ae7 90              ??         90h
        10004ae8 06              ??         06h
        10004ae9 00              ??         00h
        10004aea 00              ??         00h
        10004aeb 49              ??         49h    I
        10004aec 89              ??         89h
        10004aed 80              ??         80h
        10004aee 78              ??         78h    x
        10004aef 4f              ??         4Fh    O
        10004af0 00              ??         00h
        10004af1 00              ??         00h
        10004af2 49              ??         49h    I
        10004af3 8b              ??         8Bh
        10004af4 80              ??         80h
        10004af5 98              ??         98h
        10004af6 06              ??         06h
        10004af7 00              ??         00h
        10004af8 00              ??         00h
        10004af9 49              ??         49h    I
        10004afa 89              ??         89h
        10004afb 80              ??         80h
        10004afc 70              ??         70h    p
        10004afd 4f              ??         4Fh    O
        10004afe 00              ??         00h
        10004aff 00              ??         00h
        10004b00 49              ??         49h    I
        10004b01 8b              ??         8Bh
        10004b02 80              ??         80h
        10004b03 a0              ??         A0h
        10004b04 06              ??         06h
        10004b05 00              ??         00h
        10004b06 00              ??         00h
        10004b07 49              ??         49h    I
        10004b08 89              ??         89h
        10004b09 80              ??         80h
        10004b0a 68              ??         68h    h
        10004b0b 4f              ??         4Fh    O
        10004b0c 00              ??         00h
        10004b0d 00              ??         00h
        10004b0e 49              ??         49h    I
        10004b0f 8b              ??         8Bh
        10004b10 80              ??         80h
        10004b11 a8              ??         A8h
        10004b12 06              ??         06h
        10004b13 00              ??         00h
        10004b14 00              ??         00h
        10004b15 49              ??         49h    I
        10004b16 89              ??         89h
        10004b17 80              ??         80h
        10004b18 60              ??         60h    `
        10004b19 4f              ??         4Fh    O
        10004b1a 00              ??         00h
        10004b1b 00              ??         00h
        10004b1c 49              ??         49h    I
        10004b1d 8b              ??         8Bh
        10004b1e 80              ??         80h
        10004b1f b0              ??         B0h
        10004b20 06              ??         06h
        10004b21 00              ??         00h
        10004b22 00              ??         00h
        10004b23 49              ??         49h    I
        10004b24 89              ??         89h
        10004b25 80              ??         80h
        10004b26 58              ??         58h    X
        10004b27 4f              ??         4Fh    O
        10004b28 00              ??         00h
        10004b29 00              ??         00h
        10004b2a 49              ??         49h    I
        10004b2b 8b              ??         8Bh
        10004b2c 80              ??         80h
        10004b2d b8              ??         B8h
        10004b2e 06              ??         06h
        10004b2f 00              ??         00h
        10004b30 00              ??         00h
        10004b31 49              ??         49h    I
        10004b32 89              ??         89h
        10004b33 80              ??         80h
        10004b34 50              ??         50h    P
        10004b35 4f              ??         4Fh    O
        10004b36 00              ??         00h
        10004b37 00              ??         00h
        10004b38 41              ??         41h    A
        10004b39 0f              ??         0Fh
        10004b3a b7              ??         B7h
        10004b3b 80              ??         80h
        10004b3c e4              ??         E4h
        10004b3d 06              ??         06h
        10004b3e 00              ??         00h
        10004b3f 00              ??         00h
        10004b40 49              ??         49h    I
        10004b41 8b              ??         8Bh
        10004b42 90              ??         90h
        10004b43 d8              ??         D8h
        10004b44 07              ??         07h
        10004b45 00              ??         00h
        10004b46 00              ??         00h
        10004b47 83              ??         83h
        10004b48 c8              ??         C8h
        10004b49 03              ??         03h
        10004b4a 66              ??         66h    f
        10004b4b 41              ??         41h    A
        10004b4c 89              ??         89h
        10004b4d 80              ??         80h
        10004b4e e0              ??         E0h
        10004b4f 4f              ??         4Fh    O
        10004b50 00              ??         00h
        10004b51 00              ??         00h
        10004b52 41              ??         41h    A
        10004b53 0f              ??         0Fh
        10004b54 b7              ??         B7h
        10004b55 80              ??         80h
        10004b56 f8              ??         F8h
        10004b57 06              ??         06h
        10004b58 00              ??         00h
        10004b59 00              ??         00h
        10004b5a 83              ??         83h
        10004b5b c8              ??         C8h
        10004b5c 03              ??         03h
        10004b5d 66              ??         66h    f
        10004b5e 41              ??         41h    A
        10004b5f 89              ??         89h
        10004b60 80              ??         80h
        10004b61 f8              ??         F8h
        10004b62 4f              ??         4Fh    O
        10004b63 00              ??         00h
        10004b64 00              ??         00h
        10004b65 41              ??         41h    A
        10004b66 0f              ??         0Fh
        10004b67 b7              ??         B7h
        10004b68 80              ??         80h
        10004b69 0c              ??         0Ch
        10004b6a 07              ??         07h
        10004b6b 00              ??         00h
        10004b6c 00              ??         00h
        10004b6d 83              ??         83h
        10004b6e c8              ??         C8h
        10004b6f 03              ??         03h
        10004b70 66              ??         66h    f
        10004b71 41              ??         41h    A
        10004b72 89              ??         89h
        10004b73 80              ??         80h
        10004b74 48              ??         48h    H
        10004b75 4f              ??         4Fh    O
        10004b76 00              ??         00h
        10004b77 00              ??         00h
        10004b78 41              ??         41h    A
        10004b79 0f              ??         0Fh
        10004b7a b7              ??         B7h
        10004b7b 80              ??         80h
        10004b7c d0              ??         D0h
        10004b7d 06              ??         06h
        10004b7e 00              ??         00h
        10004b7f 00              ??         00h
        10004b80 83              ??         83h
        10004b81 c8              ??         C8h
        10004b82 03              ??         03h
        10004b83 66              ??         66h    f
        10004b84 41              ??         41h    A
        10004b85 89              ??         89h
        10004b86 80              ??         80h
        10004b87 40              ??         40h    @
        10004b88 4f              ??         4Fh    O
        10004b89 00              ??         00h
        10004b8a 00              ??         00h
        10004b8b 41              ??         41h    A
        10004b8c 0f              ??         0Fh
        10004b8d b7              ??         B7h
        10004b8e 80              ??         80h
        10004b8f 20              ??         20h     
        10004b90 07              ??         07h
        10004b91 00              ??         00h
        10004b92 00              ??         00h
        10004b93 83              ??         83h
        10004b94 c8              ??         C8h
        10004b95 03              ??         03h
        10004b96 66              ??         66h    f
        10004b97 41              ??         41h    A
        10004b98 89              ??         89h
        10004b99 80              ??         80h
        10004b9a 38              ??         38h    8
        10004b9b 4f              ??         4Fh    O
        10004b9c 00              ??         00h
        10004b9d 00              ??         00h
        10004b9e 41              ??         41h    A
        10004b9f 0f              ??         0Fh
        10004ba0 b7              ??         B7h
        10004ba1 80              ??         80h
        10004ba2 34              ??         34h    4
        10004ba3 07              ??         07h
        10004ba4 00              ??         00h
        10004ba5 00              ??         00h
        10004ba6 83              ??         83h
        10004ba7 c8              ??         C8h
        10004ba8 03              ??         03h
        10004ba9 66              ??         66h    f
        10004baa 41              ??         41h    A
        10004bab 89              ??         89h
        10004bac 80              ??         80h
        10004bad 30              ??         30h    0
        10004bae 4f              ??         4Fh    O
        10004baf 00              ??         00h
        10004bb0 00              ??         00h
        10004bb1 49              ??         49h    I
        10004bb2 8b              ??         8Bh
        10004bb3 80              ??         80h
        10004bb4 c0              ??         C0h
        10004bb5 06              ??         06h
        10004bb6 00              ??         00h
        10004bb7 00              ??         00h
        10004bb8 49              ??         49h    I
        10004bb9 89              ??         89h
        10004bba 80              ??         80h
        10004bbb d8              ??         D8h
        10004bbc 4f              ??         4Fh    O
        10004bbd 00              ??         00h
        10004bbe 00              ??         00h
        10004bbf 49              ??         49h    I
        10004bc0 8b              ??         8Bh
        10004bc1 80              ??         80h
        10004bc2 c8              ??         C8h
        10004bc3 06              ??         06h
        10004bc4 00              ??         00h
        10004bc5 00              ??         00h
        10004bc6 48              ??         48h    H
        10004bc7 25              ??         25h    %
        10004bc8 fd              ??         FDh
        10004bc9 cd              ??         CDh
        10004bca e5              ??         E5h
        10004bcb ff              ??         FFh
        10004bcc 48              ??         48h    H
        10004bcd 0d              ??         0Dh
        10004bce 02              ??         02h
        10004bcf 02              ??         02h
        10004bd0 00              ??         00h
        10004bd1 00              ??         00h
        10004bd2 49              ??         49h    I
        10004bd3 89              ??         89h
        10004bd4 80              ??         80h
        10004bd5 e8              ??         E8h
        10004bd6 4f              ??         4Fh    O
        10004bd7 00              ??         00h
        10004bd8 00              ??         00h
        10004bd9 89              ??         89h
        10004bda d0              ??         D0h
        10004bdb 48              ??         48h    H
        10004bdc c1              ??         C1h
        10004bdd ea              ??         EAh
        10004bde 20              ??         20h     
        10004bdf 0f              ??         0Fh
        10004be0 30              ??         30h    0
        10004be1 49              ??         49h    I
        10004be2 8b              ??         8Bh
        10004be3 90              ??         90h
        10004be4 e0              ??         E0h
        10004be5 07              ??         07h
        10004be6 00              ??         00h
        10004be7 00              ??         00h
        10004be8 48              ??         48h    H
        10004be9 83              ??         83h
        10004bea c1              ??         C1h
        10004beb 01              ??         01h
        10004bec 89              ??         89h
        10004bed d0              ??         D0h
        10004bee 48              ??         48h    H
        10004bef c1              ??         C1h
        10004bf0 ea              ??         EAh
        10004bf1 20              ??         20h     
        10004bf2 0f              ??         0Fh
        10004bf3 30              ??         30h    0
        10004bf4 49              ??         49h    I
        10004bf5 8b              ??         8Bh
        10004bf6 80              ??         80h
        10004bf7 a8              ??         A8h
        10004bf8 00              ??         00h
        10004bf9 00              ??         00h
        10004bfa 00              ??         00h
        10004bfb 49              ??         49h    I
        10004bfc 8d              ??         8Dh
        10004bfd 90              ??         90h
        10004bfe 30              ??         30h    0
        10004bff 4f              ??         4Fh    O
        10004c00 00              ??         00h
        10004c01 00              ??         00h
        10004c02 4c              ??         4Ch    L
        10004c03 89              ??         89h
        10004c04 c1              ??         C1h
        10004c05 48              ??         48h    H
        10004c06 ff              ??         FFh
        10004c07 e0              ??         E0h
        10004c08 0f              ??         0Fh
        10004c09 1f              ??         1Fh
        10004c0a 84              ??         84h
        10004c0b 00              ??         00h
        10004c0c 00              ??         00h
        10004c0d 00              ??         00h
        10004c0e 00              ??         00h
        10004c0f 00              ??         00h
        10004c10 48              ??         48h    H
        10004c11 25              ??         25h    %
        10004c12 ff              ??         FFh
        10004c13 ff              ??         FFh
        10004c14 fb              ??         FBh
        10004c15 ff              ??         FFh
        10004c16 48              ??         48h    H
        10004c17 83              ??         83h
        10004c18 c8              ??         C8h
        10004c19 0a              ??         0Ah
        10004c1a e9              ??         E9h
        10004c1b fe              ??         FEh
        10004c1c fd              ??         FDh
        10004c1d ff              ??         FFh
        10004c1e ff              ??         FFh
        10004c1f 90              ??         90h
        10004c20 ff              ??         FFh
        10004c21 ff              ??         FFh
        10004c22 ff              ??         FFh
        10004c23 ff              ??         FFh
        10004c24 ff              ??         FFh
        10004c25 ff              ??         FFh
        10004c26 ff              ??         FFh
        10004c27 ff              ??         FFh
        10004c28 00              ??         00h
        10004c29 00              ??         00h
        10004c2a 00              ??         00h
        10004c2b 00              ??         00h
        10004c2c 00              ??         00h
        10004c2d 00              ??         00h
        10004c2e 00              ??         00h
        10004c2f 00              ??         00h
        10004c30 ff              ??         FFh
        10004c31 ff              ??         FFh
        10004c32 ff              ??         FFh
        10004c33 ff              ??         FFh
        10004c34 ff              ??         FFh
        10004c35 ff              ??         FFh
        10004c36 ff              ??         FFh
        10004c37 ff              ??         FFh
        10004c38 00              ??         00h
        10004c39 00              ??         00h
        10004c3a 00              ??         00h
        10004c3b 00              ??         00h
        10004c3c 00              ??         00h
        10004c3d 00              ??         00h
        10004c3e 00              ??         00h
        10004c3f 00              ??         00h
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             longlong __fastcall FUN_10004c40(longlong param_1, ulong
             longlong          RAX:8          <RETURN>
             longlong          RCX:8          param_1
             ulonglong         RDX:8          param_2
             int               R8D:4          param_3
             undefined8        Stack[-0x30]:8 local_30                                XREF[4]:     10004d40(W), 
                                                                                                   10004e14(*), 
                                                                                                   10004e29(R), 
                                                                                                   10004e40(*)  
             undefined8        Stack[-0x38]:8 local_38                                XREF[4]:     10004ce3(W), 
                                                                                                   10004dd4(*), 
                                                                                                   10004de5(R), 
                                                                                                   10004dfc(*)  
             undefined8        Stack[-0x40]:8 local_40                                XREF[3]:     10004c85(W), 
                                                                                                   10004da2(*), 
                                                                                                   10004db0(*)  
                             FUN_10004c40                                    XREF[7]:     FUN_10004e50:10004f6c(c), 
                                                                                          FUN_10005090:100050ca(c), 
                                                                                          FUN_10005290:100052a6(c), 
                                                                                          FUN_10005470:100054e8(c), 
                                                                                          FUN_100055a0:100055df(c), 
                                                                                          FUN_10005740:1000574b(c), 
                                                                                          10008144(*)  
        10004c40 41 54           PUSH       R12
        10004c42 55              PUSH       RBP
        10004c43 57              PUSH       RDI
        10004c44 56              PUSH       RSI
        10004c45 53              PUSH       RBX
        10004c46 48 83 ec 40     SUB        RSP,0x40
        10004c4a 48 89 d0        MOV        RAX,param_2
        10004c4d 48 89 d6        MOV        RSI,param_2
        10004c50 48 89 d3        MOV        RBX,param_2
        10004c53 48 c1 e8 24     SHR        RAX,0x24
        10004c57 48 c1 ee 1e     SHR        RSI,0x1e
        10004c5b 48 89 cf        MOV        RDI,param_1
        10004c5e 25 f8 0f        AND        EAX,0xff8
                 00 00
        10004c63 81 e6 ff        AND        ESI,0x1ff
                 01 00 00
        10004c69 44 89 c5        MOV        EBP,param_3
        10004c6c 4c 8d a4        LEA        R12,[param_1 + RAX*0x1 + 0x1000]
                 01 00 10 
                 00 00
        10004c74 49 8b 14 24     MOV        param_2,qword ptr [R12]
        10004c78 f6 c2 01        TEST       param_2,0x1
        10004c7b 0f 84 0f        JZ         LAB_10004d90
                 01 00 00
        10004c81 48 c1 ea 0c     SHR        param_2,0xc
        10004c85 48 89 54        MOV        qword ptr [RSP + local_40],param_2
                 24 28
                             LAB_10004c8a                                    XREF[1]:     10004dc4(j)  
        10004c8a 48 89 d0        MOV        RAX,param_2
        10004c8d 48 8b 8f        MOV        param_1,qword ptr [RDI + 0xd0]
                 d0 00 00 00
        10004c94 48 c1 e8 0d     SHR        RAX,0xd
        10004c98 31 d0           XOR        EAX,param_2
        10004c9a 25 ff 1f        AND        EAX,0x1fff
                 00 00
        10004c9f 48 8b 44        MOV        RAX,qword ptr [param_1 + RAX*0x8 + 0x30]
                 c1 30
        10004ca4 48 85 c0        TEST       RAX,RAX
        10004ca7 75 13           JNZ        LAB_10004cbc
        10004ca9 e9 e7 00        JMP        LAB_10004d95
                 00 00
        10004cae 66              ??         66h    f
        10004caf 90              ??         90h
                             LAB_10004cb0                                    XREF[1]:     10004cc0(j)  
        10004cb0 48 8b 00        MOV        RAX,qword ptr [RAX]
        10004cb3 48 85 c0        TEST       RAX,RAX
        10004cb6 0f 84 d9        JZ         LAB_10004d95
                 00 00 00
                             LAB_10004cbc                                    XREF[1]:     10004ca7(j)  
        10004cbc 48 39 50 e8     CMP        qword ptr [RAX + -0x18],param_2
        10004cc0 75 ee           JNZ        LAB_10004cb0
        10004cc2 48 8b 40 d0     MOV        RAX,qword ptr [RAX + -0x30]
        10004cc6 48 85 c0        TEST       RAX,RAX
        10004cc9 0f 84 c6        JZ         LAB_10004d95
                 00 00 00
        10004ccf 48 8d 34 f0     LEA        RSI,[RAX + RSI*0x8]
        10004cd3 48 8b 16        MOV        param_2,qword ptr [RSI]
        10004cd6 f6 c2 01        TEST       param_2,0x1
        10004cd9 0f 84 f1        JZ         LAB_10004dd0
                 00 00 00
        10004cdf 48 c1 ea 0c     SHR        param_2,0xc
        10004ce3 48 89 54        MOV        qword ptr [RSP + local_38],param_2
                 24 30
                             LAB_10004ce8                                    XREF[1]:     10004e01(j)  
        10004ce8 48 89 d0        MOV        RAX,param_2
        10004ceb 48 c1 e8 0d     SHR        RAX,0xd
        10004cef 31 d0           XOR        EAX,param_2
        10004cf1 25 ff 1f        AND        EAX,0x1fff
                 00 00
        10004cf6 48 8b 44        MOV        RAX,qword ptr [param_1 + RAX*0x8 + 0x30]
                 c1 30
        10004cfb 48 85 c0        TEST       RAX,RAX
        10004cfe 75 11           JNZ        LAB_10004d11
        10004d00 e9 90 00        JMP        LAB_10004d95
                 00 00
                             LAB_10004d05                                    XREF[1]:     10004d15(j)  
        10004d05 48 8b 00        MOV        RAX,qword ptr [RAX]
        10004d08 48 85 c0        TEST       RAX,RAX
        10004d0b 0f 84 84        JZ         LAB_10004d95
                 00 00 00
                             LAB_10004d11                                    XREF[1]:     10004cfe(j)  
        10004d11 48 39 50 e8     CMP        qword ptr [RAX + -0x18],param_2
        10004d15 75 ee           JNZ        LAB_10004d05
        10004d17 48 8b 40 d0     MOV        RAX,qword ptr [RAX + -0x30]
        10004d1b 48 85 c0        TEST       RAX,RAX
        10004d1e 74 75           JZ         LAB_10004d95
        10004d20 48 89 de        MOV        RSI,RBX
        10004d23 48 c1 ee 12     SHR        RSI,0x12
        10004d27 81 e6 f8        AND        ESI,0xff8
                 0f 00 00
        10004d2d 48 01 c6        ADD        RSI,RAX
        10004d30 48 8b 16        MOV        param_2,qword ptr [RSI]
        10004d33 f6 c2 01        TEST       param_2,0x1
        10004d36 0f 84 d4        JZ         LAB_10004e10
                 00 00 00
        10004d3c 48 c1 ea 0c     SHR        param_2,0xc
        10004d40 48 89 54        MOV        qword ptr [RSP + local_30],param_2
                 24 38
                             LAB_10004d45                                    XREF[1]:     10004e45(j)  
        10004d45 48 89 d0        MOV        RAX,param_2
        10004d48 48 c1 e8 0d     SHR        RAX,0xd
        10004d4c 31 d0           XOR        EAX,param_2
        10004d4e 25 ff 1f        AND        EAX,0x1fff
                 00 00
        10004d53 48 8b 44        MOV        RAX,qword ptr [param_1 + RAX*0x8 + 0x30]
                 c1 30
        10004d58 48 85 c0        TEST       RAX,RAX
        10004d5b 75 0b           JNZ        LAB_10004d68
        10004d5d eb 36           JMP        LAB_10004d95
        10004d5f 90              ??         90h
                             LAB_10004d60                                    XREF[1]:     10004d6c(j)  
        10004d60 48 8b 00        MOV        RAX,qword ptr [RAX]
        10004d63 48 85 c0        TEST       RAX,RAX
        10004d66 74 2d           JZ         LAB_10004d95
                             LAB_10004d68                                    XREF[1]:     10004d5b(j)  
        10004d68 48 39 50 e8     CMP        qword ptr [RAX + -0x18],param_2
        10004d6c 75 f2           JNZ        LAB_10004d60
        10004d6e 48 8b 40 d0     MOV        RAX,qword ptr [RAX + -0x30]
        10004d72 48 85 c0        TEST       RAX,RAX
        10004d75 74 1e           JZ         LAB_10004d95
        10004d77 48 c1 eb 09     SHR        RBX,0x9
        10004d7b 81 e3 f8        AND        EBX,0xff8
                 0f 00 00
        10004d81 48 01 d8        ADD        RAX,RBX
        10004d84 48 83 c4 40     ADD        RSP,0x40
        10004d88 5b              POP        RBX
        10004d89 5e              POP        RSI
        10004d8a 5f              POP        RDI
        10004d8b 5d              POP        RBP
        10004d8c 41 5c           POP        R12
        10004d8e c3              RET
        10004d8f 90              ??         90h
                             LAB_10004d90                                    XREF[1]:     10004c7b(j)  
        10004d90 45 85 c0        TEST       param_3,param_3
        10004d93 75 0d           JNZ        LAB_10004da2
                             LAB_10004d95                                    XREF[14]:    10004ca9(j), 10004cb6(j), 
                                                                                          10004cc9(j), 10004d00(j), 
                                                                                          10004d0b(j), 10004d1e(j), 
                                                                                          10004d5d(j), 10004d66(j), 
                                                                                          10004d75(j), 10004dae(j), 
                                                                                          10004dd2(j), 10004de3(j), 
                                                                                          10004e12(j), 10004e23(j)  
        10004d95 31 c0           XOR        EAX,EAX
        10004d97 48 83 c4 40     ADD        RSP,0x40
        10004d9b 5b              POP        RBX
        10004d9c 5e              POP        RSI
        10004d9d 5f              POP        RDI
        10004d9e 5d              POP        RBP
        10004d9f 41 5c           POP        R12
        10004da1 c3              RET
                             LAB_10004da2                                    XREF[1]:     10004d93(j)  
        10004da2 48 8d 54        LEA        param_2=>local_40,[RSP + 0x28]
                 24 28
        10004da7 e8 64 02        CALL       FUN_10005010                                     undefined8 FUN_10005010(longlong
                 00 00
        10004dac 85 c0           TEST       EAX,EAX
        10004dae 78 e5           JS         LAB_10004d95
        10004db0 48 8b 54        MOV        param_2=>local_40,qword ptr [RSP + 0x28]
                 24 28
        10004db5 48 89 d0        MOV        RAX,param_2
        10004db8 48 c1 e0 0c     SHL        RAX,0xc
        10004dbc 48 83 c8 07     OR         RAX,0x7
        10004dc0 49 89 04 24     MOV        qword ptr [R12],RAX
        10004dc4 e9 c1 fe        JMP        LAB_10004c8a
                 ff ff
        10004dc9 0f              ??         0Fh
        10004dca 1f              ??         1Fh
        10004dcb 80              ??         80h
        10004dcc 00              ??         00h
        10004dcd 00              ??         00h
        10004dce 00              ??         00h
        10004dcf 00              ??         00h
                             LAB_10004dd0                                    XREF[1]:     10004cd9(j)  
        10004dd0 85 ed           TEST       EBP,EBP
        10004dd2 74 c1           JZ         LAB_10004d95
        10004dd4 48 8d 54        LEA        param_2=>local_38,[RSP + 0x30]
                 24 30
        10004dd9 48 89 f9        MOV        param_1,RDI
        10004ddc e8 2f 02        CALL       FUN_10005010                                     undefined8 FUN_10005010(longlong
                 00 00
        10004de1 85 c0           TEST       EAX,EAX
        10004de3 78 b0           JS         LAB_10004d95
        10004de5 48 8b 44        MOV        RAX,qword ptr [RSP + local_38]
                 24 30
        10004dea 48 8b 8f        MOV        param_1,qword ptr [RDI + 0xd0]
                 d0 00 00 00
        10004df1 48 c1 e0 0c     SHL        RAX,0xc
        10004df5 48 83 c8 07     OR         RAX,0x7
        10004df9 48 89 06        MOV        qword ptr [RSI],RAX
        10004dfc 48 8b 54        MOV        param_2=>local_38,qword ptr [RSP + 0x30]
                 24 30
        10004e01 e9 e2 fe        JMP        LAB_10004ce8
                 ff ff
        10004e06 66              ??         66h    f
        10004e07 2e              ??         2Eh    .
        10004e08 0f              ??         0Fh
        10004e09 1f              ??         1Fh
        10004e0a 84              ??         84h
        10004e0b 00              ??         00h
        10004e0c 00              ??         00h
        10004e0d 00              ??         00h
        10004e0e 00              ??         00h
        10004e0f 00              ??         00h
                             LAB_10004e10                                    XREF[1]:     10004d36(j)  
        10004e10 85 ed           TEST       EBP,EBP
        10004e12 74 81           JZ         LAB_10004d95
        10004e14 48 8d 54        LEA        param_2=>local_30,[RSP + 0x38]
                 24 38
        10004e19 48 89 f9        MOV        param_1,RDI
        10004e1c e8 ef 01        CALL       FUN_10005010                                     undefined8 FUN_10005010(longlong
                 00 00
        10004e21 85 c0           TEST       EAX,EAX
        10004e23 0f 88 6c        JS         LAB_10004d95
                 ff ff ff
        10004e29 48 8b 44        MOV        RAX,qword ptr [RSP + local_30]
                 24 38
        10004e2e 48 8b 8f        MOV        param_1,qword ptr [RDI + 0xd0]
                 d0 00 00 00
        10004e35 48 c1 e0 0c     SHL        RAX,0xc
        10004e39 48 83 c8 07     OR         RAX,0x7
        10004e3d 48 89 06        MOV        qword ptr [RSI],RAX
        10004e40 48 8b 54        MOV        param_2=>local_30,qword ptr [RSP + 0x38]
                 24 38
        10004e45 e9 fb fe        JMP        LAB_10004d45
                 ff ff
                             LAB_10004e4a                                    XREF[1]:     10008148(*)  
        10004e4a 66 0f 1f        NOP        word ptr [RAX + RAX*0x1]
                 44 00 00
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             undefined8 __fastcall FUN_10004e50(longlong param_1, lon
             undefined8        RAX:8          <RETURN>
             longlong          RCX:8          param_1
             longlong *        RDX:8          param_2
             longlong *        R8:8           param_3
             longlong *        R9:8           param_4
             longlong *        Stack[0x28]:8  param_5                                 XREF[1]:     10004e67(R)  
             int               Stack[0x30]:4  param_6                                 XREF[1]:     10004ecd(R)  
             undefined8        Stack[-0x50]:8 local_50                                XREF[4]:     10004f53(W), 
                                                                                                   10004f74(R), 
                                                                                                   10004f86(W), 
                                                                                                   10004fbe(R)  
                             FUN_10004e50                                    XREF[3]:     FUN_10005010:1000505a(c), 
                                                                                          FUN_100052f0:10005342(c), 
                                                                                          10008150(*)  
        10004e50 41 57           PUSH       R15
        10004e52 41 56           PUSH       R14
        10004e54 41 55           PUSH       R13
        10004e56 41 54           PUSH       R12
        10004e58 55              PUSH       RBP
        10004e59 57              PUSH       RDI
        10004e5a 56              PUSH       RSI
        10004e5b 53              PUSH       RBX
        10004e5c 48 83 ec 38     SUB        RSP,0x38
        10004e60 48 8b b1        MOV        RSI,qword ptr [param_1 + 0xd0]
                 d0 00 00 00
        10004e67 4c 8b a4        MOV        R12,qword ptr [RSP + param_5]
                 24 a0 00 
                 00 00
        10004e6f 48 89 d0        MOV        RAX,param_2
        10004e72 49 89 d6        MOV        R14,param_2
        10004e75 4d 89 c7        MOV        R15,param_3
        10004e78 48 c1 e8 0d     SHR        RAX,0xd
        10004e7c 31 d0           XOR        EAX,param_2
        10004e7e 4c 8d 6e 20     LEA        R13,[RSI + 0x20]
        10004e82 25 ff 1f        AND        EAX,0x1fff
                 00 00
        10004e87 89 c5           MOV        EBP,EAX
        10004e89 48 8b 46 20     MOV        RAX,qword ptr [RSI + 0x20]
        10004e8d 49 39 c5        CMP        R13,RAX
        10004e90 0f 84 ba        JZ         LAB_10004f50
                 00 00 00
        10004e96 4c 8b 68 08     MOV        R13,qword ptr [RAX + 0x8]
        10004e9a 48 8d 58 e0     LEA        RBX,[RAX + -0x20]
                             LAB_10004e9e                                    XREF[1]:     10004ffa(j)  
        10004e9e 48 63 c5        MOVSXD     RAX,EBP
        10004ea1 4c 89 3b        MOV        qword ptr [RBX],R15
        10004ea4 4c 89 63 08     MOV        qword ptr [RBX + 0x8],R12
        10004ea8 48 8d 0c c6     LEA        param_1,[RSI + RAX*0x8]
        10004eac 4c 89 4b 10     MOV        qword ptr [RBX + 0x10],param_4
        10004eb0 4c 89 73 18     MOV        qword ptr [RBX + 0x18],R14
        10004eb4 4c 8d 43 30     LEA        param_3,[RBX + 0x30]
        10004eb8 48 8b 51 30     MOV        param_2,qword ptr [param_1 + 0x30]
        10004ebc 48 85 d2        TEST       param_2,param_2
        10004ebf 48 89 53 30     MOV        qword ptr [RBX + 0x30],param_2
        10004ec3 74 04           JZ         LAB_10004ec9
        10004ec5 4c 89 42 08     MOV        qword ptr [param_2 + 0x8],param_3
                             LAB_10004ec9                                    XREF[1]:     10004ec3(j)  
        10004ec9 4c 89 41 30     MOV        qword ptr [param_1 + 0x30],param_3
        10004ecd 8b 8c 24        MOV        param_1,dword ptr [RSP + param_6]
                 a8 00 00 00
        10004ed4 48 8d 44        LEA        RAX,[RSI + RAX*0x8 + 0x30]
                 c6 30
        10004ed9 48 8b 53 20     MOV        param_2,qword ptr [RBX + 0x20]
        10004edd 48 89 43 38     MOV        qword ptr [RBX + 0x38],RAX
        10004ee1 48 8d 43 20     LEA        RAX,[RBX + 0x20]
        10004ee5 85 c9           TEST       param_1,param_1
        10004ee7 75 37           JNZ        LAB_10004f20
        10004ee9 4c 89 6a 08     MOV        qword ptr [param_2 + 0x8],R13
        10004eed 49 89 55 00     MOV        qword ptr [R13],param_2
        10004ef1 48 83 c6 10     ADD        RSI,0x10
        10004ef5 48 8b 56 08     MOV        param_2,qword ptr [RSI + 0x8]
        10004ef9 48 89 46 08     MOV        qword ptr [RSI + 0x8],RAX
        10004efd 48 89 73 20     MOV        qword ptr [RBX + 0x20],RSI
        10004f01 48 89 53 28     MOV        qword ptr [RBX + 0x28],param_2
        10004f05 48 89 02        MOV        qword ptr [param_2],RAX
        10004f08 31 c0           XOR        EAX,EAX
                             LAB_10004f0a                                    XREF[2]:     10004f45(j), 10005004(j)  
        10004f0a 48 83 c4 38     ADD        RSP,0x38
        10004f0e 5b              POP        RBX
        10004f0f 5e              POP        RSI
        10004f10 5f              POP        RDI
        10004f11 5d              POP        RBP
        10004f12 41 5c           POP        R12
        10004f14 41 5d           POP        R13
        10004f16 41 5e           POP        R14
        10004f18 41 5f           POP        R15
        10004f1a c3              RET
        10004f1b 0f              ??         0Fh
        10004f1c 1f              ??         1Fh
        10004f1d 44              ??         44h    D
        10004f1e 00              ??         00h
        10004f1f 00              ??         00h
                             LAB_10004f20                                    XREF[1]:     10004ee7(j)  
        10004f20 49 83 cc 01     OR         R12,0x1
        10004f24 4c 89 63 08     MOV        qword ptr [RBX + 0x8],R12
        10004f28 4c 89 6a 08     MOV        qword ptr [param_2 + 0x8],R13
        10004f2c 49 89 55 00     MOV        qword ptr [R13],param_2
        10004f30 48 8b 56 08     MOV        param_2,qword ptr [RSI + 0x8]
        10004f34 48 89 46 08     MOV        qword ptr [RSI + 0x8],RAX
        10004f38 48 89 73 20     MOV        qword ptr [RBX + 0x20],RSI
        10004f3c 48 89 53 28     MOV        qword ptr [RBX + 0x28],param_2
        10004f40 48 89 02        MOV        qword ptr [param_2],RAX
        10004f43 31 c0           XOR        EAX,EAX
        10004f45 eb c3           JMP        LAB_10004f0a
        10004f47 66              ??         66h    f
        10004f48 0f              ??         0Fh
        10004f49 1f              ??         1Fh
        10004f4a 84              ??         84h
        10004f4b 00              ??         00h
        10004f4c 00              ??         00h
        10004f4d 00              ??         00h
        10004f4e 00              ??         00h
        10004f4f 00              ??         00h
                             LAB_10004f50                                    XREF[1]:     10004e90(j)  
        10004f50 48 8b 3e        MOV        RDI,qword ptr [RSI]
        10004f53 4c 89 4c        MOV        qword ptr [RSP + local_50],param_4
                 24 28
        10004f58 48 39 fe        CMP        RSI,RDI
        10004f5b 0f 84 9e        JZ         LAB_10004fff
                 00 00 00
        10004f61 48 8b 57 e8     MOV        param_2,qword ptr [RDI + -0x18]
        10004f65 45 31 c0        XOR        param_3,param_3
        10004f68 48 8d 5f e0     LEA        RBX,[RDI + -0x20]
        10004f6c e8 cf fc        CALL       FUN_10004c40                                     longlong FUN_10004c40(longlong p
                 ff ff
        10004f71 48 85 c0        TEST       RAX,RAX
        10004f74 4c 8b 4c        MOV        param_4,qword ptr [RSP + local_50]
                 24 28
        10004f79 74 07           JZ         LAB_10004f82
        10004f7b 48 c7 00        MOV        qword ptr [RAX],0x0
                 00 00 00 00
                             LAB_10004f82                                    XREF[1]:     10004f79(j)  
        10004f82 48 8b 4f e0     MOV        param_1,qword ptr [RDI + -0x20]
        10004f86 4c 89 4c        MOV        qword ptr [RSP + local_50],param_4
                 24 28
        10004f8b e8 40 c2        CALL       FUN_100011d0                                     undefined FUN_100011d0(longlong 
                 ff ff
        10004f90 48 8b 47 10     MOV        RAX,qword ptr [RDI + 0x10]
        10004f94 48 8b 57 18     MOV        param_2,qword ptr [RDI + 0x18]
        10004f98 48 c7 47        MOV        qword ptr [RDI + -0x20],0x0
                 e0 00 00 
                 00 00
        10004fa0 48 c7 47        MOV        qword ptr [RDI + -0x18],0x0
                 e8 00 00 
                 00 00
        10004fa8 48 c7 47        MOV        qword ptr [RDI + -0x10],0x0
                 f0 00 00 
                 00 00
        10004fb0 48 c7 47        MOV        qword ptr [RDI + -0x8],-0x1
                 f8 ff ff 
                 ff ff
        10004fb8 48 85 c0        TEST       RAX,RAX
        10004fbb 48 89 02        MOV        qword ptr [param_2],RAX
        10004fbe 4c 8b 4c        MOV        param_4,qword ptr [RSP + local_50]
                 24 28
        10004fc3 74 04           JZ         LAB_10004fc9
        10004fc5 48 89 50 08     MOV        qword ptr [RAX + 0x8],param_2
                             LAB_10004fc9                                    XREF[1]:     10004fc3(j)  
        10004fc9 48 8b 47 08     MOV        RAX,qword ptr [RDI + 0x8]
        10004fcd 48 8b 17        MOV        param_2,qword ptr [RDI]
        10004fd0 48 c7 47        MOV        qword ptr [RDI + 0x10],0x0
                 10 00 00 
                 00 00
        10004fd8 48 c7 47        MOV        qword ptr [RDI + 0x18],0x0
                 18 00 00 
                 00 00
        10004fe0 48 89 42 08     MOV        qword ptr [param_2 + 0x8],RAX
        10004fe4 48 89 10        MOV        qword ptr [RAX],param_2
        10004fe7 48 8b 46 20     MOV        RAX,qword ptr [RSI + 0x20]
        10004feb 48 89 78 08     MOV        qword ptr [RAX + 0x8],RDI
        10004fef 48 89 07        MOV        qword ptr [RDI],RAX
        10004ff2 4c 89 6f 08     MOV        qword ptr [RDI + 0x8],R13
        10004ff6 48 89 7e 20     MOV        qword ptr [RSI + 0x20],RDI
        10004ffa e9 9f fe        JMP        LAB_10004e9e
                 ff ff
                             LAB_10004fff+1                                  XREF[1,1]:   10004f5b(j), 
                             LAB_10004fff                                                 FUN_10001ad0:10001d93(*)  
        10004fff b8 ff ff        MOV        EAX,0xffffffff
                 ff ff
        10005004 e9 01 ff        JMP        LAB_10004f0a
                 ff ff
                             LAB_10005009                                    XREF[1]:     10008154(*)  
        10005009 0f 1f 80        NOP        dword ptr [RAX]
                 00 00 00 00
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             undefined8 __fastcall FUN_10005010(longlong param_1, lon
             undefined8        RAX:8          <RETURN>
             longlong          RCX:8          param_1
             longlong * *      RDX:8          param_2
             undefined8        Stack[-0x20]:8 local_20                                XREF[3]:     1000501a(*), 
                                                                                                   10005039(R), 
                                                                                                   1000507c(R)  
             undefined8        Stack[-0x28]:8 local_28                                XREF[3]:     1000501f(*), 
                                                                                                   1000503e(*), 
                                                                                                   10005063(R)  
             undefined4        Stack[-0x30]:4 local_30                                XREF[1]:     10005046(W)  
             undefined8        Stack[-0x38]:8 local_38                                XREF[1]:     1000504e(W)  
                             FUN_10005010                                    XREF[4]:     FUN_10004c40:10004da7(c), 
                                                                                          FUN_10004c40:10004ddc(c), 
                                                                                          FUN_10004c40:10004e1c(c), 
                                                                                          1000815c(*)  
        10005010 57              PUSH       RDI
        10005011 56              PUSH       RSI
        10005012 53              PUSH       RBX
        10005013 48 83 ec 40     SUB        RSP,0x40
        10005017 48 89 d7        MOV        RDI,param_2
        1000501a 4c 8d 44        LEA        R8=>local_20,[RSP + 0x38]
                 24 38
        1000501f 48 8d 54        LEA        param_2=>local_28,[RSP + 0x30]
                 24 30
        10005024 48 89 ce        MOV        RSI,param_1
        10005027 b9 01 00        MOV        param_1,0x1
                 00 00
        1000502c e8 6f c2        CALL       FUN_100012a0                                     void * FUN_100012a0(int param_1,
                 ff ff
        10005031 48 85 c0        TEST       RAX,RAX
        10005034 48 89 c3        MOV        RBX,RAX
        10005037 74 3c           JZ         LAB_10005075
        10005039 4c 8b 4c        MOV        R9,qword ptr [RSP + local_20]
                 24 38
        1000503e 48 8b 54        MOV        param_2=>local_28,qword ptr [RSP + 0x30]
                 24 30
        10005043 49 89 c0        MOV        R8,RAX
        10005046 c7 44 24        MOV        dword ptr [RSP + local_30],0x0
                 28 00 00 
                 00 00
        1000504e 48 c7 44        MOV        qword ptr [RSP + local_38],0x0
                 24 20 00 
                 00 00 00
        10005057 48 89 f1        MOV        param_1,RSI
        1000505a e8 f1 fd        CALL       FUN_10004e50                                     undefined8 FUN_10004e50(longlong
                 ff ff
        1000505f 85 c0           TEST       EAX,EAX
        10005061 78 19           JS         LAB_1000507c
        10005063 48 8b 44        MOV        RAX,qword ptr [RSP + local_28]
                 24 30
        10005068 48 89 07        MOV        qword ptr [RDI],RAX
        1000506b 31 c0           XOR        EAX,EAX
                             LAB_1000506d                                    XREF[2]:     1000507a(j), 1000508e(j)  
        1000506d 48 83 c4 40     ADD        RSP,0x40
        10005071 5b              POP        RBX
        10005072 5e              POP        RSI
        10005073 5f              POP        RDI
        10005074 c3              RET
                             LAB_10005075                                    XREF[1]:     10005037(j)  
        10005075 b8 ff ff        MOV        EAX,0xffffffff
                 ff ff
        1000507a eb f1           JMP        LAB_1000506d
                             LAB_1000507c                                    XREF[1]:     10005061(j)  
        1000507c 48 8b 54        MOV        param_2,qword ptr [RSP + local_20]
                 24 38
        10005081 48 89 d9        MOV        param_1,RBX
        10005084 e8 37 c0        CALL       FUN_100010c0                                     undefined FUN_100010c0(undefined
                 ff ff
        10005089 b8 fe ff        MOV        EAX,0xfffffffe
                 ff ff
        1000508e eb dd           JMP        LAB_1000506d
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             undefined8 __fastcall FUN_10005090(longlong param_1, ulo
             undefined8        RAX:8          <RETURN>
             longlong          RCX:8          param_1
             ulonglong         RDX:8          param_2
             ulonglong         R8:8           param_3
             ulonglong         R9:8           param_4
                             FUN_10005090                                    XREF[4]:     FUN_10005680:100056bf(c), 
                                                                                          FUN_100056f0:1000571f(c), 
                                                                                          10008160(*), 10008168(*)  
        10005090 56              PUSH       RSI
        10005091 53              PUSH       RBX
        10005092 48 83 ec 28     SUB        RSP,0x28
        10005096 8b 41 28        MOV        EAX,dword ptr [param_1 + 0x28]
        10005099 85 c0           TEST       EAX,EAX
        1000509b 75 0d           JNZ        LAB_100050aa
        1000509d 48 b8 ff        MOV        RAX,0x7fffffffffffffff
                 ff ff ff 
                 ff ff ff 7f
        100050a7 49 21 c0        AND        param_3,RAX
                             LAB_100050aa                                    XREF[1]:     1000509b(j)  
        100050aa 48 bb 67        MOV        RBX,-0x7ffffffffffff199
                 0e 00 00 
                 00 00 00 80
        100050b4 4c 89 ce        MOV        RSI,param_4
        100050b7 4c 21 c3        AND        RBX,param_3
        100050ba 49 b8 98        MOV        param_3,0x7ffffffffffff198
                 f1 ff ff 
                 ff ff ff 7f
        100050c4 4c 09 c6        OR         RSI,param_3
        100050c7 45 31 c0        XOR        param_3,param_3
        100050ca e8 71 fb        CALL       FUN_10004c40                                     longlong FUN_10004c40(longlong p
                 ff ff
        100050cf 48 85 c0        TEST       RAX,RAX
        100050d2 74 15           JZ         LAB_100050e9
        100050d4 48 0b 18        OR         RBX,qword ptr [RAX]
        100050d7 49 89 d8        MOV        param_3,RBX
        100050da 49 21 f0        AND        param_3,RSI
        100050dd 4c 89 00        MOV        qword ptr [RAX],param_3
        100050e0 31 c0           XOR        EAX,EAX
                             LAB_100050e2                                    XREF[1]:     100050ee(j)  
        100050e2 48 83 c4 28     ADD        RSP,0x28
        100050e6 5b              POP        RBX
        100050e7 5e              POP        RSI
        100050e8 c3              RET
                             LAB_100050e9                                    XREF[1]:     100050d2(j)  
        100050e9 b8 ff ff        MOV        EAX,0xffffffff
                 ff ff
        100050ee eb f2           JMP        LAB_100050e2
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             undefined8 __fastcall FUN_100050f0(longlong param_1, int
             undefined8        RAX:8          <RETURN>
             longlong          RCX:8          param_1
             int               EDX:4          param_2
                             FUN_100050f0                                    XREF[3]:     FUN_10001ad0:10001d19(c), 
                                                                                          1000816c(*), 10008174(*)  
        100050f0 57              PUSH       RDI
        100050f1 56              PUSH       RSI
        100050f2 53              PUSH       RBX
        100050f3 48 83 ec 20     SUB        RSP,0x20
        100050f7 48 83 b9        CMP        qword ptr [param_1 + 0xd0],0x0
                 d0 00 00 
                 00 00
        100050ff b8 01 00        MOV        EAX,0x1
                 00 00
        10005104 48 89 cf        MOV        RDI,param_1
        10005107 74 08           JZ         LAB_10005111
                             LAB_10005109                                    XREF[2]:     100051b9(j), 100051cb(j)  
        10005109 48 83 c4 20     ADD        RSP,0x20
        1000510d 5b              POP        RBX
        1000510e 5e              POP        RSI
        1000510f 5f              POP        RDI
        10005110 c3              RET
                             LAB_10005111                                    XREF[1]:     10005107(j)  
        10005111 81 fa 00        CMP        param_2,0x800
                 08 00 00
        10005117 be 00 08        MOV        ESI,0x800
                 00 00
        1000511c 0f 4f d6        CMOVG      param_2,ESI
        1000511f be 08 00        MOV        ESI,0x8
                 00 00
        10005124 83 fa 08        CMP        param_2,0x8
        10005127 0f 4d f2        CMOVGE     ESI,param_2
        1000512a 89 f1           MOV        param_1,ESI
        1000512c c1 e1 06        SHL        param_1,0x6
        1000512f e8 1c bf        CALL       FUN_10001050                                     void * FUN_10001050(int param_1)
                 ff ff
        10005134 48 85 c0        TEST       RAX,RAX
        10005137 48 89 c3        MOV        RBX,RAX
        1000513a 74 78           JZ         LAB_100051b4
        1000513c b9 38 00        MOV        param_1,0x10038
                 01 00
        10005141 e8 0a bf        CALL       FUN_10001050                                     void * FUN_10001050(int param_1)
                 ff ff
        10005146 48 85 c0        TEST       RAX,RAX
        10005149 74 73           JZ         LAB_100051be
        1000514b 48 8d 50 10     LEA        param_2,[RAX + 0x10]
        1000514f 4c 8d 48 20     LEA        R9,[RAX + 0x20]
        10005153 48 89 98        MOV        qword ptr [RAX + 0x10030],RBX
                 30 00 01 00
        1000515a 48 89 00        MOV        qword ptr [RAX],RAX
        1000515d 48 89 40 08     MOV        qword ptr [RAX + 0x8],RAX
        10005161 31 c9           XOR        param_1,param_1
        10005163 48 89 50 10     MOV        qword ptr [RAX + 0x10],param_2
        10005167 48 89 50 18     MOV        qword ptr [RAX + 0x18],param_2
        1000516b 4d 89 c8        MOV        R8,R9
        1000516e 4c 89 48 20     MOV        qword ptr [RAX + 0x20],R9
        10005172 48 8d 53 20     LEA        param_2,[RBX + 0x20]
        10005176 eb 0c           JMP        LAB_10005184
        10005178 0f              ??         0Fh
        10005179 1f              ??         1Fh
        1000517a 84              ??         84h
        1000517b 00              ??         00h
        1000517c 00              ??         00h
        1000517d 00              ??         00h
        1000517e 00              ??         00h
        1000517f 00              ??         00h
                             LAB_10005180                                    XREF[1]:     1000519b(j)  
        10005180 4c 8b 40 28     MOV        R8,qword ptr [RAX + 0x28]
                             LAB_10005184                                    XREF[1]:     10005176(j)  
        10005184 83 c1 01        ADD        param_1,0x1
        10005187 48 89 50 28     MOV        qword ptr [RAX + 0x28],param_2
        1000518b 4c 89 0a        MOV        qword ptr [param_2],R9
        1000518e 4c 89 42 08     MOV        qword ptr [param_2 + 0x8],R8
        10005192 49 89 10        MOV        qword ptr [R8],param_2
        10005195 48 83 c2 40     ADD        param_2,0x40
        10005199 39 f1           CMP        param_1,ESI
        1000519b 7c e3           JL         LAB_10005180
        1000519d 48 89 87        MOV        qword ptr [RDI + 0xd0],RAX
                 d0 00 00 00
        100051a4 31 c0           XOR        EAX,EAX
        100051a6 89 b7 d8        MOV        dword ptr [RDI + 0xd8],ESI
                 00 00 00
        100051ac 48 83 c4 20     ADD        RSP,0x20
        100051b0 5b              POP        RBX
        100051b1 5e              POP        RSI
        100051b2 5f              POP        RDI
        100051b3 c3              RET
                             LAB_100051b4                                    XREF[1]:     1000513a(j)  
        100051b4 b8 fe ff        MOV        EAX,0xfffffffe
                 ff ff
        100051b9 e9 4b ff        JMP        LAB_10005109
                 ff ff
                             LAB_100051be                                    XREF[1]:     10005149(j)  
        100051be 48 89 d9        MOV        param_1,RBX
        100051c1 e8 ba be        CALL       FUN_10001080                                     undefined FUN_10001080(undefined
                 ff ff
        100051c6 b8 fd ff        MOV        EAX,0xfffffffd
                 ff ff
        100051cb e9 39 ff        JMP        LAB_10005109
                 ff ff
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             undefined __fastcall FUN_100051d0(longlong param_1)
             undefined         AL:1           <RETURN>
             longlong          RCX:8          param_1
                             FUN_100051d0                                    XREF[3]:     FUN_10001a60:10001a86(c), 
                                                                                          10008178(*), 10008180(*)  
        100051d0 55              PUSH       RBP
        100051d1 57              PUSH       RDI
        100051d2 56              PUSH       RSI
        100051d3 53              PUSH       RBX
        100051d4 48 83 ec 28     SUB        RSP,0x28
        100051d8 48 8b b1        MOV        RSI,qword ptr [param_1 + 0xd0]
                 d0 00 00 00
        100051df 48 89 cf        MOV        RDI,param_1
        100051e2 48 85 f6        TEST       RSI,RSI
        100051e5 0f 84 8f        JZ         LAB_1000527a
                 00 00 00
        100051eb 48 8b 06        MOV        RAX,qword ptr [RSI]
        100051ee 48 39 f0        CMP        RAX,RSI
        100051f1 48 8b 18        MOV        RBX,qword ptr [RAX]
        100051f4 75 0d           JNZ        LAB_10005203
        100051f6 eb 1f           JMP        LAB_10005217
        100051f8 0f              ??         0Fh
        100051f9 1f              ??         1Fh
        100051fa 84              ??         84h
        100051fb 00              ??         00h
        100051fc 00              ??         00h
        100051fd 00              ??         00h
        100051fe 00              ??         00h
        100051ff 00              ??         00h
                             LAB_10005200                                    XREF[1]:     10005215(j)  
        10005200 48 89 d3        MOV        RBX,RDX
                             LAB_10005203                                    XREF[1]:     100051f4(j)  
        10005203 48 8b 48 e0     MOV        param_1,qword ptr [RAX + -0x20]
        10005207 e8 c4 bf        CALL       FUN_100011d0                                     undefined FUN_100011d0(longlong 
                 ff ff
        1000520c 48 39 de        CMP        RSI,RBX
        1000520f 48 8b 13        MOV        RDX,qword ptr [RBX]
        10005212 48 89 d8        MOV        RAX,RBX
        10005215 75 e9           JNZ        LAB_10005200
                             LAB_10005217                                    XREF[1]:     100051f6(j)  
        10005217 48 8b 46 10     MOV        RAX,qword ptr [RSI + 0x10]
        1000521b 48 8d 6e 10     LEA        RBP,[RSI + 0x10]
        1000521f 48 39 e8        CMP        RAX,RBP
        10005222 48 8b 18        MOV        RBX,qword ptr [RAX]
        10005225 75 0c           JNZ        LAB_10005233
        10005227 eb 22           JMP        LAB_1000524b
        10005229 0f              ??         0Fh
        1000522a 1f              ??         1Fh
        1000522b 80              ??         80h
        1000522c 00              ??         00h
        1000522d 00              ??         00h
        1000522e 00              ??         00h
        1000522f 00              ??         00h
                             LAB_10005230                                    XREF[1]:     10005249(j)  
        10005230 48 89 d3        MOV        RBX,RDX
                             LAB_10005233                                    XREF[1]:     10005225(j)  
        10005233 48 8b 50 f0     MOV        RDX,qword ptr [RAX + -0x10]
        10005237 48 8b 48 e0     MOV        param_1,qword ptr [RAX + -0x20]
        1000523b e8 80 be        CALL       FUN_100010c0                                     undefined FUN_100010c0(undefined
                 ff ff
        10005240 48 39 dd        CMP        RBP,RBX
        10005243 48 8b 13        MOV        RDX,qword ptr [RBX]
        10005246 48 89 d8        MOV        RAX,RBX
        10005249 75 e5           JNZ        LAB_10005230
                             LAB_1000524b                                    XREF[1]:     10005227(j)  
        1000524b 48 8b 8e        MOV        param_1,qword ptr [RSI + 0x10030]
                 30 00 01 00
        10005252 48 85 c9        TEST       param_1,param_1
        10005255 74 10           JZ         LAB_10005267
        10005257 e8 24 be        CALL       FUN_10001080                                     undefined FUN_10001080(undefined
                 ff ff
        1000525c 48 c7 86        MOV        qword ptr [RSI + 0x10030],0x0
                 30 00 01 
                 00 00 00 
                             LAB_10005267                                    XREF[1]:     10005255(j)  
        10005267 48 89 f1        MOV        param_1,RSI
        1000526a e8 11 be        CALL       FUN_10001080                                     undefined FUN_10001080(undefined
                 ff ff
        1000526f 48 c7 87        MOV        qword ptr [RDI + 0xd0],0x0
                 d0 00 00 
                 00 00 00 
                             LAB_1000527a                                    XREF[1]:     100051e5(j)  
        1000527a 48 83 c4 28     ADD        RSP,0x28
        1000527e 5b              POP        RBX
        1000527f 5e              POP        RSI
        10005280 5f              POP        RDI
        10005281 5d              POP        RBP
        10005282 c3              RET
                             LAB_10005283                                    XREF[1]:     10008184(*)  
        10005283 0f 1f 00        NOP        dword ptr [RAX]
        10005286 66 2e 0f        NOP        word ptr CS:[RAX + RAX*0x1]
                 1f 84 00 
                 00 00 00 00
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             undefined8 __fastcall FUN_10005290(longlong param_1, ulo
             undefined8        RAX:8          <RETURN>
             longlong          RCX:8          param_1
             ulonglong         RDX:8          param_2
             longlong          R8:8           param_3
             ulonglong         R9:8           param_4
                             FUN_10005290                                    XREF[7]:     FUN_10001ad0:10001db0(c), 
                                                                                          FUN_10001ad0:10001e0a(c), 
                                                                                          FUN_10001ad0:10001e4e(c), 
                                                                                          FUN_10001ad0:10001e83(c), 
                                                                                          FUN_10001ad0:10001ea3(c), 
                                                                                          FUN_100052f0:10005360(c), 
                                                                                          1000818c(*)  
        10005290 57              PUSH       RDI
        10005291 56              PUSH       RSI
        10005292 53              PUSH       RBX
        10005293 48 83 ec 20     SUB        RSP,0x20
        10005297 4c 89 c3        MOV        RBX,param_3
        1000529a 41 b8 01        MOV        param_3,0x1
                 00 00 00
        100052a0 48 89 ce        MOV        RSI,param_1
        100052a3 4c 89 cf        MOV        RDI,param_4
        100052a6 e8 95 f9        CALL       FUN_10004c40                                     longlong FUN_10004c40(longlong p
                 ff ff
        100052ab 48 85 c0        TEST       RAX,RAX
        100052ae 74 2f           JZ         LAB_100052df
        100052b0 8b 56 28        MOV        param_2,dword ptr [RSI + 0x28]
        100052b3 85 d2           TEST       param_2,param_2
        100052b5 74 19           JZ         LAB_100052d0
                             LAB_100052b7                                    XREF[1]:     100052dd(j)  
        100052b7 48 c1 e3 0c     SHL        RBX,0xc
        100052bb 48 09 fb        OR         RBX,RDI
        100052be 48 89 18        MOV        qword ptr [RAX],RBX
        100052c1 31 c0           XOR        EAX,EAX
                             LAB_100052c3                                    XREF[1]:     100052e4(j)  
        100052c3 48 83 c4 20     ADD        RSP,0x20
        100052c7 5b              POP        RBX
        100052c8 5e              POP        RSI
        100052c9 5f              POP        RDI
        100052ca c3              RET
        100052cb 0f              ??         0Fh
        100052cc 1f              ??         1Fh
        100052cd 44              ??         44h    D
        100052ce 00              ??         00h
        100052cf 00              ??         00h
                             LAB_100052d0                                    XREF[1]:     100052b5(j)  
        100052d0 48 ba ff        MOV        param_2,0x7fffffffffffffff
                 ff ff ff 
                 ff ff ff 7f
        100052da 48 21 d7        AND        RDI,param_2
        100052dd eb d8           JMP        LAB_100052b7
                             LAB_100052df                                    XREF[1]:     100052ae(j)  
        100052df b8 ff ff        MOV        EAX,0xffffffff
                 ff ff
        100052e4 eb dd           JMP        LAB_100052c3
                             LAB_100052e6                                    XREF[1]:     10008190(*)  
        100052e6 66 2e 0f        NOP        word ptr CS:[RAX + RAX*0x1]
                 1f 84 00 
                 00 00 00 00
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             undefined8 __fastcall FUN_100052f0(longlong param_1, ulo
             undefined8        RAX:8          <RETURN>
             longlong          RCX:8          param_1
             ulonglong         RDX:8          param_2
             longlong *        R8:8           param_3
             ulonglong         R9:8           param_4
             undefined8        Stack[-0x30]:8 local_30                                XREF[4]:     10005315(*), 
                                                                                                   10005327(*), 
                                                                                                   1000534b(R), 
                                                                                                   100053b7(R)  
             undefined4        Stack[-0x40]:4 local_40                                XREF[1]:     1000532f(W)  
             undefined8        Stack[-0x48]:8 local_48                                XREF[1]:     10005337(W)  
                             FUN_100052f0                                    XREF[2]:     1000160d(c), 10008198(*)  
        100052f0 55              PUSH       RBP
        100052f1 57              PUSH       RDI
        100052f2 56              PUSH       RSI
        100052f3 53              PUSH       RBX
        100052f4 48 83 ec 48     SUB        RSP,0x48
        100052f8 f7 c2 ff        TEST       param_2,0xfff
                 0f 00 00
        100052fe 48 89 ce        MOV        RSI,param_1
        10005301 4c 89 c3        MOV        RBX,param_3
        10005304 48 89 d1        MOV        param_1,param_2
        10005307 4c 89 cd        MOV        RBP,param_4
        1000530a 75 74           JNZ        LAB_10005380
        1000530c 41 f7 c0        TEST       param_3,0xfff
                 ff 0f 00 00
        10005313 75 5f           JNZ        LAB_10005374
        10005315 48 8d 54        LEA        param_2=>local_30,[RSP + 0x38]
                 24 38
        1000531a e8 f1 bd        CALL       FUN_10001110                                     undefined8 * FUN_10001110(ulongl
                 ff ff
        1000531f 48 85 c0        TEST       RAX,RAX
        10005322 48 89 c7        MOV        RDI,RAX
        10005325 74 69           JZ         LAB_10005390
        10005327 48 8b 54        MOV        param_2=>local_30,qword ptr [RSP + 0x38]
                 24 38
        1000532c 45 31 c9        XOR        param_4,param_4
        1000532f c7 44 24        MOV        dword ptr [RSP + local_40],0x1
                 28 01 00 
                 00 00
        10005337 48 89 5c        MOV        qword ptr [RSP + local_48],RBX
                 24 20
        1000533c 49 89 c0        MOV        param_3,RAX
        1000533f 48 89 f1        MOV        param_1,RSI
        10005342 e8 09 fb        CALL       FUN_10004e50                                     undefined8 FUN_10004e50(longlong
                 ff ff
        10005347 85 c0           TEST       EAX,EAX
        10005349 78 55           JS         LAB_100053a0
        1000534b 4c 8b 44        MOV        param_3,qword ptr [RSP + local_30]
                 24 38
        10005350 49 89 e9        MOV        param_4,RBP
        10005353 48 89 da        MOV        param_2,RBX
        10005356 49 81 c9        OR         param_4,0x100
                 00 01 00 00
        1000535d 48 89 f1        MOV        param_1,RSI
        10005360 e8 2b ff        CALL       FUN_10005290                                     undefined8 FUN_10005290(longlong
                 ff ff
        10005365 85 c0           TEST       EAX,EAX
        10005367 78 46           JS         LAB_100053af
        10005369 31 c0           XOR        EAX,EAX
                             LAB_1000536b                                    XREF[5]:     10005379(j), 10005385(j), 
                                                                                          10005395(j), 100053ad(j), 
                                                                                          100053ee(j)  
        1000536b 48 83 c4 48     ADD        RSP,0x48
        1000536f 5b              POP        RBX
        10005370 5e              POP        RSI
        10005371 5f              POP        RDI
        10005372 5d              POP        RBP
        10005373 c3              RET
                             LAB_10005374                                    XREF[1]:     10005313(j)  
        10005374 b8 fe ff        MOV        EAX,0xfffffffe
                 ff ff
        10005379 eb f0           JMP        LAB_1000536b
        1000537b 0f              ??         0Fh
        1000537c 1f              ??         1Fh
        1000537d 44              ??         44h    D
        1000537e 00              ??         00h
        1000537f 00              ??         00h
                             LAB_10005380                                    XREF[1]:     1000530a(j)  
        10005380 b8 ff ff        MOV        EAX,0xffffffff
                 ff ff
        10005385 eb e4           JMP        LAB_1000536b
        10005387 66              ??         66h    f
        10005388 0f              ??         0Fh
        10005389 1f              ??         1Fh
        1000538a 84              ??         84h
        1000538b 00              ??         00h
        1000538c 00              ??         00h
        1000538d 00              ??         00h
        1000538e 00              ??         00h
        1000538f 00              ??         00h
                             LAB_10005390                                    XREF[1]:     10005325(j)  
        10005390 b8 fd ff        MOV        EAX,0xfffffffd
                 ff ff
        10005395 eb d4           JMP        LAB_1000536b
        10005397 66              ??         66h    f
        10005398 0f              ??         0Fh
        10005399 1f              ??         1Fh
        1000539a 84              ??         84h
        1000539b 00              ??         00h
        1000539c 00              ??         00h
        1000539d 00              ??         00h
        1000539e 00              ??         00h
        1000539f 00              ??         00h
                             LAB_100053a0                                    XREF[1]:     10005349(j)  
        100053a0 48 89 f9        MOV        param_1,RDI
        100053a3 e8 28 be        CALL       FUN_100011d0                                     undefined FUN_100011d0(longlong 
                 ff ff
        100053a8 b8 fc ff        MOV        EAX,0xfffffffc
                 ff ff
        100053ad eb bc           JMP        LAB_1000536b
                             LAB_100053af                                    XREF[1]:     10005367(j)  
        100053af 48 89 f9        MOV        param_1,RDI
        100053b2 e8 19 be        CALL       FUN_100011d0                                     undefined FUN_100011d0(longlong 
                 ff ff
        100053b7 48 8b 54        MOV        param_2,qword ptr [RSP + local_30]
                 24 38
        100053bc 48 8b 8e        MOV        param_1,qword ptr [RSI + 0xd0]
                 d0 00 00 00
        100053c3 48 89 d0        MOV        RAX,param_2
        100053c6 48 c1 e8 0d     SHR        RAX,0xd
        100053ca 31 d0           XOR        EAX,param_2
        100053cc 25 ff 1f        AND        EAX,0x1fff
                 00 00
        100053d1 48 8b 44        MOV        RAX,qword ptr [param_1 + RAX*0x8 + 0x30]
                 c1 30
        100053d6 48 85 c0        TEST       RAX,RAX
        100053d9 74 0e           JZ         LAB_100053e9
                             LAB_100053db                                    XREF[1]:     100053e7(j)  
        100053db 48 3b 50 e8     CMP        param_2,qword ptr [RAX + -0x18]
        100053df 74 12           JZ         LAB_100053f3
        100053e1 48 8b 00        MOV        RAX,qword ptr [RAX]
        100053e4 48 85 c0        TEST       RAX,RAX
        100053e7 75 f2           JNZ        LAB_100053db
                             LAB_100053e9                                    XREF[2]:     100053d9(j), 10005460(j)  
        100053e9 b8 fb ff        MOV        EAX,0xfffffffb
                 ff ff
        100053ee e9 78 ff        JMP        LAB_1000536b
                 ff ff
                             LAB_100053f3                                    XREF[1]:     100053df(j)  
        100053f3 48 8b 10        MOV        param_2,qword ptr [RAX]
        100053f6 4c 8b 40 08     MOV        param_3,qword ptr [RAX + 0x8]
        100053fa 48 c7 40        MOV        qword ptr [RAX + -0x30],0x0
                 d0 00 00 
                 00 00
        10005402 48 c7 40        MOV        qword ptr [RAX + -0x28],0x0
                 d8 00 00 
                 00 00
        1000540a 48 c7 40        MOV        qword ptr [RAX + -0x20],0x0
                 e0 00 00 
                 00 00
        10005412 48 c7 40        MOV        qword ptr [RAX + -0x18],-0x1
                 e8 ff ff 
                 ff ff
        1000541a 48 85 d2        TEST       param_2,param_2
        1000541d 49 89 10        MOV        qword ptr [param_3],param_2
        10005420 74 04           JZ         LAB_10005426
        10005422 4c 89 42 08     MOV        qword ptr [param_2 + 0x8],param_3
                             LAB_10005426                                    XREF[1]:     10005420(j)  
        10005426 4c 8b 40 f8     MOV        param_3,qword ptr [RAX + -0x8]
        1000542a 4c 8b 48 f0     MOV        param_4,qword ptr [RAX + -0x10]
        1000542e 48 8d 50 f0     LEA        param_2,[RAX + -0x10]
        10005432 48 c7 00        MOV        qword ptr [RAX],0x0
                 00 00 00 00
        10005439 48 c7 40        MOV        qword ptr [RAX + 0x8],0x0
                 08 00 00 
                 00 00
        10005441 4d 89 41 08     MOV        qword ptr [param_4 + 0x8],param_3
        10005445 4d 89 08        MOV        qword ptr [param_3],param_4
        10005448 4c 8b 41 20     MOV        param_3,qword ptr [param_1 + 0x20]
        1000544c 49 89 50 08     MOV        qword ptr [param_3 + 0x8],param_2
        10005450 4c 89 40 f0     MOV        qword ptr [RAX + -0x10],param_3
        10005454 4c 8d 41 20     LEA        param_3,[param_1 + 0x20]
        10005458 4c 89 40 f8     MOV        qword ptr [RAX + -0x8],param_3
        1000545c 48 89 51 20     MOV        qword ptr [param_1 + 0x20],param_2
        10005460 eb 87           JMP        LAB_100053e9
                             LAB_10005462                                    XREF[1]:     1000819c(*)  
        10005462 0f 1f 40 00     NOP        dword ptr [RAX]
        10005466 66 2e 0f        NOP        word ptr CS:[RAX + RAX*0x1]
                 1f 84 00 
                 00 00 00 00
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             int __fastcall FUN_10005470(longlong param_1, ulonglong 
             int               EAX:4          <RETURN>
             longlong          RCX:8          param_1
             ulonglong         RDX:8          param_2
                             FUN_10005470                                    XREF[2]:     1000163b(c), 100081a4(*)  
        10005470 41 57           PUSH       R15
        10005472 41 56           PUSH       R14
        10005474 41 55           PUSH       R13
        10005476 41 54           PUSH       R12
        10005478 55              PUSH       RBP
        10005479 57              PUSH       RDI
        1000547a 56              PUSH       RSI
        1000547b 53              PUSH       RBX
        1000547c 48 83 ec 28     SUB        RSP,0x28
        10005480 48 8b b9        MOV        RDI,qword ptr [param_1 + 0xd0]
                 d0 00 00 00
        10005487 f7 c2 ff        TEST       param_2,0xfff
                 0f 00 00
        1000548d 49 89 cd        MOV        R13,param_1
        10005490 48 89 d5        MOV        RBP,param_2
        10005493 0f 85 f1        JNZ        LAB_1000558a
                 00 00 00
        10005499 48 8b 1f        MOV        RBX,qword ptr [RDI]
        1000549c 45 31 e4        XOR        R12D,R12D
        1000549f 48 39 fb        CMP        RBX,RDI
        100054a2 48 8b 33        MOV        RSI,qword ptr [RBX]
        100054a5 0f 84 cb        JZ         LAB_10005576
                 00 00 00
        100054ab 49 c7 c7        MOV        R15,-0x1
                 ff ff ff ff
        100054b2 4c 8d 77 20     LEA        R14,[RDI + 0x20]
        100054b6 eb 1a           JMP        LAB_100054d2
        100054b8 0f              ??         0Fh
        100054b9 1f              ??         1Fh
        100054ba 84              ??         84h
        100054bb 00              ??         00h
        100054bc 00              ??         00h
        100054bd 00              ??         00h
        100054be 00              ??         00h
        100054bf 00              ??         00h
                             LAB_100054c0                                    XREF[1]:     100054e0(j)  
        100054c0 48 39 fe        CMP        RSI,RDI
        100054c3 48 8b 06        MOV        RAX,qword ptr [RSI]
        100054c6 48 89 f3        MOV        RBX,RSI
        100054c9 0f 84 a7        JZ         LAB_10005576
                 00 00 00
                             LAB_100054cf                                    XREF[1]:     10005570(j)  
        100054cf 48 89 c6        MOV        RSI,RAX
                             LAB_100054d2                                    XREF[1]:     100054b6(j)  
        100054d2 48 8b 53 e8     MOV        param_2,qword ptr [RBX + -0x18]
        100054d6 48 89 d0        MOV        RAX,param_2
        100054d9 48 83 e0 fe     AND        RAX,-0x2
        100054dd 48 39 e8        CMP        RAX,RBP
        100054e0 75 de           JNZ        LAB_100054c0
        100054e2 45 31 c0        XOR        R8D,R8D
        100054e5 4c 89 e9        MOV        param_1,R13
        100054e8 e8 53 f7        CALL       FUN_10004c40                                     longlong FUN_10004c40(longlong p
                 ff ff
        100054ed 48 85 c0        TEST       RAX,RAX
        100054f0 74 07           JZ         LAB_100054f9
        100054f2 48 c7 00        MOV        qword ptr [RAX],0x0
                 00 00 00 00
                             LAB_100054f9                                    XREF[1]:     100054f0(j)  
        100054f9 48 8b 4b e0     MOV        param_1,qword ptr [RBX + -0x20]
        100054fd e8 ce bc        CALL       FUN_100011d0                                     undefined FUN_100011d0(longlong 
                 ff ff
        10005502 48 8b 43 10     MOV        RAX,qword ptr [RBX + 0x10]
        10005506 48 8b 53 18     MOV        param_2,qword ptr [RBX + 0x18]
        1000550a 48 c7 43        MOV        qword ptr [RBX + -0x20],0x0
                 e0 00 00 
                 00 00
        10005512 48 c7 43        MOV        qword ptr [RBX + -0x18],0x0
                 e8 00 00 
                 00 00
        1000551a 48 c7 43        MOV        qword ptr [RBX + -0x10],0x0
                 f0 00 00 
                 00 00
        10005522 4c 89 7b f8     MOV        qword ptr [RBX + -0x8],R15
        10005526 48 85 c0        TEST       RAX,RAX
        10005529 48 89 02        MOV        qword ptr [param_2],RAX
        1000552c 74 04           JZ         LAB_10005532
        1000552e 48 89 50 08     MOV        qword ptr [RAX + 0x8],param_2
                             LAB_10005532                                    XREF[1]:     1000552c(j)  
        10005532 48 8b 43 08     MOV        RAX,qword ptr [RBX + 0x8]
        10005536 48 8b 13        MOV        param_2,qword ptr [RBX]
        10005539 41 83 c4 01     ADD        R12D,0x1
        1000553d 48 c7 43        MOV        qword ptr [RBX + 0x10],0x0
                 10 00 00 
                 00 00
        10005545 48 c7 43        MOV        qword ptr [RBX + 0x18],0x0
                 18 00 00 
                 00 00
        1000554d 48 39 fe        CMP        RSI,RDI
        10005550 48 89 42 08     MOV        qword ptr [param_2 + 0x8],RAX
        10005554 48 89 10        MOV        qword ptr [RAX],param_2
        10005557 48 8b 47 20     MOV        RAX,qword ptr [RDI + 0x20]
        1000555b 48 89 58 08     MOV        qword ptr [RAX + 0x8],RBX
        1000555f 48 89 03        MOV        qword ptr [RBX],RAX
        10005562 4c 89 73 08     MOV        qword ptr [RBX + 0x8],R14
        10005566 48 89 5f 20     MOV        qword ptr [RDI + 0x20],RBX
        1000556a 48 89 f3        MOV        RBX,RSI
        1000556d 48 8b 06        MOV        RAX,qword ptr [RSI]
        10005570 0f 85 59        JNZ        LAB_100054cf
                 ff ff ff
                             LAB_10005576                                    XREF[3]:     100054a5(j), 100054c9(j), 
                                                                                          10005590(j)  
        10005576 44 89 e0        MOV        EAX,R12D
        10005579 48 83 c4 28     ADD        RSP,0x28
        1000557d 5b              POP        RBX
        1000557e 5e              POP        RSI
        1000557f 5f              POP        RDI
        10005580 5d              POP        RBP
        10005581 41 5c           POP        R12
        10005583 41 5d           POP        R13
        10005585 41 5e           POP        R14
        10005587 41 5f           POP        R15
        10005589 c3              RET
                             LAB_1000558a                                    XREF[1]:     10005493(j)  
        1000558a 41 bc ff        MOV        R12D,0xffffffff
                 ff ff ff
        10005590 eb e4           JMP        LAB_10005576
                             LAB_10005592                                    XREF[1]:     100081a8(*)  
        10005592 0f 1f 40 00     NOP        dword ptr [RAX]
        10005596 66 2e 0f        NOP        word ptr CS:[RAX + RAX*0x1]
                 1f 84 00 
                 00 00 00 00
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             undefined __fastcall FUN_100055a0(longlong param_1)
             undefined         AL:1           <RETURN>
             longlong          RCX:8          param_1
                             FUN_100055a0                                    XREF[2]:     10001783(c), 100081b0(*)  
        100055a0 41 55           PUSH       R13
        100055a2 41 54           PUSH       R12
        100055a4 55              PUSH       RBP
        100055a5 57              PUSH       RDI
        100055a6 56              PUSH       RSI
        100055a7 53              PUSH       RBX
        100055a8 48 83 ec 28     SUB        RSP,0x28
        100055ac 48 8b b1        MOV        RSI,qword ptr [param_1 + 0xd0]
                 d0 00 00 00
        100055b3 48 89 cd        MOV        RBP,param_1
        100055b6 48 8b 1e        MOV        RBX,qword ptr [RSI]
        100055b9 48 39 f3        CMP        RBX,RSI
        100055bc 48 8b 3b        MOV        RDI,qword ptr [RBX]
        100055bf 0f 84 a4        JZ         LAB_10005669
                 00 00 00
        100055c5 4c 8d 6e 20     LEA        R13,[RSI + 0x20]
        100055c9 49 c7 c4        MOV        R12,-0x1
                 ff ff ff ff
        100055d0 eb 03           JMP        LAB_100055d5
                             LAB_100055d2                                    XREF[1]:     10005663(j)  
        100055d2 48 89 c7        MOV        RDI,RAX
                             LAB_100055d5                                    XREF[1]:     100055d0(j)  
        100055d5 48 8b 53 e8     MOV        RDX,qword ptr [RBX + -0x18]
        100055d9 45 31 c0        XOR        R8D,R8D
        100055dc 48 89 e9        MOV        param_1,RBP
        100055df e8 5c f6        CALL       FUN_10004c40                                     longlong FUN_10004c40(longlong p
                 ff ff
        100055e4 48 85 c0        TEST       RAX,RAX
        100055e7 74 07           JZ         LAB_100055f0
        100055e9 48 c7 00        MOV        qword ptr [RAX],0x0
                 00 00 00 00
                             LAB_100055f0                                    XREF[1]:     100055e7(j)  
        100055f0 48 8b 4b e0     MOV        param_1,qword ptr [RBX + -0x20]
        100055f4 e8 d7 bb        CALL       FUN_100011d0                                     undefined FUN_100011d0(longlong 
                 ff ff
        100055f9 48 8b 43 10     MOV        RAX,qword ptr [RBX + 0x10]
        100055fd 48 8b 53 18     MOV        RDX,qword ptr [RBX + 0x18]
        10005601 48 c7 43        MOV        qword ptr [RBX + -0x20],0x0
                 e0 00 00 
                 00 00
        10005609 48 c7 43        MOV        qword ptr [RBX + -0x18],0x0
                 e8 00 00 
                 00 00
        10005611 48 c7 43        MOV        qword ptr [RBX + -0x10],0x0
                 f0 00 00 
                 00 00
        10005619 4c 89 63 f8     MOV        qword ptr [RBX + -0x8],R12
        1000561d 48 85 c0        TEST       RAX,RAX
        10005620 48 89 02        MOV        qword ptr [RDX],RAX
        10005623 74 04           JZ         LAB_10005629
        10005625 48 89 50 08     MOV        qword ptr [RAX + 0x8],RDX
                             LAB_10005629                                    XREF[1]:     10005623(j)  
        10005629 48 8b 43 08     MOV        RAX,qword ptr [RBX + 0x8]
        1000562d 48 8b 13        MOV        RDX,qword ptr [RBX]
        10005630 48 39 fe        CMP        RSI,RDI
        10005633 48 c7 43        MOV        qword ptr [RBX + 0x10],0x0
                 10 00 00 
                 00 00
        1000563b 48 c7 43        MOV        qword ptr [RBX + 0x18],0x0
                 18 00 00 
                 00 00
        10005643 48 89 42 08     MOV        qword ptr [RDX + 0x8],RAX
        10005647 48 89 10        MOV        qword ptr [RAX],RDX
        1000564a 48 8b 46 20     MOV        RAX,qword ptr [RSI + 0x20]
        1000564e 48 89 58 08     MOV        qword ptr [RAX + 0x8],RBX
        10005652 48 89 03        MOV        qword ptr [RBX],RAX
        10005655 4c 89 6b 08     MOV        qword ptr [RBX + 0x8],R13
        10005659 48 89 5e 20     MOV        qword ptr [RSI + 0x20],RBX
        1000565d 48 89 fb        MOV        RBX,RDI
        10005660 48 8b 07        MOV        RAX,qword ptr [RDI]
        10005663 0f 85 69        JNZ        LAB_100055d2
                 ff ff ff
                             LAB_10005669                                    XREF[1]:     100055bf(j)  
        10005669 48 83 c4 28     ADD        RSP,0x28
        1000566d 5b              POP        RBX
        1000566e 5e              POP        RSI
        1000566f 5f              POP        RDI
        10005670 5d              POP        RBP
        10005671 41 5c           POP        R12
        10005673 41 5d           POP        R13
        10005675 c3              RET
                             LAB_10005676                                    XREF[1]:     100081b4(*)  
        10005676 66 2e 0f        NOP        word ptr CS:[RAX + RAX*0x1]
                 1f 84 00 
                 00 00 00 00
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             undefined8 __fastcall FUN_10005680(longlong param_1, ulo
             undefined8        RAX:8          <RETURN>
             longlong          RCX:8          param_1
             ulonglong         RDX:8          param_2
             int               R8D:4          param_3
             ulonglong         R9:8           param_4
             ulonglong         Stack[0x28]:8  param_5                                 XREF[1]:     1000568c(R)  
                             FUN_10005680                                    XREF[2]:     10001683(c), 100081bc(*)  
        10005680 41 55           PUSH       R13
        10005682 41 54           PUSH       R12
        10005684 55              PUSH       RBP
        10005685 57              PUSH       RDI
        10005686 56              PUSH       RSI
        10005687 53              PUSH       RBX
        10005688 48 83 ec 28     SUB        RSP,0x28
        1000568c 4c 8b ac        MOV        R13,qword ptr [RSP + param_5]
                 24 80 00 
                 00 00
        10005694 f7 c2 ff        TEST       param_2,0xfff
                 0f 00 00
        1000569a 48 89 cd        MOV        RBP,param_1
        1000569d 48 89 d6        MOV        RSI,param_2
        100056a0 44 89 c7        MOV        EDI,param_3
        100056a3 4d 89 cc        MOV        R12,param_4
        100056a6 75 2f           JNZ        LAB_100056d7
        100056a8 45 85 c0        TEST       param_3,param_3
        100056ab 7e 31           JLE        LAB_100056de
        100056ad 31 db           XOR        EBX,EBX
        100056af 90              NOP
                             LAB_100056b0                                    XREF[1]:     100056c6(j)  
        100056b0 4d 89 e9        MOV        param_4,R13
        100056b3 4d 89 e0        MOV        param_3,R12
        100056b6 48 89 f2        MOV        param_2,RSI
        100056b9 48 89 e9        MOV        param_1,RBP
        100056bc 83 c3 01        ADD        EBX,0x1
        100056bf e8 cc f9        CALL       FUN_10005090                                     undefined8 FUN_10005090(longlong
                 ff ff
        100056c4 39 df           CMP        EDI,EBX
        100056c6 75 e8           JNZ        LAB_100056b0
        100056c8 31 c0           XOR        EAX,EAX
                             LAB_100056ca                                    XREF[2]:     100056dc(j), 100056e3(j)  
        100056ca 48 83 c4 28     ADD        RSP,0x28
        100056ce 5b              POP        RBX
        100056cf 5e              POP        RSI
        100056d0 5f              POP        RDI
        100056d1 5d              POP        RBP
        100056d2 41 5c           POP        R12
        100056d4 41 5d           POP        R13
        100056d6 c3              RET
                             LAB_100056d7                                    XREF[1]:     100056a6(j)  
        100056d7 b8 ff ff        MOV        EAX,0xffffffff
                 ff ff
        100056dc eb ec           JMP        LAB_100056ca
                             LAB_100056de                                    XREF[1]:     100056ab(j)  
        100056de b8 fe ff        MOV        EAX,0xfffffffe
                 ff ff
        100056e3 eb e5           JMP        LAB_100056ca
                             LAB_100056e5                                    XREF[1]:     100081c0(*)  
        100056e5 90              NOP
        100056e6 66 2e 0f        NOP        word ptr CS:[RAX + RAX*0x1]
                 1f 84 00 
                 00 00 00 00
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             undefined8 __fastcall FUN_100056f0(longlong param_1, ulo
             undefined8        RAX:8          <RETURN>
             longlong          RCX:8          param_1
             ulonglong         RDX:8          param_2
             ulonglong         R8:8           param_3
                             FUN_100056f0                                    XREF[2]:     10001798(c), 100081c8(*)  
        100056f0 41 54           PUSH       R12
        100056f2 55              PUSH       RBP
        100056f3 57              PUSH       RDI
        100056f4 56              PUSH       RSI
        100056f5 53              PUSH       RBX
        100056f6 48 83 ec 20     SUB        RSP,0x20
        100056fa 48 8b b1        MOV        RSI,qword ptr [param_1 + 0xd0]
                 d0 00 00 00
        10005701 48 89 cf        MOV        RDI,param_1
        10005704 49 89 d4        MOV        R12,param_2
        10005707 4c 89 c5        MOV        RBP,param_3
        1000570a 48 8b 1e        MOV        RBX,qword ptr [RSI]
        1000570d 48 39 f3        CMP        RBX,RSI
        10005710 74 1a           JZ         LAB_1000572c
                             LAB_10005712                                    XREF[1]:     1000572a(j)  
        10005712 48 8b 53 e8     MOV        param_2,qword ptr [RBX + -0x18]
        10005716 49 89 e9        MOV        R9,RBP
        10005719 4d 89 e0        MOV        param_3,R12
        1000571c 48 89 f9        MOV        param_1,RDI
        1000571f e8 6c f9        CALL       FUN_10005090                                     undefined8 FUN_10005090(longlong
                 ff ff
        10005724 48 8b 1b        MOV        RBX,qword ptr [RBX]
        10005727 48 39 f3        CMP        RBX,RSI
        1000572a 75 e6           JNZ        LAB_10005712
                             LAB_1000572c                                    XREF[1]:     10005710(j)  
        1000572c 31 c0           XOR        EAX,EAX
        1000572e 48 83 c4 20     ADD        RSP,0x20
        10005732 5b              POP        RBX
        10005733 5e              POP        RSI
        10005734 5f              POP        RDI
        10005735 5d              POP        RBP
        10005736 41 5c           POP        R12
        10005738 c3              RET
                             LAB_10005739                                    XREF[1]:     100081cc(*)  
        10005739 0f 1f 80        NOP        dword ptr [RAX]
                 00 00 00 00
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             undefined8 __fastcall FUN_10005740(longlong param_1, ulo
             undefined8        RAX:8          <RETURN>
             longlong          RCX:8          param_1
             ulonglong         RDX:8          param_2
             undefined8 *      R8:8           param_3
                             FUN_10005740                                    XREF[2]:     10001769(c), 100081d4(*)  
        10005740 53              PUSH       RBX
        10005741 48 83 ec 20     SUB        RSP,0x20
        10005745 4c 89 c3        MOV        RBX,param_3
        10005748 45 31 c0        XOR        param_3,param_3
        1000574b e8 f0 f4        CALL       FUN_10004c40                                     longlong FUN_10004c40(longlong p
                 ff ff
        10005750 48 85 c0        TEST       RAX,RAX
        10005753 48 89 c2        MOV        param_2,RAX
        10005756 74 13           JZ         LAB_1000576b
        10005758 31 c0           XOR        EAX,EAX
        1000575a 48 85 db        TEST       RBX,RBX
        1000575d 74 06           JZ         LAB_10005765
        1000575f 48 8b 12        MOV        param_2,qword ptr [param_2]
        10005762 48 89 13        MOV        qword ptr [RBX],param_2
                             LAB_10005765                                    XREF[2]:     1000575d(j), 10005770(j)  
        10005765 48 83 c4 20     ADD        RSP,0x20
        10005769 5b              POP        RBX
        1000576a c3              RET
                             LAB_1000576b                                    XREF[1]:     10005756(j)  
        1000576b b8 ff ff        MOV        EAX,0xffffffff
                 ff ff
        10005770 eb f3           JMP        LAB_10005765
                             DAT_10005772                                    XREF[1]:     100081d8(*)  
        10005772 90 90 90        align      align(14)
                 90 90 90 
                 90 90 90 
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             undefined __fastcall FUN_10005780(undefined8 param_1)
             undefined         AL:1           <RETURN>
             undefined8        RCX:8          param_1
             undefined1        Stack[-0x118   local_118                               XREF[1]:     10005791(*)  
             undefined1        Stack[-0x128   local_128                               XREF[1]:     10005799(*)  
                             FUN_10005780                                    XREF[2]:     100057eb(c), 100081e0(*)  
        10005780 57              PUSH       RDI
        10005781 56              PUSH       RSI                                              wchar_t * _Source for wcscpy
        10005782 53              PUSH       RBX                                              wchar_t * _Dest for wcscpy
        10005783 48 81 ec        SUB        RSP,0x130
                 30 01 00 00
        1000578a 48 8d 15        LEA        RDX,[u_\??\_10007010]                            = u"\\??\\"
                 7f 18 00 00
        10005791 48 8d 5c        LEA        RBX=>local_118,[RSP + 0x30]
                 24 30
        10005796 48 89 cf        MOV        RDI,param_1
        10005799 48 8d 74        LEA        RSI=>local_128,[RSP + 0x20]
                 24 20
        1000579e 48 89 d9        MOV        param_1,RBX
        100057a1 e8 56 02        CALL       NTOSKRNL.EXE::wcscpy                             wchar_t * wcscpy(wchar_t * _Dest
                 00 00
        100057a6 48 8d 15        LEA        RDX,[u_nxeng_1000701a]                           = u"nxeng"
                 6d 18 00 00
        100057ad 48 89 d9        MOV        param_1,RBX
        100057b0 e8 4f 02        CALL       NTOSKRNL.EXE::wcscat                             wchar_t * wcscat(wchar_t * _Dest
                 00 00
        100057b5 48 89 da        MOV        RDX,RBX
        100057b8 48 89 f1        MOV        param_1,RSI
        100057bb ff 15 d7        CALL       qword ptr [->NTOSKRNL.EXE::RtlInitUnicodeString] = 0000c36c
                 69 00 00
        100057c1 48 89 f1        MOV        param_1,RSI
        100057c4 ff 15 5e        CALL       qword ptr [->NTOSKRNL.EXE::IoDeleteSymbolicLink] = 0000c23e
                 69 00 00
        100057ca 48 89 f9        MOV        param_1,RDI
        100057cd ff 15 4d        CALL       qword ptr [->NTOSKRNL.EXE::IoDeleteDevice]       = 0000c22c
                 69 00 00
        100057d3 90              NOP
        100057d4 48 81 c4        ADD        RSP,0x130
                 30 01 00 00
        100057db 5b              POP        RBX
        100057dc 5e              POP        RSI
        100057dd 5f              POP        RDI
        100057de c3              RET
                             LAB_100057df                                    XREF[1]:     100081e4(*)  
        100057df 90              NOP
                             LAB_100057e0                                    XREF[3]:     nxeng_init:1000596e(*), 
                                                                                          nxeng_init:10005975(*), 
                                                                                          100081ec(*)  
        100057e0 48 83 ec 28     SUB        RSP,0x28
        100057e4 48 8b 0d        MOV        RCX,qword ptr [DAT_1000a010]                     = ??
                 25 48 00 00
        100057eb e8 90 ff        CALL       FUN_10005780                                     undefined FUN_10005780(undefined
                 ff ff
        100057f0 90              NOP
        100057f1 48 83 c4 28     ADD        RSP,0x28
        100057f5 e9 26 c0        JMP        thunk_FUN_10002af0                               undefined thunk_FUN_10002af0(void)
                 ff ff
                             -- Flow Override: CALL_RETURN (CALL_TERMINATOR)
                             DAT_100057fa                                    XREF[1]:     100081f0(*)  
        100057fa 66              ??         66h    f
        100057fb 0f              ??         0Fh
        100057fc 1f              ??         1Fh
        100057fd 44              ??         44h    D
        100057fe 00              ??         00h
        100057ff 00              ??         00h
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             ulonglong __fastcall FUN_10005800(undefined8 param_1)
             ulonglong         RAX:8          <RETURN>
             undefined8        RCX:8          param_1
             undefined1        Stack[-0x128   local_128                               XREF[1]:     10005879(*)  
             undefined1        Stack[-0x228   local_228                               XREF[1]:     10005812(*)  
             undefined1        Stack[-0x238   local_238                               XREF[1]:     10005888(*)  
             undefined1        Stack[-0x248   local_248                               XREF[1]:     1000581a(*)  
             undefined4        Stack[-0x24c   local_24c                               XREF[2]:     100058d0(W), 
                                                                                                   100058e1(R)  
             undefined8        Stack[-0x268   local_268                               XREF[1]:     10005867(W)  
             undefined4        Stack[-0x270   local_270                               XREF[1]:     1000584e(W)  
             undefined4        Stack[-0x278   local_278                               XREF[1]:     10005856(W)  
                             FUN_10005800                                    XREF[2]:     nxeng_init:1000593e(c), 
                                                                                          100081f8(*)  
        10005800 55              PUSH       RBP                                              wchar_t * _Source for wcscat
        10005801 57              PUSH       RDI                                              wchar_t * _Dest for wcscat
        10005802 56              PUSH       RSI                                              wchar_t * _Source for wcscpy
        10005803 53              PUSH       RBX                                              wchar_t * _Dest for wcscpy
        10005804 48 81 ec        SUB        RSP,0x278
                 78 02 00 00
        1000580b 48 8d 15        LEA        RDX,[u_\Device\_10007026]                        = u"\\Device\\"
                 14 18 00 00
        10005812 48 8d 5c        LEA        RBX=>local_228,[RSP + 0x70]
                 24 70
        10005817 48 89 cf        MOV        RDI,param_1
        1000581a 48 8d 74        LEA        RSI=>local_248,[RSP + 0x50]
                 24 50
        1000581f 48 89 d9        MOV        param_1,RBX
        10005822 e8 d5 01        CALL       NTOSKRNL.EXE::wcscpy                             wchar_t * wcscpy(wchar_t * _Dest
                 00 00
        10005827 48 8d 15        LEA        RDX,[u_nxeng_1000701a]                           = u"nxeng"
                 ec 17 00 00
        1000582e 48 89 d9        MOV        param_1,RBX
        10005831 e8 ce 01        CALL       NTOSKRNL.EXE::wcscat                             wchar_t * wcscat(wchar_t * _Dest
                 00 00
        10005836 48 89 da        MOV        RDX,RBX
        10005839 48 89 f1        MOV        param_1,RSI
        1000583c 48 8b 1d        MOV        RBX,qword ptr [->NTOSKRNL.EXE::RtlInitUnicodeS   = 0000c36c
                 55 69 00 00
        10005843 ff d3           CALL       RBX=>NTOSKRNL.EXE::RtlInitUnicodeString
        10005845 48 8d 05        LEA        RAX,[DAT_1000a010]                               = ??
                 c4 47 00 00
        1000584c 31 d2           XOR        EDX,EDX
        1000584e c7 44 24        MOV        dword ptr [RSP + local_270],0x0
                 28 00 00 
                 00 00
        10005856 c7 44 24        MOV        dword ptr [RSP + local_278],0x100
                 20 00 01 
                 00 00
        1000585e 41 b9 22        MOV        R9D,0x22
                 00 00 00
        10005864 49 89 f0        MOV        R8,RSI
        10005867 48 89 44        MOV        qword ptr [RSP + local_268],RAX=>DAT_1000a010    = ??
                 24 30
        1000586c 48 89 f9        MOV        param_1,RDI
        1000586f ff 15 9b        CALL       qword ptr [->NTOSKRNL.EXE::IoCreateDevice]       = 0000c202
                 68 00 00
        10005875 85 c0           TEST       EAX,EAX
        10005877 78 43           JS         LAB_100058bc
        10005879 48 8d bc        LEA        RDI=>local_128,[RSP + 0x170]
                 24 70 01 
                 00 00
        10005881 48 8d 15        LEA        RDX,[u_\??\_10007010]                            = u"\\??\\"
                 88 17 00 00
        10005888 48 8d 6c        LEA        RBP=>local_238,[RSP + 0x60]
                 24 60
        1000588d 48 89 f9        MOV        param_1,RDI
        10005890 e8 67 01        CALL       NTOSKRNL.EXE::wcscpy                             wchar_t * wcscpy(wchar_t * _Dest
                 00 00
        10005895 48 8d 15        LEA        RDX,[u_nxeng_1000701a]                           = u"nxeng"
                 7e 17 00 00
        1000589c 48 89 f9        MOV        param_1,RDI
        1000589f e8 60 01        CALL       NTOSKRNL.EXE::wcscat                             wchar_t * wcscat(wchar_t * _Dest
                 00 00
        100058a4 48 89 fa        MOV        RDX,RDI
        100058a7 48 89 e9        MOV        param_1,RBP
        100058aa ff d3           CALL       RBX=>NTOSKRNL.EXE::RtlInitUnicodeString
        100058ac 48 89 f2        MOV        RDX,RSI
        100058af 48 89 e9        MOV        param_1,RBP
        100058b2 ff 15 60        CALL       qword ptr [->NTOSKRNL.EXE::IoCreateSymbolicLink] = 0000c214
                 68 00 00
        100058b8 85 c0           TEST       EAX,EAX
        100058ba 78 14           JS         LAB_100058d0
                             LAB_100058bc                                    XREF[1]:     10005877(j)  
        100058bc 48 81 c4        ADD        RSP,0x278
                 78 02 00 00
        100058c3 5b              POP        RBX
        100058c4 5e              POP        RSI
        100058c5 5f              POP        RDI
        100058c6 5d              POP        RBP
        100058c7 c3              RET
        100058c8 0f              ??         0Fh
        100058c9 1f              ??         1Fh
        100058ca 84              ??         84h
        100058cb 00              ??         00h
        100058cc 00              ??         00h
        100058cd 00              ??         00h
        100058ce 00              ??         00h
        100058cf 00              ??         00h
                             LAB_100058d0                                    XREF[1]:     100058ba(j)  
        100058d0 89 44 24 4c     MOV        dword ptr [RSP + local_24c],EAX
        100058d4 48 8b 0d        MOV        param_1,qword ptr [DAT_1000a010]                 = ??
                 35 47 00 00
        100058db ff 15 3f        CALL       qword ptr [->NTOSKRNL.EXE::IoDeleteDevice]       = 0000c22c
                 68 00 00
        100058e1 8b 44 24 4c     MOV        EAX,dword ptr [RSP + local_24c]
        100058e5 48 c7 05        MOV        qword ptr [DAT_1000a010],0x0                     = ??
                 20 47 00 
                 00 00 00 
        100058f0 48 81 c4        ADD        RSP,0x278
                 78 02 00 00
        100058f7 5b              POP        RBX
        100058f8 5e              POP        RSI
        100058f9 5f              POP        RDI
        100058fa 5d              POP        RBP
        100058fb c3              RET
                             LAB_100058fc                                    XREF[1]:     100081fc(*)  
        100058fc 0f 1f 40 00     NOP        dword ptr [RAX]
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             undefined __fastcall FUN_10005900(void)
             undefined         AL:1           <RETURN>
                             FUN_10005900                                    XREF[8]:     FUN_10001050:1000105b(c), 
                                                                                          FUN_10001080:10001088(c), 
                                                                                          FUN_100010c0:100010cc(c), 
                                                                                          FUN_10001110:1000111d(c), 
                                                                                          FUN_10001110:1000112a(c), 
                                                                                          FUN_100011d0:100011d8(c), 
                                                                                          FUN_100012a0:100012b4(c), 
                                                                                          10008204(*)  
        10005900 44 0f 20 c0     MOV        RAX,CR8
        10005904 c3              RET
                             DAT_10005905                                    XREF[1]:     10008208(*)  
        10005905 90              align      align(1)
        10005906 66              ??         66h    f
        10005907 2e              ??         2Eh    .
        10005908 0f              ??         0Fh
        10005909 1f              ??         1Fh
        1000590a 84              ??         84h
        1000590b 00              ??         00h
        1000590c 00              ??         00h
        1000590d 00              ??         00h
        1000590e 00              ??         00h
        1000590f 00              ??         00h
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             ulonglong __fastcall nxeng_init(longlong param_1)
             ulonglong         RAX:8          <RETURN>
             longlong          RCX:8          param_1
             undefined4        Stack[-0xc]:4  local_c                                 XREF[2]:     10005920(*), 
                                                                                                   1000592b(R)  
             undefined4        Stack[-0x1c]:4 local_1c                                XREF[2]:     10005981(W), 
                                                                                                   1000598a(R)  
                             0x5910  1  nxeng_init
                             entry                                           XREF[4]:     Entry Point(*), 100000a8(*), 
                             Ordinal_1                                                    10008210(*), 1000b028(*)  
                             nxeng_init
        10005910 53              PUSH       RBX
        10005911 48 83 ec 40     SUB        RSP,0x40
        10005915 45 31 c9        XOR        R9D,R9D
        10005918 45 31 c0        XOR        R8D,R8D
        1000591b 31 d2           XOR        EDX,EDX
        1000591d 48 89 cb        MOV        RBX,param_1
        10005920 48 8d 4c        LEA        param_1=>local_c,[RSP + 0x3c]
                 24 3c
        10005925 ff 15 5d        CALL       qword ptr [->NTOSKRNL.EXE::PsGetVersion]         = 0000c34c
                 68 00 00
        1000592b 83 7c 24        CMP        dword ptr [RSP + local_c],0x4
                 3c 04
        10005930 76 62           JBE        LAB_10005994
        10005932 e8 79 be        CALL       FUN_100017b0                                     undefined FUN_100017b0(void)
                 ff ff
        10005937 85 c0           TEST       EAX,EAX
        10005939 78 65           JS         LAB_100059a0
        1000593b 48 89 d9        MOV        param_1,RBX
        1000593e e8 bd fe        CALL       FUN_10005800                                     ulonglong FUN_10005800(undefined
                 ff ff
        10005943 85 c0           TEST       EAX,EAX
        10005945 78 3a           JS         LAB_10005981
        10005947 48 8b 05        MOV        RAX,qword ptr [PTR_LAB_10007070]                 = 100013a0
                 22 17 00 00
        1000594e 48 89 43 70     MOV        qword ptr [RBX + 0x70],RAX=>LAB_100013a0
        10005952 48 8b 05        MOV        RAX,qword ptr [PTR_LAB_10007080]                 = 100013d0
                 27 17 00 00
        10005959 48 89 83        MOV        qword ptr [RBX + 0x80],RAX=>LAB_100013d0
                 80 00 00 00
        10005960 48 8b 05        MOV        RAX,qword ptr [PTR_LAB_10007060]                 = 10001430
                 f9 16 00 00
        10005967 48 89 83        MOV        qword ptr [RBX + 0xe0],RAX=>LAB_10001430
                 e0 00 00 00
        1000596e 48 8d 05        LEA        RAX,[LAB_100057e0]
                 6b fe ff ff
        10005975 48 89 43 68     MOV        qword ptr [RBX + 0x68],RAX=>LAB_100057e0
        10005979 31 c0           XOR        EAX,EAX
                             LAB_1000597b                                    XREF[2]:     10005999(j), 100059a5(j)  
        1000597b 48 83 c4 40     ADD        RSP,0x40
        1000597f 5b              POP        RBX
        10005980 c3              RET
                             LAB_10005981                                    XREF[1]:     10005945(j)  
        10005981 89 44 24 2c     MOV        dword ptr [RSP + local_1c],EAX
        10005985 e8 96 be        CALL       thunk_FUN_10002af0                               undefined thunk_FUN_10002af0(void)
                 ff ff
        1000598a 8b 44 24 2c     MOV        EAX,dword ptr [RSP + local_1c]
        1000598e 48 83 c4 40     ADD        RSP,0x40
        10005992 5b              POP        RBX
        10005993 c3              RET
                             LAB_10005994                                    XREF[1]:     10005930(j)  
        10005994 b8 bb 00        MOV        EAX,0xc00000bb
                 00 c0
        10005999 eb e0           JMP        LAB_1000597b
        1000599b 0f              ??         0Fh
        1000599c 1f              ??         1Fh
        1000599d 44              ??         44h    D
        1000599e 00              ??         00h
        1000599f 00              ??         00h
                             LAB_100059a0                                    XREF[1]:     10005939(j)  
        100059a0 b8 e5 00        MOV        EAX,0xc00000e5
                 00 c0
        100059a5 eb d4           JMP        LAB_1000597b
                             DAT_100059a7                                    XREF[1]:     10008214(*)  
        100059a7 90 90 90        align      align(9)
                 90 90 90 
                 90 90 90
                             **************************************************************
                             *                                                            *
                             *  FUNCTION                                                  *
                             **************************************************************
                             undefined8 __fastcall FUN_100059b0(undefined * param_1, 
             undefined8        RAX:8          <RETURN>
             undefined *       RCX:8          param_1
             undefined8        RDX:8          param_2
             undefined8        R8:8           param_3
             undefined8        R9:8           param_4
             undefined8        Stack[0x20]:8  local_res20                             XREF[1]:     100059bf(W)  
             undefined8        Stack[0x18]:8  local_res18                             XREF[2]:     100059ba(W), 
                                                                                                   100059c8(*)  
             undefined8        Stack[0x10]:8  local_res10                             XREF[2]:     100059b0(W), 
                                                                                                   100059d2(R)  
             undefined8        Stack[0x8]:8   local_res8                              XREF[2]:     100059b5(W), 
                                                                                                   100059dc(R)  
             undefined8        Stack[-0x18]:8 local_18                                XREF[3]:     100059cd(W), 
                                                                                                   100059d7(R), 
                                                                                                   100059e9(W)  
                             FUN_100059b0                                    XREF[2]:     FUN_10001110:10001194(c), 
                                                                                          1000821c(*)  
        100059b0 48 89 54        MOV        qword ptr [RSP + local_res10],param_2
                 24 10
        100059b5 48 89 4c        MOV        qword ptr [RSP + local_res8],param_1
                 24 08
        100059ba 4c 89 44        MOV        qword ptr [RSP + local_res18],param_3
                 24 18
        100059bf 4c 89 4c        MOV        qword ptr [RSP + local_res20],param_4
                 24 20
        100059c4 48 83 ec 38     SUB        RSP,0x38
        100059c8 48 8d 44        LEA        RAX=>local_res18,[RSP + 0x50]
                 24 50
        100059cd 48 89 44        MOV        qword ptr [RSP + local_18],RAX
                 24 20
        100059d2 48 8b 54        MOV        param_2,qword ptr [RSP + local_res10]
                 24 48
        100059d7 48 8b 4c        MOV        param_1,qword ptr [RSP + local_18]
                 24 20
        100059dc ff 54 24 40     CALL       qword ptr [RSP + local_res8]
        100059e0 eb 07           JMP        LAB_100059e9
        100059e2 b8              ??         B8h
        100059e3 01              ??         01h
        100059e4 00              ??         00h
        100059e5 00              ??         00h
        100059e6 00              ??         00h
        100059e7 eb              ??         EBh
        100059e8 0b              ??         0Bh
                             LAB_100059e9                                    XREF[1]:     100059e0(j)  
        100059e9 48 c7 44        MOV        qword ptr [RSP + local_18],0x0
                 24 20 00 
                 00 00 00
        100059f2 33 c0           XOR        EAX,EAX
        100059f4 48 83 c4 38     ADD        RSP,0x38
        100059f8 c3              RET
                             DAT_100059f9                                    XREF[1]:     10008220(*)  
        100059f9 0f              ??         0Fh
        100059fa 1f              ??         1Fh
        100059fb 00              ??         00h
                             **************************************************************
                             *                                                            *
                             *  THUNK FUNCTION                                            *
                             **************************************************************
                             thunk wchar_t * __fastcall wcscpy(wchar_t * _Dest, wchar
                               Thunked-Function: NTOSKRNL.EXE::wcscpy
             wchar_t *         RAX:8          <RETURN>
             wchar_t *         RCX:8          _Dest
             wchar_t *         RDX:8          _Source
                             NTOSKRNL.EXE::wcscpy                            XREF[3]:     FUN_10005780:100057a1(c), 
                                                                                          FUN_10005800:10005822(c), 
                                                                                          FUN_10005800:10005890(c)  
        100059fc ff 25 b6        JMP        qword ptr [->NTOSKRNL.EXE::wcscpy]
                 67 00 00
        10005a02 90 90           align      align(2)
                             **************************************************************
                             *                                                            *
                             *  THUNK FUNCTION                                            *
                             **************************************************************
                             thunk wchar_t * __fastcall wcscat(wchar_t * _Dest, wchar
                               Thunked-Function: NTOSKRNL.EXE::wcscat
             wchar_t *         RAX:8          <RETURN>
             wchar_t *         RCX:8          _Dest
             wchar_t *         RDX:8          _Source
                             NTOSKRNL.EXE::wcscat                            XREF[3]:     FUN_10005780:100057b0(c), 
                                                                                          FUN_10005800:10005831(c), 
                                                                                          FUN_10005800:1000589f(c)  
        10005a04 ff 25 a6        JMP        qword ptr [->NTOSKRNL.EXE::wcscat]
                 67 00 00
        10005a0a 90 90           align      align(2)
                             **************************************************************
                             *                                                            *
                             *  THUNK FUNCTION                                            *
                             **************************************************************
                             thunk void * __fastcall memset(void * _Dst, int _Val, si
                               Thunked-Function: NTOSKRNL.EXE::memset
             void *            RAX:8          <RETURN>
             void *            RCX:8          _Dst
             int               EDX:4          _Val
             size_t            R8:8           _Size
                             NTOSKRNL.EXE::memset                            XREF[2]:     FUN_10001010:1000103d(c), 
                                                                                          FUN_100012a0:10001334(c)  
        10005a0c ff 25 96        JMP        qword ptr [->NTOSKRNL.EXE::memset]
                 67 00 00
        10005a12 90 90           align      align(2)
                             LAB_10005a14                                    XREF[1]:     10009214(*)  
        10005a14 ff 25 86        JMP        qword ptr [->NTOSKRNL.EXE::__C_specific_handler]
                 67 00 00
        10005a1a 90              ??         90h
        10005a1b 90              ??         90h
        10005a1c ff              ??         FFh
        10005a1d 25              ??         25h    %
        10005a1e 76              ??         76h    v
        10005a1f 67              ??         67h    g
        10005a20 00              ??         00h
        10005a21 00              ??         00h
        10005a22 90              ??         90h
        10005a23 90              ??         90h
        10005a24 ff              ??         FFh
        10005a25 25              ??         25h    %
        10005a26 66              ??         66h    f
        10005a27 67              ??         67h    g
        10005a28 00              ??         00h
        10005a29 00              ??         00h
        10005a2a 90              ??         90h
        10005a2b 90              ??         90h
        10005a2c ff              ??         FFh
        10005a2d 25              ??         25h    %
        10005a2e 56              ??         56h    V
        10005a2f 67              ??         67h    g
        10005a30 00              ??         00h
        10005a31 00              ??         00h
        10005a32 90              ??         90h
        10005a33 90              ??         90h
        10005a34 ff              ??         FFh
        10005a35 25              ??         25h    %
        10005a36 46              ??         46h    F
        10005a37 67              ??         67h    g
        10005a38 00              ??         00h
        10005a39 00              ??         00h
        10005a3a 90              ??         90h
        10005a3b 90              ??         90h
        10005a3c ff              ??         FFh
        10005a3d 25              ??         25h    %
        10005a3e 36              ??         36h    6
        10005a3f 67              ??         67h    g
        10005a40 00              ??         00h
        10005a41 00              ??         00h
        10005a42 90              ??         90h
        10005a43 90              ??         90h
        10005a44 ff              ??         FFh
        10005a45 25              ??         25h    %
        10005a46 26              ??         26h    &
        10005a47 67              ??         67h    g
        10005a48 00              ??         00h
        10005a49 00              ??         00h
        10005a4a 90              ??         90h
        10005a4b 90              ??         90h
        10005a4c ff              ??         FFh
        10005a4d 25              ??         25h    %
        10005a4e 16              ??         16h
        10005a4f 67              ??         67h    g
        10005a50 00              ??         00h
        10005a51 00              ??         00h
        10005a52 90              ??         90h
        10005a53 90              ??         90h
        10005a54 ff              ??         FFh
        10005a55 25              ??         25h    %
        10005a56 06              ??         06h
        10005a57 67              ??         67h    g
        10005a58 00              ??         00h
        10005a59 00              ??         00h
        10005a5a 90              ??         90h
        10005a5b 90              ??         90h
        10005a5c ff              ??         FFh
        10005a5d 25              ??         25h    %
        10005a5e f6              ??         F6h
        10005a5f 66              ??         66h    f
        10005a60 00              ??         00h
        10005a61 00              ??         00h
        10005a62 90              ??         90h
        10005a63 90              ??         90h
        10005a64 ff              ??         FFh
        10005a65 25              ??         25h    %
        10005a66 e6              ??         E6h
        10005a67 66              ??         66h    f
        10005a68 00              ??         00h
        10005a69 00              ??         00h
        10005a6a 90              ??         90h
        10005a6b 90              ??         90h
        10005a6c ff              ??         FFh
        10005a6d 25              ??         25h    %
        10005a6e d6              ??         D6h
        10005a6f 66              ??         66h    f
        10005a70 00              ??         00h
        10005a71 00              ??         00h
        10005a72 90              ??         90h
        10005a73 90              ??         90h
        10005a74 ff              ??         FFh
        10005a75 25              ??         25h    %
        10005a76 c6              ??         C6h
        10005a77 66              ??         66h    f
        10005a78 00              ??         00h
        10005a79 00              ??         00h
        10005a7a 90              ??         90h
        10005a7b 90              ??         90h
        10005a7c ff              ??         FFh
        10005a7d 25              ??         25h    %
        10005a7e b6              ??         B6h
        10005a7f 66              ??         66h    f
        10005a80 00              ??         00h
        10005a81 00              ??         00h
        10005a82 90              ??         90h
        10005a83 90              ??         90h
        10005a84 ff              ??         FFh
        10005a85 25              ??         25h    %
        10005a86 a6              ??         A6h
        10005a87 66              ??         66h    f
        10005a88 00              ??         00h
        10005a89 00              ??         00h
        10005a8a 90              ??         90h
        10005a8b 90              ??         90h
        10005a8c ff              ??         FFh
        10005a8d 25              ??         25h    %
        10005a8e 96              ??         96h
        10005a8f 66              ??         66h    f
        10005a90 00              ??         00h
        10005a91 00              ??         00h
        10005a92 90              ??         90h
        10005a93 90              ??         90h
        10005a94 ff              ??         FFh
        10005a95 25              ??         25h    %
        10005a96 86              ??         86h
        10005a97 66              ??         66h    f
        10005a98 00              ??         00h
        10005a99 00              ??         00h
        10005a9a 90              ??         90h
        10005a9b 90              ??         90h
        10005a9c ff              ??         FFh
        10005a9d 25              ??         25h    %
        10005a9e 76              ??         76h    v
        10005a9f 66              ??         66h    f
        10005aa0 00              ??         00h
        10005aa1 00              ??         00h
        10005aa2 90              ??         90h
        10005aa3 90              ??         90h
        10005aa4 ff              ??         FFh
        10005aa5 25              ??         25h    %
        10005aa6 66              ??         66h    f
        10005aa7 66              ??         66h    f
        10005aa8 00              ??         00h
        10005aa9 00              ??         00h
        10005aaa 90              ??         90h
        10005aab 90              ??         90h
        10005aac ff              ??         FFh
        10005aad 25              ??         25h    %
        10005aae 56              ??         56h    V
        10005aaf 66              ??         66h    f
        10005ab0 00              ??         00h
        10005ab1 00              ??         00h
        10005ab2 90              ??         90h
        10005ab3 90              ??         90h
        10005ab4 ff              ??         FFh
        10005ab5 25              ??         25h    %
        10005ab6 46              ??         46h    F
        10005ab7 66              ??         66h    f
        10005ab8 00              ??         00h
        10005ab9 00              ??         00h
        10005aba 90              ??         90h
        10005abb 90              ??         90h
        10005abc ff              ??         FFh
        10005abd 25              ??         25h    %
        10005abe 36              ??         36h    6
        10005abf 66              ??         66h    f
        10005ac0 00              ??         00h
        10005ac1 00              ??         00h
        10005ac2 90              ??         90h
        10005ac3 90              ??         90h
        10005ac4 66              ??         66h    f
        10005ac5 2e              ??         2Eh    .
        10005ac6 0f              ??         0Fh
        10005ac7 1f              ??         1Fh
        10005ac8 84              ??         84h
        10005ac9 00              ??         00h
        10005aca 00              ??         00h
        10005acb 00              ??         00h
        10005acc 00              ??         00h
        10005acd 00              ??         00h
        10005ace 66              ??         66h    f
        10005acf 90              ??         90h
                             LAB_10005ad0                                    XREF[1]:     10008228(*)  
        10005ad0 40 55           PUSH       RBP
        10005ad2 48 83 ec 20     SUB        RSP,0x20
        10005ad6 48 8b ea        MOV        RBP,RDX
        10005ad9 b8 01 00        MOV        EAX,0x1
                 00 00
        10005ade 48 83 c4 20     ADD        RSP,0x20
        10005ae2 5d              POP        RBP
        10005ae3 c3              RET
                             DAT_10005ae4                                    XREF[1]:     1000822c(*)  
        10005ae4 0f              ??         0Fh
        10005ae5 1f              ??         1Fh
        10005ae6 40              ??         40h    @
        10005ae7 00              ??         00h
        10005ae8 ff              ??         FFh
        10005ae9 ff              ??         FFh
        10005aea ff              ??         FFh
        10005aeb ff              ??         FFh
        10005aec ff              ??         FFh
        10005aed ff              ??         FFh
        10005aee ff              ??         FFh
        10005aef ff              ??         FFh
        10005af0 00              ??         00h
        10005af1 00              ??         00h
        10005af2 00              ??         00h
        10005af3 00              ??         00h
        10005af4 00              ??         00h
        10005af5 00              ??         00h
        10005af6 00              ??         00h
        10005af7 00              ??         00h
        10005af8 ff              ??         FFh
        10005af9 ff              ??         FFh
        10005afa ff              ??         FFh
        10005afb ff              ??         FFh
        10005afc ff              ??         FFh
        10005afd ff              ??         FFh
        10005afe ff              ??         FFh
        10005aff ff              ??         FFh
        10005b00 00              ??         00h
        10005b01 00              ??         00h
        10005b02 00              ??         00h
        10005b03 00              ??         00h
        10005b04 00              ??         00h
        10005b05 00              ??         00h
        10005b06 00              ??         00h
        10005b07 00              ??         00h
        10005b08 00              ??         00h
        10005b09 00              ??         00h
        10005b0a 00              ??         00h
        10005b0b 00              ??         00h
        10005b0c 00              ??         00h
        10005b0d 00              ??         00h
        10005b0e 00              ??         00h
        10005b0f 00              ??         00h
        10005b10 00              ??         00h
        10005b11 00              ??         00h
        10005b12 00              ??         00h
        10005b13 00              ??         00h
        10005b14 00              ??         00h
        10005b15 00              ??         00h
        10005b16 00              ??         00h
        10005b17 00              ??         00h
        10005b18 00              ??         00h
        10005b19 00              ??         00h
        10005b1a 00              ??         00h
        10005b1b 00              ??         00h
        10005b1c 00              ??         00h
        10005b1d 00              ??         00h
        10005b1e 00              ??         00h
        10005b1f 00              ??         00h
        10005b20 00              ??         00h
        10005b21 00              ??         00h
        10005b22 00              ??         00h
        10005b23 00              ??         00h
        10005b24 00              ??         00h
        10005b25 00              ??         00h
        10005b26 00              ??         00h
        10005b27 00              ??         00h
        10005b28 00              ??         00h
        10005b29 00              ??         00h
        10005b2a 00              ??         00h
        10005b2b 00              ??         00h
        10005b2c 00              ??         00h
        10005b2d 00              ??         00h
        10005b2e 00              ??         00h
        10005b2f 00              ??         00h
        10005b30 00              ??         00h
        10005b31 00              ??         00h
        10005b32 00              ??         00h
        10005b33 00              ??         00h
        10005b34 00              ??         00h
        10005b35 00              ??         00h
        10005b36 00              ??         00h
        10005b37 00              ??         00h
        10005b38 00              ??         00h
        10005b39 00              ??         00h
        10005b3a 00              ??         00h
        10005b3b 00              ??         00h
        10005b3c 00              ??         00h
        10005b3d 00              ??         00h
        10005b3e 00              ??         00h
        10005b3f 00              ??         00h
        10005b40 00              ??         00h
        10005b41 00              ??         00h
        10005b42 00              ??         00h
        10005b43 00              ??         00h
        10005b44 00              ??         00h
        10005b45 00              ??         00h
        10005b46 00              ??         00h
        10005b47 00              ??         00h
        10005b48 00              ??         00h
        10005b49 00              ??         00h
        10005b4a 00              ??         00h
        10005b4b 00              ??         00h
        10005b4c 00              ??         00h
        10005b4d 00              ??         00h
        10005b4e 00              ??         00h
        10005b4f 00              ??         00h
        10005b50 00              ??         00h
        10005b51 00              ??         00h
        10005b52 00              ??         00h
        10005b53 00              ??         00h
        10005b54 00              ??         00h
        10005b55 00              ??         00h
        10005b56 00              ??         00h
        10005b57 00              ??         00h
        10005b58 00              ??         00h
        10005b59 00              ??         00h
        10005b5a 00              ??         00h
        10005b5b 00              ??         00h
        10005b5c 00              ??         00h
        10005b5d 00              ??         00h
        10005b5e 00              ??         00h
        10005b5f 00              ??         00h
        10005b60 00              ??         00h
        10005b61 00              ??         00h
        10005b62 00              ??         00h
        10005b63 00              ??         00h
        10005b64 00              ??         00h
        10005b65 00              ??         00h
        10005b66 00              ??         00h
        10005b67 00              ??         00h
        10005b68 00              ??         00h
        10005b69 00              ??         00h
        10005b6a 00              ??         00h
        10005b6b 00              ??         00h
        10005b6c 00              ??         00h
        10005b6d 00              ??         00h
        10005b6e 00              ??         00h
        10005b6f 00              ??         00h
        10005b70 00              ??         00h
        10005b71 00              ??         00h
        10005b72 00              ??         00h
        10005b73 00              ??         00h
        10005b74 00              ??         00h
        10005b75 00              ??         00h
        10005b76 00              ??         00h
        10005b77 00              ??         00h
        10005b78 00              ??         00h
        10005b79 00              ??         00h
        10005b7a 00              ??         00h
        10005b7b 00              ??         00h
        10005b7c 00              ??         00h
        10005b7d 00              ??         00h
        10005b7e 00              ??         00h
        10005b7f 00              ??         00h
        10005b80 00              ??         00h
        10005b81 00              ??         00h
        10005b82 00              ??         00h
        10005b83 00              ??         00h
        10005b84 00              ??         00h
        10005b85 00              ??         00h
        10005b86 00              ??         00h
        10005b87 00              ??         00h
        10005b88 00              ??         00h
        10005b89 00              ??         00h
        10005b8a 00              ??         00h
        10005b8b 00              ??         00h
        10005b8c 00              ??         00h
        10005b8d 00              ??         00h
        10005b8e 00              ??         00h
        10005b8f 00              ??         00h
        10005b90 00              ??         00h
        10005b91 00              ??         00h
        10005b92 00              ??         00h
        10005b93 00              ??         00h
        10005b94 00              ??         00h
        10005b95 00              ??         00h
        10005b96 00              ??         00h
        10005b97 00              ??         00h
        10005b98 00              ??         00h
        10005b99 00              ??         00h
        10005b9a 00              ??         00h
        10005b9b 00              ??         00h
        10005b9c 00              ??         00h
        10005b9d 00              ??         00h
        10005b9e 00              ??         00h
        10005b9f 00              ??         00h
        10005ba0 00              ??         00h
        10005ba1 00              ??         00h
        10005ba2 00              ??         00h
        10005ba3 00              ??         00h
        10005ba4 00              ??         00h
        10005ba5 00              ??         00h
        10005ba6 00              ??         00h
        10005ba7 00              ??         00h
        10005ba8 00              ??         00h
        10005ba9 00              ??         00h
        10005baa 00              ??         00h
        10005bab 00              ??         00h
        10005bac 00              ??         00h
        10005bad 00              ??         00h
        10005bae 00              ??         00h
        10005baf 00              ??         00h
        10005bb0 00              ??         00h
        10005bb1 00              ??         00h
        10005bb2 00              ??         00h
        10005bb3 00              ??         00h
        10005bb4 00              ??         00h
        10005bb5 00              ??         00h
        10005bb6 00              ??         00h
        10005bb7 00              ??         00h
        10005bb8 00              ??         00h
        10005bb9 00              ??         00h
        10005bba 00              ??         00h
        10005bbb 00              ??         00h
        10005bbc 00              ??         00h
        10005bbd 00              ??         00h
        10005bbe 00              ??         00h
        10005bbf 00              ??         00h
        10005bc0 00              ??         00h
        10005bc1 00              ??         00h
        10005bc2 00              ??         00h
        10005bc3 00              ??         00h
        10005bc4 00              ??         00h
        10005bc5 00              ??         00h
        10005bc6 00              ??         00h
        10005bc7 00              ??         00h
        10005bc8 00              ??         00h
        10005bc9 00              ??         00h
        10005bca 00              ??         00h
        10005bcb 00              ??         00h
        10005bcc 00              ??         00h
        10005bcd 00              ??         00h
        10005bce 00              ??         00h
        10005bcf 00              ??         00h
        10005bd0 00              ??         00h
        10005bd1 00              ??         00h
        10005bd2 00              ??         00h
        10005bd3 00              ??         00h
        10005bd4 00              ??         00h
        10005bd5 00              ??         00h
        10005bd6 00              ??         00h
        10005bd7 00              ??         00h
        10005bd8 00              ??         00h
        10005bd9 00              ??         00h
        10005bda 00              ??         00h
        10005bdb 00              ??         00h
        10005bdc 00              ??         00h
        10005bdd 00              ??         00h
        10005bde 00              ??         00h
        10005bdf 00              ??         00h
        10005be0 00              ??         00h
        10005be1 00              ??         00h
        10005be2 00              ??         00h
        10005be3 00              ??         00h
        10005be4 00              ??         00h
        10005be5 00              ??         00h
        10005be6 00              ??         00h
        10005be7 00              ??         00h
        10005be8 00              ??         00h
        10005be9 00              ??         00h
        10005bea 00              ??         00h
        10005beb 00              ??         00h
        10005bec 00              ??         00h
        10005bed 00              ??         00h
        10005bee 00              ??         00h
        10005bef 00              ??         00h
        10005bf0 00              ??         00h
        10005bf1 00              ??         00h
        10005bf2 00              ??         00h
        10005bf3 00              ??         00h
        10005bf4 00              ??         00h
        10005bf5 00              ??         00h
        10005bf6 00              ??         00h
        10005bf7 00              ??         00h
        10005bf8 00              ??         00h
        10005bf9 00              ??         00h
        10005bfa 00              ??         00h
        10005bfb 00              ??         00h
        10005bfc 00              ??         00h
        10005bfd 00              ??         00h
        10005bfe 00              ??         00h
        10005bff 00              ??         00h
                             //
                             // .data 
                             // ram:10006000-ram:100061ff
                             //
                             DAT_10006000                                    XREF[3]:     100001bc(*), 
                                                                                          FUN_100012a0:100012ef(R), 
                                                                                          FUN_100017b0:100017eb(RW)  
        10006000 10 00 00 00     undefined4 00000010h
        10006004 00              ??         00h
        10006005 00              ??         00h
        10006006 00              ??         00h
        10006007 00              ??         00h
        10006008 00              ??         00h
        10006009 00              ??         00h
        1000600a 00              ??         00h
        1000600b 00              ??         00h
        1000600c 00              ??         00h
        1000600d 00              ??         00h
        1000600e 00              ??         00h
        1000600f 00              ??         00h
                             DAT_10006010                                    XREF[3]:     100015e5(R), 
                                                                                          FUN_10001ad0:10001d2d(R), 
                                                                                          10007050(*)  
        10006010 40 21 00        undefined8 0000000000002140h
                 00 00 00 
                 00 00
                             DAT_10006018                                    XREF[6]:     100015d6(R), 100019b0(R), 
                                                                                          FUN_100019d0:100019d0(R), 
                                                                                          FUN_10001ad0:10001b90(R), 
                                                                                          FUN_10001ad0:10001d26(R), 
                                                                                          10007040(*)  
        10006018 00 2b 00        undefined8 0000000010002B00h                                ?  ->  10002b00
                 10 00 00 
                 00 00
        10006020 00              ??         00h
        10006021 00              ??         00h
        10006022 00              ??         00h
        10006023 00              ??         00h
        10006024 00              ??         00h
        10006025 00              ??         00h
        10006026 00              ??         00h
        10006027 00              ??         00h
        10006028 00              ??         00h
        10006029 00              ??         00h
        1000602a 00              ??         00h
        1000602b 00              ??         00h
        1000602c 00              ??         00h
        1000602d 00              ??         00h
        1000602e 00              ??         00h
        1000602f 00              ??         00h
        10006030 00              ??         00h
        10006031 00              ??         00h
        10006032 00              ??         00h
        10006033 00              ??         00h
        10006034 00              ??         00h
        10006035 00              ??         00h
        10006036 00              ??         00h
        10006037 00              ??         00h
        10006038 00              ??         00h
        10006039 00              ??         00h
        1000603a 00              ??         00h
        1000603b 00              ??         00h
        1000603c 00              ??         00h
        1000603d 00              ??         00h
        1000603e 00              ??         00h
        1000603f 00              ??         00h
        10006040 00              ??         00h
        10006041 00              ??         00h
        10006042 00              ??         00h
        10006043 00              ??         00h
        10006044 00              ??         00h
        10006045 00              ??         00h
        10006046 00              ??         00h
        10006047 00              ??         00h
        10006048 00              ??         00h
        10006049 00              ??         00h
        1000604a 00              ??         00h
        1000604b 00              ??         00h
        1000604c 00              ??         00h
        1000604d 00              ??         00h
        1000604e 00              ??         00h
        1000604f 00              ??         00h
        10006050 00              ??         00h
        10006051 00              ??         00h
        10006052 00              ??         00h
        10006053 00              ??         00h
        10006054 00              ??         00h
        10006055 00              ??         00h
        10006056 00              ??         00h
        10006057 00              ??         00h
        10006058 00              ??         00h
        10006059 00              ??         00h
        1000605a 00              ??         00h
        1000605b 00              ??         00h
        1000605c 00              ??         00h
        1000605d 00              ??         00h
        1000605e 00              ??         00h
        1000605f 00              ??         00h
        10006060 00              ??         00h
        10006061 00              ??         00h
        10006062 00              ??         00h
        10006063 00              ??         00h
        10006064 00              ??         00h
        10006065 00              ??         00h
        10006066 00              ??         00h
        10006067 00              ??         00h
        10006068 00              ??         00h
        10006069 00              ??         00h
        1000606a 00              ??         00h
        1000606b 00              ??         00h
        1000606c 00              ??         00h
        1000606d 00              ??         00h
        1000606e 00              ??         00h
        1000606f 00              ??         00h
        10006070 00              ??         00h
        10006071 00              ??         00h
        10006072 00              ??         00h
        10006073 00              ??         00h
        10006074 00              ??         00h
        10006075 00              ??         00h
        10006076 00              ??         00h
        10006077 00              ??         00h
        10006078 00              ??         00h
        10006079 00              ??         00h
        1000607a 00              ??         00h
        1000607b 00              ??         00h
        1000607c 00              ??         00h
        1000607d 00              ??         00h
        1000607e 00              ??         00h
        1000607f 00              ??         00h
        10006080 00              ??         00h
        10006081 00              ??         00h
        10006082 00              ??         00h
        10006083 00              ??         00h
        10006084 00              ??         00h
        10006085 00              ??         00h
        10006086 00              ??         00h
        10006087 00              ??         00h
        10006088 00              ??         00h
        10006089 00              ??         00h
        1000608a 00              ??         00h
        1000608b 00              ??         00h
        1000608c 00              ??         00h
        1000608d 00              ??         00h
        1000608e 00              ??         00h
        1000608f 00              ??         00h
        10006090 00              ??         00h
        10006091 00              ??         00h
        10006092 00              ??         00h
        10006093 00              ??         00h
        10006094 00              ??         00h
        10006095 00              ??         00h
        10006096 00              ??         00h
        10006097 00              ??         00h
        10006098 00              ??         00h
        10006099 00              ??         00h
        1000609a 00              ??         00h
        1000609b 00              ??         00h
        1000609c 00              ??         00h
        1000609d 00              ??         00h
        1000609e 00              ??         00h
        1000609f 00              ??         00h
        100060a0 00              ??         00h
        100060a1 00              ??         00h
        100060a2 00              ??         00h
        100060a3 00              ??         00h
        100060a4 00              ??         00h
        100060a5 00              ??         00h
        100060a6 00              ??         00h
        100060a7 00              ??         00h
        100060a8 00              ??         00h
        100060a9 00              ??         00h
        100060aa 00              ??         00h
        100060ab 00              ??         00h
        100060ac 00              ??         00h
        100060ad 00              ??         00h
        100060ae 00              ??         00h
        100060af 00              ??         00h
        100060b0 00              ??         00h
        100060b1 00              ??         00h
        100060b2 00              ??         00h
        100060b3 00              ??         00h
        100060b4 00              ??         00h
        100060b5 00              ??         00h
        100060b6 00              ??         00h
        100060b7 00              ??         00h
        100060b8 00              ??         00h
        100060b9 00              ??         00h
        100060ba 00              ??         00h
        100060bb 00              ??         00h
        100060bc 00              ??         00h
        100060bd 00              ??         00h
        100060be 00              ??         00h
        100060bf 00              ??         00h
        100060c0 00              ??         00h
        100060c1 00              ??         00h
        100060c2 00              ??         00h
        100060c3 00              ??         00h
        100060c4 00              ??         00h
        100060c5 00              ??         00h
        100060c6 00              ??         00h
        100060c7 00              ??         00h
        100060c8 00              ??         00h
        100060c9 00              ??         00h
        100060ca 00              ??         00h
        100060cb 00              ??         00h
        100060cc 00              ??         00h
        100060cd 00              ??         00h
        100060ce 00              ??         00h
        100060cf 00              ??         00h
        100060d0 00              ??         00h
        100060d1 00              ??         00h
        100060d2 00              ??         00h
        100060d3 00              ??         00h
        100060d4 00              ??         00h
        100060d5 00              ??         00h
        100060d6 00              ??         00h
        100060d7 00              ??         00h
        100060d8 00              ??         00h
        100060d9 00              ??         00h
        100060da 00              ??         00h
        100060db 00              ??         00h
        100060dc 00              ??         00h
        100060dd 00              ??         00h
        100060de 00              ??         00h
        100060df 00              ??         00h
        100060e0 00              ??         00h
        100060e1 00              ??         00h
        100060e2 00              ??         00h
        100060e3 00              ??         00h
        100060e4 00              ??         00h
        100060e5 00              ??         00h
        100060e6 00              ??         00h
        100060e7 00              ??         00h
        100060e8 00              ??         00h
        100060e9 00              ??         00h
        100060ea 00              ??         00h
        100060eb 00              ??         00h
        100060ec 00              ??         00h
        100060ed 00              ??         00h
        100060ee 00              ??         00h
        100060ef 00              ??         00h
        100060f0 00              ??         00h
        100060f1 00              ??         00h
        100060f2 00              ??         00h
        100060f3 00              ??         00h
        100060f4 00              ??         00h
        100060f5 00              ??         00h
        100060f6 00              ??         00h
        100060f7 00              ??         00h
        100060f8 00              ??         00h
        100060f9 00              ??         00h
        100060fa 00              ??         00h
        100060fb 00              ??         00h
        100060fc 00              ??         00h
        100060fd 00              ??         00h
        100060fe 00              ??         00h
        100060ff 00              ??         00h
        10006100 00              ??         00h
        10006101 00              ??         00h
        10006102 00              ??         00h
        10006103 00              ??         00h
        10006104 00              ??         00h
        10006105 00              ??         00h
        10006106 00              ??         00h
        10006107 00              ??         00h
        10006108 00              ??         00h
        10006109 00              ??         00h
        1000610a 00              ??         00h
        1000610b 00              ??         00h
        1000610c 00              ??         00h
        1000610d 00              ??         00h
        1000610e 00              ??         00h
        1000610f 00              ??         00h
        10006110 00              ??         00h
        10006111 00              ??         00h
        10006112 00              ??         00h
        10006113 00              ??         00h
        10006114 00              ??         00h
        10006115 00              ??         00h
        10006116 00              ??         00h
        10006117 00              ??         00h
        10006118 00              ??         00h
        10006119 00              ??         00h
        1000611a 00              ??         00h
        1000611b 00              ??         00h
        1000611c 00              ??         00h
        1000611d 00              ??         00h
        1000611e 00              ??         00h
        1000611f 00              ??         00h
        10006120 00              ??         00h
        10006121 00              ??         00h
        10006122 00              ??         00h
        10006123 00              ??         00h
        10006124 00              ??         00h
        10006125 00              ??         00h
        10006126 00              ??         00h
        10006127 00              ??         00h
        10006128 00              ??         00h
        10006129 00              ??         00h
        1000612a 00              ??         00h
        1000612b 00              ??         00h
        1000612c 00              ??         00h
        1000612d 00              ??         00h
        1000612e 00              ??         00h
        1000612f 00              ??         00h
        10006130 00              ??         00h
        10006131 00              ??         00h
        10006132 00              ??         00h
        10006133 00              ??         00h
        10006134 00              ??         00h
        10006135 00              ??         00h
        10006136 00              ??         00h
        10006137 00              ??         00h
        10006138 00              ??         00h
        10006139 00              ??         00h
        1000613a 00              ??         00h
        1000613b 00              ??         00h
        1000613c 00              ??         00h
        1000613d 00              ??         00h
        1000613e 00              ??         00h
        1000613f 00              ??         00h
        10006140 00              ??         00h
        10006141 00              ??         00h
        10006142 00              ??         00h
        10006143 00              ??         00h
        10006144 00              ??         00h
        10006145 00              ??         00h
        10006146 00              ??         00h
        10006147 00              ??         00h
        10006148 00              ??         00h
        10006149 00              ??         00h
        1000614a 00              ??         00h
        1000614b 00              ??         00h
        1000614c 00              ??         00h
        1000614d 00              ??         00h
        1000614e 00              ??         00h
        1000614f 00              ??         00h
        10006150 00              ??         00h
        10006151 00              ??         00h
        10006152 00              ??         00h
        10006153 00              ??         00h
        10006154 00              ??         00h
        10006155 00              ??         00h
        10006156 00              ??         00h
        10006157 00              ??         00h
        10006158 00              ??         00h
        10006159 00              ??         00h
        1000615a 00              ??         00h
        1000615b 00              ??         00h
        1000615c 00              ??         00h
        1000615d 00              ??         00h
        1000615e 00              ??         00h
        1000615f 00              ??         00h
        10006160 00              ??         00h
        10006161 00              ??         00h
        10006162 00              ??         00h
        10006163 00              ??         00h
        10006164 00              ??         00h
        10006165 00              ??         00h
        10006166 00              ??         00h
        10006167 00              ??         00h
        10006168 00              ??         00h
        10006169 00              ??         00h
        1000616a 00              ??         00h
        1000616b 00              ??         00h
        1000616c 00              ??         00h
        1000616d 00              ??         00h
        1000616e 00              ??         00h
        1000616f 00              ??         00h
        10006170 00              ??         00h
        10006171 00              ??         00h
        10006172 00              ??         00h
        10006173 00              ??         00h
        10006174 00              ??         00h
        10006175 00              ??         00h
        10006176 00              ??         00h
        10006177 00              ??         00h
        10006178 00              ??         00h
        10006179 00              ??         00h
        1000617a 00              ??         00h
        1000617b 00              ??         00h
        1000617c 00              ??         00h
        1000617d 00              ??         00h
        1000617e 00              ??         00h
        1000617f 00              ??         00h
        10006180 00              ??         00h
        10006181 00              ??         00h
        10006182 00              ??         00h
        10006183 00              ??         00h
        10006184 00              ??         00h
        10006185 00              ??         00h
        10006186 00              ??         00h
        10006187 00              ??         00h
        10006188 00              ??         00h
        10006189 00              ??         00h
        1000618a 00              ??         00h
        1000618b 00              ??         00h
        1000618c 00              ??         00h
        1000618d 00              ??         00h
        1000618e 00              ??         00h
        1000618f 00              ??         00h
        10006190 00              ??         00h
        10006191 00              ??         00h
        10006192 00              ??         00h
        10006193 00              ??         00h
        10006194 00              ??         00h
        10006195 00              ??         00h
        10006196 00              ??         00h
        10006197 00              ??         00h
        10006198 00              ??         00h
        10006199 00              ??         00h
        1000619a 00              ??         00h
        1000619b 00              ??         00h
        1000619c 00              ??         00h
        1000619d 00              ??         00h
        1000619e 00              ??         00h
        1000619f 00              ??         00h
        100061a0 00              ??         00h
        100061a1 00              ??         00h
        100061a2 00              ??         00h
        100061a3 00              ??         00h
        100061a4 00              ??         00h
        100061a5 00              ??         00h
        100061a6 00              ??         00h
        100061a7 00              ??         00h
        100061a8 00              ??         00h
        100061a9 00              ??         00h
        100061aa 00              ??         00h
        100061ab 00              ??         00h
        100061ac 00              ??         00h
        100061ad 00              ??         00h
        100061ae 00              ??         00h
        100061af 00              ??         00h
        100061b0 00              ??         00h
        100061b1 00              ??         00h
        100061b2 00              ??         00h
        100061b3 00              ??         00h
        100061b4 00              ??         00h
        100061b5 00              ??         00h
        100061b6 00              ??         00h
        100061b7 00              ??         00h
        100061b8 00              ??         00h
        100061b9 00              ??         00h
        100061ba 00              ??         00h
        100061bb 00              ??         00h
        100061bc 00              ??         00h
        100061bd 00              ??         00h
        100061be 00              ??         00h
        100061bf 00              ??         00h
        100061c0 00              ??         00h
        100061c1 00              ??         00h
        100061c2 00              ??         00h
        100061c3 00              ??         00h
        100061c4 00              ??         00h
        100061c5 00              ??         00h
        100061c6 00              ??         00h
        100061c7 00              ??         00h
        100061c8 00              ??         00h
        100061c9 00              ??         00h
        100061ca 00              ??         00h
        100061cb 00              ??         00h
        100061cc 00              ??         00h
        100061cd 00              ??         00h
        100061ce 00              ??         00h
        100061cf 00              ??         00h
        100061d0 00              ??         00h
        100061d1 00              ??         00h
        100061d2 00              ??         00h
        100061d3 00              ??         00h
        100061d4 00              ??         00h
        100061d5 00              ??         00h
        100061d6 00              ??         00h
        100061d7 00              ??         00h
        100061d8 00              ??         00h
        100061d9 00              ??         00h
        100061da 00              ??         00h
        100061db 00              ??         00h
        100061dc 00              ??         00h
        100061dd 00              ??         00h
        100061de 00              ??         00h
        100061df 00              ??         00h
        100061e0 00              ??         00h
        100061e1 00              ??         00h
        100061e2 00              ??         00h
        100061e3 00              ??         00h
        100061e4 00              ??         00h
        100061e5 00              ??         00h
        100061e6 00              ??         00h
        100061e7 00              ??         00h
        100061e8 00              ??         00h
        100061e9 00              ??         00h
        100061ea 00              ??         00h
        100061eb 00              ??         00h
        100061ec 00              ??         00h
        100061ed 00              ??         00h
        100061ee 00              ??         00h
        100061ef 00              ??         00h
        100061f0 00              ??         00h
        100061f1 00              ??         00h
        100061f2 00              ??         00h
        100061f3 00              ??         00h
        100061f4 00              ??         00h
        100061f5 00              ??         00h
        100061f6 00              ??         00h
        100061f7 00              ??         00h
        100061f8 00              ??         00h
        100061f9 00              ??         00h
        100061fa 00              ??         00h
        100061fb 00              ??         00h
        100061fc 00              ??         00h
        100061fd 00              ??         00h
        100061fe 00              ??         00h
        100061ff 00              ??         00h
                             //
                             // .rdata 
                             // ram:10007000-ram:100071ff
                             //
                             DAT_10007000                                    XREF[1]:     100001e4(*)  
        10007000 00              ??         00h
        10007001 00              ??         00h
        10007002 00              ??         00h
        10007003 00              ??         00h
        10007004 00              ??         00h
        10007005 f0              ??         F0h
        10007006 ff              ??         FFh
        10007007 ff              ??         FFh
        10007008 00              ??         00h
        10007009 00              ??         00h
        1000700a 00              ??         00h
        1000700b 00              ??         00h
        1000700c 00              ??         00h
        1000700d 00              ??         00h
        1000700e 00              ??         00h
        1000700f 00              ??         00h
                             u_\??\_10007010                                 XREF[2]:     FUN_10005780:1000578a(*), 
                                                                                          FUN_10005800:10005881(*)  
        10007010 5c 00 3f        unicode    u"\\??\\"
                 00 3f 00 
                 5c 00 00 00
                             u_nxeng_1000701a                                XREF[3]:     FUN_10005780:100057a6(*), 
                                                                                          FUN_10005800:10005827(*), 
                                                                                          FUN_10005800:10005895(*)  
        1000701a 6e 00 78        unicode    u"nxeng"
                 00 65 00 
                 6e 00 67 
                             u_\Device\_10007026                             XREF[1]:     FUN_10005800:1000580b(*)  
        10007026 5c 00 44        unicode    u"\\Device\\"
                 00 65 00 
                 76 00 69 
        10007038 00              ??         00h
        10007039 00              ??         00h
        1000703a 00              ??         00h
        1000703b 00              ??         00h
        1000703c 00              ??         00h
        1000703d 00              ??         00h
        1000703e 00              ??         00h
        1000703f 00              ??         00h
                             PTR_DAT_10007040                                XREF[1]:     100015cf(R)  
        10007040 18 60 00        addr       DAT_10006018                                     = 0000000010002B00h
                 10 00 00 
                 00 00
        10007048 00              ??         00h
        10007049 00              ??         00h
        1000704a 00              ??         00h
        1000704b 00              ??         00h
        1000704c 00              ??         00h
        1000704d 00              ??         00h
        1000704e 00              ??         00h
        1000704f 00              ??         00h
                             PTR_DAT_10007050                                XREF[1]:     100015de(R)  
        10007050 10 60 00        addr       DAT_10006010                                     = 0000000000002140h
                 10 00 00 
                 00 00
        10007058 00              ??         00h
        10007059 00              ??         00h
        1000705a 00              ??         00h
        1000705b 00              ??         00h
        1000705c 00              ??         00h
        1000705d 00              ??         00h
        1000705e 00              ??         00h
        1000705f 00              ??         00h
                             PTR_LAB_10007060                                XREF[1]:     nxeng_init:10005960(R)  
        10007060 30 14 00        addr       LAB_10001430
                 10 00 00 
                 00 00
        10007068 00              ??         00h
        10007069 00              ??         00h
        1000706a 00              ??         00h
        1000706b 00              ??         00h
        1000706c 00              ??         00h
        1000706d 00              ??         00h
        1000706e 00              ??         00h
        1000706f 00              ??         00h
                             PTR_LAB_10007070                                XREF[1]:     nxeng_init:10005947(R)  
        10007070 a0 13 00        addr       LAB_100013a0
                 10 00 00 
                 00 00
        10007078 00              ??         00h
        10007079 00              ??         00h
        1000707a 00              ??         00h
        1000707b 00              ??         00h
        1000707c 00              ??         00h
        1000707d 00              ??         00h
        1000707e 00              ??         00h
        1000707f 00              ??         00h
                             PTR_LAB_10007080                                XREF[1]:     nxeng_init:10005952(R)  
        10007080 d0 13 00        addr       LAB_100013d0
                 10 00 00 
                 00 00
        10007088 00              ??         00h
        10007089 00              ??         00h
        1000708a 00              ??         00h
        1000708b 00              ??         00h
        1000708c 00              ??         00h
        1000708d 00              ??         00h
        1000708e 00              ??         00h
        1000708f 00              ??         00h
        10007090 47 43 43        ds         "GCC: (GNU) 7.3-win32 20180312"
                 3a 20 28 
                 47 4e 55 
        100070b0 47 43 43        ds         "GCC: (GNU) 7.3-win32 20180312"
                 3a 20 28 
                 47 4e 55 
        100070d0 47 43 43        ds         "GCC: (GNU) 7.3-win32 20180312"
                 3a 20 28 
                 47 4e 55 
        100070f0 47 43 43        ds         "GCC: (GNU) 7.3-win32 20180312"
                 3a 20 28 
                 47 4e 55 
        10007110 00              ??         00h
        10007111 00              ??         00h
        10007112 00              ??         00h
        10007113 00              ??         00h
        10007114 00              ??         00h
        10007115 00              ??         00h
        10007116 00              ??         00h
        10007117 00              ??         00h
        10007118 00              ??         00h
        10007119 00              ??         00h
        1000711a 00              ??         00h
        1000711b 00              ??         00h
        1000711c 00              ??         00h
        1000711d 00              ??         00h
        1000711e 00              ??         00h
        1000711f 00              ??         00h
        10007120 00              ??         00h
        10007121 00              ??         00h
        10007122 00              ??         00h
        10007123 00              ??         00h
        10007124 00              ??         00h
        10007125 00              ??         00h
        10007126 00              ??         00h
        10007127 00              ??         00h
        10007128 00              ??         00h
        10007129 00              ??         00h
        1000712a 00              ??         00h
        1000712b 00              ??         00h
        1000712c 00              ??         00h
        1000712d 00              ??         00h
        1000712e 00              ??         00h
        1000712f 00              ??         00h
        10007130 00              ??         00h
        10007131 00              ??         00h
        10007132 00              ??         00h
        10007133 00              ??         00h
        10007134 00              ??         00h
        10007135 00              ??         00h
        10007136 00              ??         00h
        10007137 00              ??         00h
        10007138 00              ??         00h
        10007139 00              ??         00h
        1000713a 00              ??         00h
        1000713b 00              ??         00h
        1000713c 00              ??         00h
        1000713d 00              ??         00h
        1000713e 00              ??         00h
        1000713f 00              ??         00h
        10007140 00              ??         00h
        10007141 00              ??         00h
        10007142 00              ??         00h
        10007143 00              ??         00h
        10007144 00              ??         00h
        10007145 00              ??         00h
        10007146 00              ??         00h
        10007147 00              ??         00h
        10007148 00              ??         00h
        10007149 00              ??         00h
        1000714a 00              ??         00h
        1000714b 00              ??         00h
        1000714c 00              ??         00h
        1000714d 00              ??         00h
        1000714e 00              ??         00h
        1000714f 00              ??         00h
        10007150 00              ??         00h
        10007151 00              ??         00h
        10007152 00              ??         00h
        10007153 00              ??         00h
        10007154 00              ??         00h
        10007155 00              ??         00h
        10007156 00              ??         00h
        10007157 00              ??         00h
        10007158 00              ??         00h
        10007159 00              ??         00h
        1000715a 00              ??         00h
        1000715b 00              ??         00h
        1000715c 00              ??         00h
        1000715d 00              ??         00h
        1000715e 00              ??         00h
        1000715f 00              ??         00h
        10007160 00              ??         00h
        10007161 00              ??         00h
        10007162 00              ??         00h
        10007163 00              ??         00h
        10007164 00              ??         00h
        10007165 00              ??         00h
        10007166 00              ??         00h
        10007167 00              ??         00h
        10007168 00              ??         00h
        10007169 00              ??         00h
        1000716a 00              ??         00h
        1000716b 00              ??         00h
        1000716c 00              ??         00h
        1000716d 00              ??         00h
        1000716e 00              ??         00h
        1000716f 00              ??         00h
        10007170 00              ??         00h
        10007171 00              ??         00h
        10007172 00              ??         00h
        10007173 00              ??         00h
        10007174 00              ??         00h
        10007175 00              ??         00h
        10007176 00              ??         00h
        10007177 00              ??         00h
        10007178 00              ??         00h
        10007179 00              ??         00h
        1000717a 00              ??         00h
        1000717b 00              ??         00h
        1000717c 00              ??         00h
        1000717d 00              ??         00h
        1000717e 00              ??         00h
        1000717f 00              ??         00h
        10007180 00              ??         00h
        10007181 00              ??         00h
        10007182 00              ??         00h
        10007183 00              ??         00h
        10007184 00              ??         00h
        10007185 00              ??         00h
        10007186 00              ??         00h
        10007187 00              ??         00h
        10007188 00              ??         00h
        10007189 00              ??         00h
        1000718a 00              ??         00h
        1000718b 00              ??         00h
        1000718c 00              ??         00h
        1000718d 00              ??         00h
        1000718e 00              ??         00h
        1000718f 00              ??         00h
        10007190 00              ??         00h
        10007191 00              ??         00h
        10007192 00              ??         00h
        10007193 00              ??         00h
        10007194 00              ??         00h
        10007195 00              ??         00h
        10007196 00              ??         00h
        10007197 00              ??         00h
        10007198 00              ??         00h
        10007199 00              ??         00h
        1000719a 00              ??         00h
        1000719b 00              ??         00h
        1000719c 00              ??         00h
        1000719d 00              ??         00h
        1000719e 00              ??         00h
        1000719f 00              ??         00h
        100071a0 00              ??         00h
        100071a1 00              ??         00h
        100071a2 00              ??         00h
        100071a3 00              ??         00h
        100071a4 00              ??         00h
        100071a5 00              ??         00h
        100071a6 00              ??         00h
        100071a7 00              ??         00h
        100071a8 00              ??         00h
        100071a9 00              ??         00h
        100071aa 00              ??         00h
        100071ab 00              ??         00h
        100071ac 00              ??         00h
        100071ad 00              ??         00h
        100071ae 00              ??         00h
        100071af 00              ??         00h
        100071b0 00              ??         00h
        100071b1 00              ??         00h
        100071b2 00              ??         00h
        100071b3 00              ??         00h
        100071b4 00              ??         00h
        100071b5 00              ??         00h
        100071b6 00              ??         00h
        100071b7 00              ??         00h
        100071b8 00              ??         00h
        100071b9 00              ??         00h
        100071ba 00              ??         00h
        100071bb 00              ??         00h
        100071bc 00              ??         00h
        100071bd 00              ??         00h
        100071be 00              ??         00h
        100071bf 00              ??         00h
        100071c0 00              ??         00h
        100071c1 00              ??         00h
        100071c2 00              ??         00h
        100071c3 00              ??         00h
        100071c4 00              ??         00h
        100071c5 00              ??         00h
        100071c6 00              ??         00h
        100071c7 00              ??         00h
        100071c8 00              ??         00h
        100071c9 00              ??         00h
        100071ca 00              ??         00h
        100071cb 00              ??         00h
        100071cc 00              ??         00h
        100071cd 00              ??         00h
        100071ce 00              ??         00h
        100071cf 00              ??         00h
        100071d0 00              ??         00h
        100071d1 00              ??         00h
        100071d2 00              ??         00h
        100071d3 00              ??         00h
        100071d4 00              ??         00h
        100071d5 00              ??         00h
        100071d6 00              ??         00h
        100071d7 00              ??         00h
        100071d8 00              ??         00h
        100071d9 00              ??         00h
        100071da 00              ??         00h
        100071db 00              ??         00h
        100071dc 00              ??         00h
        100071dd 00              ??         00h
        100071de 00              ??         00h
        100071df 00              ??         00h
        100071e0 00              ??         00h
        100071e1 00              ??         00h
        100071e2 00              ??         00h
        100071e3 00              ??         00h
        100071e4 00              ??         00h
        100071e5 00              ??         00h
        100071e6 00              ??         00h
        100071e7 00              ??         00h
        100071e8 00              ??         00h
        100071e9 00              ??         00h
        100071ea 00              ??         00h
        100071eb 00              ??         00h
        100071ec 00              ??         00h
        100071ed 00              ??         00h
        100071ee 00              ??         00h
        100071ef 00              ??         00h
        100071f0 00              ??         00h
        100071f1 00              ??         00h
        100071f2 00              ??         00h
        100071f3 00              ??         00h
        100071f4 00              ??         00h
        100071f5 00              ??         00h
        100071f6 00              ??         00h
        100071f7 00              ??         00h
        100071f8 00              ??         00h
        100071f9 00              ??         00h
        100071fa 00              ??         00h
        100071fb 00              ??         00h
        100071fc 00              ??         00h
        100071fd 00              ??         00h
        100071fe 00              ??         00h
        100071ff 00              ??         00h
                             //
                             // .pdata 
                             // ram:10008000-ram:100083ff
                             //
                             _IMAGE_RUNTIME_FUNCTION_ENTRY_ARRAY_10008000    XREF[2]:     10000120(*), 1000020c(*)  
        10008000 00 10 00        _IMAGE_R                                                    = 66h    f
                 00 0f 10                                                                    = align(11)
                 00 00 00 
        10008234 00              ??         00h
        10008235 00              ??         00h
        10008236 00              ??         00h
        10008237 00              ??         00h
        10008238 00              ??         00h
        10008239 00              ??         00h
        1000823a 00              ??         00h
        1000823b 00              ??         00h
        1000823c 00              ??         00h
        1000823d 00              ??         00h
        1000823e 00              ??         00h
        1000823f 00              ??         00h
        10008240 00              ??         00h
        10008241 00              ??         00h
        10008242 00              ??         00h
        10008243 00              ??         00h
        10008244 00              ??         00h
        10008245 00              ??         00h
        10008246 00              ??         00h
        10008247 00              ??         00h
        10008248 00              ??         00h
        10008249 00              ??         00h
        1000824a 00              ??         00h
        1000824b 00              ??         00h
        1000824c 00              ??         00h
        1000824d 00              ??         00h
        1000824e 00              ??         00h
        1000824f 00              ??         00h
        10008250 00              ??         00h
        10008251 00              ??         00h
        10008252 00              ??         00h
        10008253 00              ??         00h
        10008254 00              ??         00h
        10008255 00              ??         00h
        10008256 00              ??         00h
        10008257 00              ??         00h
        10008258 00              ??         00h
        10008259 00              ??         00h
        1000825a 00              ??         00h
        1000825b 00              ??         00h
        1000825c 00              ??         00h
        1000825d 00              ??         00h
        1000825e 00              ??         00h
        1000825f 00              ??         00h
        10008260 00              ??         00h
        10008261 00              ??         00h
        10008262 00              ??         00h
        10008263 00              ??         00h
        10008264 00              ??         00h
        10008265 00              ??         00h
        10008266 00              ??         00h
        10008267 00              ??         00h
        10008268 00              ??         00h
        10008269 00              ??         00h
        1000826a 00              ??         00h
        1000826b 00              ??         00h
        1000826c 00              ??         00h
        1000826d 00              ??         00h
        1000826e 00              ??         00h
        1000826f 00              ??         00h
        10008270 00              ??         00h
        10008271 00              ??         00h
        10008272 00              ??         00h
        10008273 00              ??         00h
        10008274 00              ??         00h
        10008275 00              ??         00h
        10008276 00              ??         00h
        10008277 00              ??         00h
        10008278 00              ??         00h
        10008279 00              ??         00h
        1000827a 00              ??         00h
        1000827b 00              ??         00h
        1000827c 00              ??         00h
        1000827d 00              ??         00h
        1000827e 00              ??         00h
        1000827f 00              ??         00h
        10008280 00              ??         00h
        10008281 00              ??         00h
        10008282 00              ??         00h
        10008283 00              ??         00h
        10008284 00              ??         00h
        10008285 00              ??         00h
        10008286 00              ??         00h
        10008287 00              ??         00h
        10008288 00              ??         00h
        10008289 00              ??         00h
        1000828a 00              ??         00h
        1000828b 00              ??         00h
        1000828c 00              ??         00h
        1000828d 00              ??         00h
        1000828e 00              ??         00h
        1000828f 00              ??         00h
        10008290 00              ??         00h
        10008291 00              ??         00h
        10008292 00              ??         00h
        10008293 00              ??         00h
        10008294 00              ??         00h
        10008295 00              ??         00h
        10008296 00              ??         00h
        10008297 00              ??         00h
        10008298 00              ??         00h
        10008299 00              ??         00h
        1000829a 00              ??         00h
        1000829b 00              ??         00h
        1000829c 00              ??         00h
        1000829d 00              ??         00h
        1000829e 00              ??         00h
        1000829f 00              ??         00h
        100082a0 00              ??         00h
        100082a1 00              ??         00h
        100082a2 00              ??         00h
        100082a3 00              ??         00h
        100082a4 00              ??         00h
        100082a5 00              ??         00h
        100082a6 00              ??         00h
        100082a7 00              ??         00h
        100082a8 00              ??         00h
        100082a9 00              ??         00h
        100082aa 00              ??         00h
        100082ab 00              ??         00h
        100082ac 00              ??         00h
        100082ad 00              ??         00h
        100082ae 00              ??         00h
        100082af 00              ??         00h
        100082b0 00              ??         00h
        100082b1 00              ??         00h
        100082b2 00              ??         00h
        100082b3 00              ??         00h
        100082b4 00              ??         00h
        100082b5 00              ??         00h
        100082b6 00              ??         00h
        100082b7 00              ??         00h
        100082b8 00              ??         00h
        100082b9 00              ??         00h
        100082ba 00              ??         00h
        100082bb 00              ??         00h
        100082bc 00              ??         00h
        100082bd 00              ??         00h
        100082be 00              ??         00h
        100082bf 00              ??         00h
        100082c0 00              ??         00h
        100082c1 00              ??         00h
        100082c2 00              ??         00h
        100082c3 00              ??         00h
        100082c4 00              ??         00h
        100082c5 00              ??         00h
        100082c6 00              ??         00h
        100082c7 00              ??         00h
        100082c8 00              ??         00h
        100082c9 00              ??         00h
        100082ca 00              ??         00h
        100082cb 00              ??         00h
        100082cc 00              ??         00h
        100082cd 00              ??         00h
        100082ce 00              ??         00h
        100082cf 00              ??         00h
        100082d0 00              ??         00h
        100082d1 00              ??         00h
        100082d2 00              ??         00h
        100082d3 00              ??         00h
        100082d4 00              ??         00h
        100082d5 00              ??         00h
        100082d6 00              ??         00h
        100082d7 00              ??         00h
        100082d8 00              ??         00h
        100082d9 00              ??         00h
        100082da 00              ??         00h
        100082db 00              ??         00h
        100082dc 00              ??         00h
        100082dd 00              ??         00h
        100082de 00              ??         00h
        100082df 00              ??         00h
        100082e0 00              ??         00h
        100082e1 00              ??         00h
        100082e2 00              ??         00h
        100082e3 00              ??         00h
        100082e4 00              ??         00h
        100082e5 00              ??         00h
        100082e6 00              ??         00h
        100082e7 00              ??         00h
        100082e8 00              ??         00h
        100082e9 00              ??         00h
        100082ea 00              ??         00h
        100082eb 00              ??         00h
        100082ec 00              ??         00h
        100082ed 00              ??         00h
        100082ee 00              ??         00h
        100082ef 00              ??         00h
        100082f0 00              ??         00h
        100082f1 00              ??         00h
        100082f2 00              ??         00h
        100082f3 00              ??         00h
        100082f4 00              ??         00h
        100082f5 00              ??         00h
        100082f6 00              ??         00h
        100082f7 00              ??         00h
        100082f8 00              ??         00h
        100082f9 00              ??         00h
        100082fa 00              ??         00h
        100082fb 00              ??         00h
        100082fc 00              ??         00h
        100082fd 00              ??         00h
        100082fe 00              ??         00h
        100082ff 00              ??         00h
        10008300 00              ??         00h
        10008301 00              ??         00h
        10008302 00              ??         00h
        10008303 00              ??         00h
        10008304 00              ??         00h
        10008305 00              ??         00h
        10008306 00              ??         00h
        10008307 00              ??         00h
        10008308 00              ??         00h
        10008309 00              ??         00h
        1000830a 00              ??         00h
        1000830b 00              ??         00h
        1000830c 00              ??         00h
        1000830d 00              ??         00h
        1000830e 00              ??         00h
        1000830f 00              ??         00h
        10008310 00              ??         00h
        10008311 00              ??         00h
        10008312 00              ??         00h
        10008313 00              ??         00h
        10008314 00              ??         00h
        10008315 00              ??         00h
        10008316 00              ??         00h
        10008317 00              ??         00h
        10008318 00              ??         00h
        10008319 00              ??         00h
        1000831a 00              ??         00h
        1000831b 00              ??         00h
        1000831c 00              ??         00h
        1000831d 00              ??         00h
        1000831e 00              ??         00h
        1000831f 00              ??         00h
        10008320 00              ??         00h
        10008321 00              ??         00h
        10008322 00              ??         00h
        10008323 00              ??         00h
        10008324 00              ??         00h
        10008325 00              ??         00h
        10008326 00              ??         00h
        10008327 00              ??         00h
        10008328 00              ??         00h
        10008329 00              ??         00h
        1000832a 00              ??         00h
        1000832b 00              ??         00h
        1000832c 00              ??         00h
        1000832d 00              ??         00h
        1000832e 00              ??         00h
        1000832f 00              ??         00h
        10008330 00              ??         00h
        10008331 00              ??         00h
        10008332 00              ??         00h
        10008333 00              ??         00h
        10008334 00              ??         00h
        10008335 00              ??         00h
        10008336 00              ??         00h
        10008337 00              ??         00h
        10008338 00              ??         00h
        10008339 00              ??         00h
        1000833a 00              ??         00h
        1000833b 00              ??         00h
        1000833c 00              ??         00h
        1000833d 00              ??         00h
        1000833e 00              ??         00h
        1000833f 00              ??         00h
        10008340 00              ??         00h
        10008341 00              ??         00h
        10008342 00              ??         00h
        10008343 00              ??         00h
        10008344 00              ??         00h
        10008345 00              ??         00h
        10008346 00              ??         00h
        10008347 00              ??         00h
        10008348 00              ??         00h
        10008349 00              ??         00h
        1000834a 00              ??         00h
        1000834b 00              ??         00h
        1000834c 00              ??         00h
        1000834d 00              ??         00h
        1000834e 00              ??         00h
        1000834f 00              ??         00h
        10008350 00              ??         00h
        10008351 00              ??         00h
        10008352 00              ??         00h
        10008353 00              ??         00h
        10008354 00              ??         00h
        10008355 00              ??         00h
        10008356 00              ??         00h
        10008357 00              ??         00h
        10008358 00              ??         00h
        10008359 00              ??         00h
        1000835a 00              ??         00h
        1000835b 00              ??         00h
        1000835c 00              ??         00h
        1000835d 00              ??         00h
        1000835e 00              ??         00h
        1000835f 00              ??         00h
        10008360 00              ??         00h
        10008361 00              ??         00h
        10008362 00              ??         00h
        10008363 00              ??         00h
        10008364 00              ??         00h
        10008365 00              ??         00h
        10008366 00              ??         00h
        10008367 00              ??         00h
        10008368 00              ??         00h
        10008369 00              ??         00h
        1000836a 00              ??         00h
        1000836b 00              ??         00h
        1000836c 00              ??         00h
        1000836d 00              ??         00h
        1000836e 00              ??         00h
        1000836f 00              ??         00h
        10008370 00              ??         00h
        10008371 00              ??         00h
        10008372 00              ??         00h
        10008373 00              ??         00h
        10008374 00              ??         00h
        10008375 00              ??         00h
        10008376 00              ??         00h
        10008377 00              ??         00h
        10008378 00              ??         00h
        10008379 00              ??         00h
        1000837a 00              ??         00h
        1000837b 00              ??         00h
        1000837c 00              ??         00h
        1000837d 00              ??         00h
        1000837e 00              ??         00h
        1000837f 00              ??         00h
        10008380 00              ??         00h
        10008381 00              ??         00h
        10008382 00              ??         00h
        10008383 00              ??         00h
        10008384 00              ??         00h
        10008385 00              ??         00h
        10008386 00              ??         00h
        10008387 00              ??         00h
        10008388 00              ??         00h
        10008389 00              ??         00h
        1000838a 00              ??         00h
        1000838b 00              ??         00h
        1000838c 00              ??         00h
        1000838d 00              ??         00h
        1000838e 00              ??         00h
        1000838f 00              ??         00h
        10008390 00              ??         00h
        10008391 00              ??         00h
        10008392 00              ??         00h
        10008393 00              ??         00h
        10008394 00              ??         00h
        10008395 00              ??         00h
        10008396 00              ??         00h
        10008397 00              ??         00h
        10008398 00              ??         00h
        10008399 00              ??         00h
        1000839a 00              ??         00h
        1000839b 00              ??         00h
        1000839c 00              ??         00h
        1000839d 00              ??         00h
        1000839e 00              ??         00h
        1000839f 00              ??         00h
        100083a0 00              ??         00h
        100083a1 00              ??         00h
        100083a2 00              ??         00h
        100083a3 00              ??         00h
        100083a4 00              ??         00h
        100083a5 00              ??         00h
        100083a6 00              ??         00h
        100083a7 00              ??         00h
        100083a8 00              ??         00h
        100083a9 00              ??         00h
        100083aa 00              ??         00h
        100083ab 00              ??         00h
        100083ac 00              ??         00h
        100083ad 00              ??         00h
        100083ae 00              ??         00h
        100083af 00              ??         00h
        100083b0 00              ??         00h
        100083b1 00              ??         00h
        100083b2 00              ??         00h
        100083b3 00              ??         00h
        100083b4 00              ??         00h
        100083b5 00              ??         00h
        100083b6 00              ??         00h
        100083b7 00              ??         00h
        100083b8 00              ??         00h
        100083b9 00              ??         00h
        100083ba 00              ??         00h
        100083bb 00              ??         00h
        100083bc 00              ??         00h
        100083bd 00              ??         00h
        100083be 00              ??         00h
        100083bf 00              ??         00h
        100083c0 00              ??         00h
        100083c1 00              ??         00h
        100083c2 00              ??         00h
        100083c3 00              ??         00h
        100083c4 00              ??         00h
        100083c5 00              ??         00h
        100083c6 00              ??         00h
        100083c7 00              ??         00h
        100083c8 00              ??         00h
        100083c9 00              ??         00h
        100083ca 00              ??         00h
        100083cb 00              ??         00h
        100083cc 00              ??         00h
        100083cd 00              ??         00h
        100083ce 00              ??         00h
        100083cf 00              ??         00h
        100083d0 00              ??         00h
        100083d1 00              ??         00h
        100083d2 00              ??         00h
        100083d3 00              ??         00h
        100083d4 00              ??         00h
        100083d5 00              ??         00h
        100083d6 00              ??         00h
        100083d7 00              ??         00h
        100083d8 00              ??         00h
        100083d9 00              ??         00h
        100083da 00              ??         00h
        100083db 00              ??         00h
        100083dc 00              ??         00h
        100083dd 00              ??         00h
        100083de 00              ??         00h
        100083df 00              ??         00h
        100083e0 00              ??         00h
        100083e1 00              ??         00h
        100083e2 00              ??         00h
        100083e3 00              ??         00h
        100083e4 00              ??         00h
        100083e5 00              ??         00h
        100083e6 00              ??         00h
        100083e7 00              ??         00h
        100083e8 00              ??         00h
        100083e9 00              ??         00h
        100083ea 00              ??         00h
        100083eb 00              ??         00h
        100083ec 00              ??         00h
        100083ed 00              ??         00h
        100083ee 00              ??         00h
        100083ef 00              ??         00h
        100083f0 00              ??         00h
        100083f1 00              ??         00h
        100083f2 00              ??         00h
        100083f3 00              ??         00h
        100083f4 00              ??         00h
        100083f5 00              ??         00h
        100083f6 00              ??         00h
        100083f7 00              ??         00h
        100083f8 00              ??         00h
        100083f9 00              ??         00h
        100083fa 00              ??         00h
        100083fb 00              ??         00h
        100083fc 00              ??         00h
        100083fd 00              ??         00h
        100083fe 00              ??         00h
        100083ff 00              ??         00h
                             //
                             // .xdata 
                             // ram:10009000-ram:100093ff
                             //
                             UNWIND_INFO_10009000                            XREF[2]:     10000234(*), 10008008(*)  
        10009000 01 00 00 00     UNWIND_I
                             UNWIND_INFO_10009004                            XREF[1]:     10008014(*)  
        10009004 01 05 02        UNWIND_I
                 00 05 32 
                 01 30
                             UNWIND_INFO_1000900c                            XREF[1]:     10008020(*)  
        1000900c 01 05 02        UNWIND_I
                 00 05 32 
                 01 30
                             UNWIND_INFO_10009014                            XREF[1]:     1000802c(*)  
        10009014 01 05 02        UNWIND_I
                 00 05 32 
                 01 30
                             UNWIND_INFO_1000901c                            XREF[1]:     10008038(*)  
        1000901c 01 06 03        UNWIND_I
                 00 06 42 
                 02 30 01 60
        10009026 00              ??         00h
        10009027 00              ??         00h
                             UNWIND_INFO_10009028                            XREF[1]:     10008044(*)  
        10009028 01 07 04        UNWIND_I
                 00 07 32 
                 03 30 02 
                             UNWIND_INFO_10009034                            XREF[1]:     10008050(*)  
        10009034 01 05 02        UNWIND_I
                 00 05 32 
                 01 30
                             UNWIND_INFO_1000903c                            XREF[1]:     1000805c(*)  
        1000903c 01 00 00 00     UNWIND_I
                             UNWIND_INFO_10009040                            XREF[1]:     10008068(*)  
        10009040 01 00 00 00     UNWIND_I
                             UNWIND_INFO_10009044                            XREF[1]:     10008074(*)  
        10009044 01 00 00 00     UNWIND_I
                             UNWIND_INFO_10009048                            XREF[1]:     10008080(*)  
        10009048 01 00 00 00     UNWIND_I
                             UNWIND_INFO_1000904c                            XREF[1]:     1000808c(*)  
        1000904c 01 08 05        UNWIND_I
                 00 08 42 
                 04 30 03 
        1000905a 00              ??         00h
        1000905b 00              ??         00h
                             UNWIND_INFO_1000905c                            XREF[1]:     10008098(*)  
        1000905c 01 0c 07        UNWIND_I
                 00 0c 62 
                 08 30 07 
        1000906e 00              ??         00h
        1000906f 00              ??         00h
                             UNWIND_INFO_10009070                            XREF[1]:     100080a4(*)  
        10009070 01 04 01        UNWIND_I
                 00 04 42
        10009076 00              ??         00h
        10009077 00              ??         00h
                             UNWIND_INFO_10009078                            XREF[1]:     100080b0(*)  
        10009078 01 06 03        UNWIND_I
                 00 06 42 
                 02 30 01 60
        10009082 00              ??         00h
        10009083 00              ??         00h
                             UNWIND_INFO_10009084                            XREF[1]:     100080bc(*)  
        10009084 01 10 09        UNWIND_I
                 00 10 62 
                 0c 30 0b 
        1000909a 00              ??         00h
        1000909b 00              ??         00h
                             UNWIND_INFO_1000909c                            XREF[1]:     100080c8(*)  
        1000909c 01 08 03        UNWIND_I
                 00 08 01 
                 28 00 01 70
        100090a6 00              ??         00h
        100090a7 00              ??         00h
                             UNWIND_INFO_100090a8                            XREF[1]:     100080d4(*)  
        100090a8 01 00 00 00     UNWIND_I
                             UNWIND_INFO_100090ac                            XREF[1]:     100080e0(*)  
        100090ac 01 00 00 00     UNWIND_I
                             UNWIND_INFO_100090b0                            XREF[1]:     100080ec(*)  
        100090b0 01 01 01        UNWIND_I
                 00 01 30
        100090b6 00              ??         00h
        100090b7 00              ??         00h
                             UNWIND_INFO_100090b8                            XREF[1]:     100080f8(*)  
        100090b8 01 00 00 00     UNWIND_I
                             UNWIND_INFO_100090bc                            XREF[1]:     10008104(*)  
        100090bc 01 00 00 00     UNWIND_I
                             UNWIND_INFO_100090c0                            XREF[1]:     10008110(*)  
        100090c0 01 08 05        UNWIND_I
                 00 08 42 
                 04 30 03 
        100090ce 00              ??         00h
        100090cf 00              ??         00h
                             UNWIND_INFO_100090d0                            XREF[1]:     1000811c(*)  
        100090d0 01 0e 08        UNWIND_I
                 00 0e 52 
                 0a 30 09 
                             UNWIND_INFO_100090e4                            XREF[1]:     10008128(*)  
        100090e4 01 0e 08        UNWIND_I
                 00 0e 32 
                 0a 30 09 
                             UNWIND_INFO_100090f8                            XREF[1]:     10008134(*)  
        100090f8 01 00 00 00     UNWIND_I
                             UNWIND_INFO_100090fc                            XREF[1]:     10008140(*)  
        100090fc 01 00 00 00     UNWIND_I
                             UNWIND_INFO_10009100                            XREF[1]:     1000814c(*)  
        10009100 01 0a 06        UNWIND_I
                 00 0a 72 
                 06 30 05 
                             UNWIND_INFO_10009110                            XREF[1]:     10008158(*)  
        10009110 01 10 09        UNWIND_I
                 00 10 62 
                 0c 30 0b 
        10009126 00              ??         00h
        10009127 00              ??         00h
                             UNWIND_INFO_10009128                            XREF[1]:     10008164(*)  
        10009128 01 07 04        UNWIND_I
                 00 07 72 
                 03 30 02 
                             UNWIND_INFO_10009134                            XREF[1]:     10008170(*)  
        10009134 01 06 03        UNWIND_I
                 00 06 42 
                 02 30 01 60
        1000913e 00              ??         00h
        1000913f 00              ??         00h
                             UNWIND_INFO_10009140                            XREF[1]:     1000817c(*)  
        10009140 01 07 04        UNWIND_I
                 00 07 32 
                 03 30 02 
                             UNWIND_INFO_1000914c                            XREF[1]:     10008188(*)  
        1000914c 01 08 05        UNWIND_I
                 00 08 42 
                 04 30 03 
        1000915a 00              ??         00h
        1000915b 00              ??         00h
                             UNWIND_INFO_1000915c                            XREF[1]:     10008194(*)  
        1000915c 01 07 04        UNWIND_I
                 00 07 32 
                 03 30 02 
                             UNWIND_INFO_10009168                            XREF[1]:     100081a0(*)  
        10009168 01 08 05        UNWIND_I
                 00 08 82 
                 04 30 03 
        10009176 00              ??         00h
        10009177 00              ??         00h
                             UNWIND_INFO_10009178                            XREF[1]:     100081ac(*)  
        10009178 01 10 09        UNWIND_I
                 00 10 42 
                 0c 30 0b 
        1000918e 00              ??         00h
        1000918f 00              ??         00h
                             UNWIND_INFO_10009190                            XREF[1]:     100081b8(*)  
        10009190 01 0c 07        UNWIND_I
                 00 0c 42 
                 08 30 07 
        100091a2 00              ??         00h
        100091a3 00              ??         00h
                             UNWIND_INFO_100091a4                            XREF[1]:     100081c4(*)  
        100091a4 01 0c 07        UNWIND_I
                 00 0c 42 
                 08 30 07 
        100091b6 00              ??         00h
        100091b7 00              ??         00h
                             UNWIND_INFO_100091b8                            XREF[1]:     100081d0(*)  
        100091b8 01 0a 06        UNWIND_I
                 00 0a 32 
                 06 30 05 
                             UNWIND_INFO_100091c8                            XREF[1]:     100081dc(*)  
        100091c8 01 05 02        UNWIND_I
                 00 05 32 
                 01 30
                             UNWIND_INFO_100091d0                            XREF[1]:     100081e8(*)  
        100091d0 01 0a 05        UNWIND_I
                 00 0a 01 
                 26 00 03 
        100091de 00              ??         00h
        100091df 00              ??         00h
                             UNWIND_INFO_100091e0                            XREF[1]:     100081f4(*)  
        100091e0 01 04 01        UNWIND_I
                 00 04 42
        100091e6 00              ??         00h
        100091e7 00              ??         00h
                             UNWIND_INFO_100091e8                            XREF[1]:     10008200(*)  
        100091e8 01 0b 06        UNWIND_I
                 00 0b 01 
                 4f 00 04 
                             UNWIND_INFO_100091f8                            XREF[1]:     1000820c(*)  
        100091f8 01 00 00 00     UNWIND_I
                             UNWIND_INFO_100091fc                            XREF[1]:     10008218(*)  
        100091fc 01 05 02        UNWIND_I
                 00 05 72 
                 01 30
                             UNWIND_INFO_10009204                            XREF[1]:     10008230(*)  
        10009204 01 06 02        UNWIND_I
                 00 06 32 
                 02 50
                             UNWIND_INFO_1000920c                            XREF[1]:     10008224(*)  
        1000920c 09 18 01        UNWIND_I
                 00 18 62 
                 00 00 14 
        10009218 01              ??         01h
        10009219 00              ??         00h
        1000921a 00              ??         00h
        1000921b 00              ??         00h
        1000921c d2              ??         D2h
        1000921d 59              ??         59h    Y
        1000921e 00              ??         00h
        1000921f 00              ??         00h
        10009220 e2              ??         E2h
        10009221 59              ??         59h    Y
        10009222 00              ??         00h
        10009223 00              ??         00h
        10009224 d0              ??         D0h
        10009225 5a              ??         5Ah    Z
        10009226 00              ??         00h
        10009227 00              ??         00h
        10009228 e2              ??         E2h
        10009229 59              ??         59h    Y
        1000922a 00              ??         00h
        1000922b 00              ??         00h
        1000922c 00              ??         00h
        1000922d 00              ??         00h
        1000922e 00              ??         00h
        1000922f 00              ??         00h
        10009230 00              ??         00h
        10009231 00              ??         00h
        10009232 00              ??         00h
        10009233 00              ??         00h
        10009234 00              ??         00h
        10009235 00              ??         00h
        10009236 00              ??         00h
        10009237 00              ??         00h
        10009238 00              ??         00h
        10009239 00              ??         00h
        1000923a 00              ??         00h
        1000923b 00              ??         00h
        1000923c 00              ??         00h
        1000923d 00              ??         00h
        1000923e 00              ??         00h
        1000923f 00              ??         00h
        10009240 00              ??         00h
        10009241 00              ??         00h
        10009242 00              ??         00h
        10009243 00              ??         00h
        10009244 00              ??         00h
        10009245 00              ??         00h
        10009246 00              ??         00h
        10009247 00              ??         00h
        10009248 00              ??         00h
        10009249 00              ??         00h
        1000924a 00              ??         00h
        1000924b 00              ??         00h
        1000924c 00              ??         00h
        1000924d 00              ??         00h
        1000924e 00              ??         00h
        1000924f 00              ??         00h
        10009250 00              ??         00h
        10009251 00              ??         00h
        10009252 00              ??         00h
        10009253 00              ??         00h
        10009254 00              ??         00h
        10009255 00              ??         00h
        10009256 00              ??         00h
        10009257 00              ??         00h
        10009258 00              ??         00h
        10009259 00              ??         00h
        1000925a 00              ??         00h
        1000925b 00              ??         00h
        1000925c 00              ??         00h
        1000925d 00              ??         00h
        1000925e 00              ??         00h
        1000925f 00              ??         00h
        10009260 00              ??         00h
        10009261 00              ??         00h
        10009262 00              ??         00h
        10009263 00              ??         00h
        10009264 00              ??         00h
        10009265 00              ??         00h
        10009266 00              ??         00h
        10009267 00              ??         00h
        10009268 00              ??         00h
        10009269 00              ??         00h
        1000926a 00              ??         00h
        1000926b 00              ??         00h
        1000926c 00              ??         00h
        1000926d 00              ??         00h
        1000926e 00              ??         00h
        1000926f 00              ??         00h
        10009270 00              ??         00h
        10009271 00              ??         00h
        10009272 00              ??         00h
        10009273 00              ??         00h
        10009274 00              ??         00h
        10009275 00              ??         00h
        10009276 00              ??         00h
        10009277 00              ??         00h
        10009278 00              ??         00h
        10009279 00              ??         00h
        1000927a 00              ??         00h
        1000927b 00              ??         00h
        1000927c 00              ??         00h
        1000927d 00              ??         00h
        1000927e 00              ??         00h
        1000927f 00              ??         00h
        10009280 00              ??         00h
        10009281 00              ??         00h
        10009282 00              ??         00h
        10009283 00              ??         00h
        10009284 00              ??         00h
        10009285 00              ??         00h
        10009286 00              ??         00h
        10009287 00              ??         00h
        10009288 00              ??         00h
        10009289 00              ??         00h
        1000928a 00              ??         00h
        1000928b 00              ??         00h
        1000928c 00              ??         00h
        1000928d 00              ??         00h
        1000928e 00              ??         00h
        1000928f 00              ??         00h
        10009290 00              ??         00h
        10009291 00              ??         00h
        10009292 00              ??         00h
        10009293 00              ??         00h
        10009294 00              ??         00h
        10009295 00              ??         00h
        10009296 00              ??         00h
        10009297 00              ??         00h
        10009298 00              ??         00h
        10009299 00              ??         00h
        1000929a 00              ??         00h
        1000929b 00              ??         00h
        1000929c 00              ??         00h
        1000929d 00              ??         00h
        1000929e 00              ??         00h
        1000929f 00              ??         00h
        100092a0 00              ??         00h
        100092a1 00              ??         00h
        100092a2 00              ??         00h
        100092a3 00              ??         00h
        100092a4 00              ??         00h
        100092a5 00              ??         00h
        100092a6 00              ??         00h
        100092a7 00              ??         00h
        100092a8 00              ??         00h
        100092a9 00              ??         00h
        100092aa 00              ??         00h
        100092ab 00              ??         00h
        100092ac 00              ??         00h
        100092ad 00              ??         00h
        100092ae 00              ??         00h
        100092af 00              ??         00h
        100092b0 00              ??         00h
        100092b1 00              ??         00h
        100092b2 00              ??         00h
        100092b3 00              ??         00h
        100092b4 00              ??         00h
        100092b5 00              ??         00h
        100092b6 00              ??         00h
        100092b7 00              ??         00h
        100092b8 00              ??         00h
        100092b9 00              ??         00h
        100092ba 00              ??         00h
        100092bb 00              ??         00h
        100092bc 00              ??         00h
        100092bd 00              ??         00h
        100092be 00              ??         00h
        100092bf 00              ??         00h
        100092c0 00              ??         00h
        100092c1 00              ??         00h
        100092c2 00              ??         00h
        100092c3 00              ??         00h
        100092c4 00              ??         00h
        100092c5 00              ??         00h
        100092c6 00              ??         00h
        100092c7 00              ??         00h
        100092c8 00              ??         00h
        100092c9 00              ??         00h
        100092ca 00              ??         00h
        100092cb 00              ??         00h
        100092cc 00              ??         00h
        100092cd 00              ??         00h
        100092ce 00              ??         00h
        100092cf 00              ??         00h
        100092d0 00              ??         00h
        100092d1 00              ??         00h
        100092d2 00              ??         00h
        100092d3 00              ??         00h
        100092d4 00              ??         00h
        100092d5 00              ??         00h
        100092d6 00              ??         00h
        100092d7 00              ??         00h
        100092d8 00              ??         00h
        100092d9 00              ??         00h
        100092da 00              ??         00h
        100092db 00              ??         00h
        100092dc 00              ??         00h
        100092dd 00              ??         00h
        100092de 00              ??         00h
        100092df 00              ??         00h
        100092e0 00              ??         00h
        100092e1 00              ??         00h
        100092e2 00              ??         00h
        100092e3 00              ??         00h
        100092e4 00              ??         00h
        100092e5 00              ??         00h
        100092e6 00              ??         00h
        100092e7 00              ??         00h
        100092e8 00              ??         00h
        100092e9 00              ??         00h
        100092ea 00              ??         00h
        100092eb 00              ??         00h
        100092ec 00              ??         00h
        100092ed 00              ??         00h
        100092ee 00              ??         00h
        100092ef 00              ??         00h
        100092f0 00              ??         00h
        100092f1 00              ??         00h
        100092f2 00              ??         00h
        100092f3 00              ??         00h
        100092f4 00              ??         00h
        100092f5 00              ??         00h
        100092f6 00              ??         00h
        100092f7 00              ??         00h
        100092f8 00              ??         00h
        100092f9 00              ??         00h
        100092fa 00              ??         00h
        100092fb 00              ??         00h
        100092fc 00              ??         00h
        100092fd 00              ??         00h
        100092fe 00              ??         00h
        100092ff 00              ??         00h
        10009300 00              ??         00h
        10009301 00              ??         00h
        10009302 00              ??         00h
        10009303 00              ??         00h
        10009304 00              ??         00h
        10009305 00              ??         00h
        10009306 00              ??         00h
        10009307 00              ??         00h
        10009308 00              ??         00h
        10009309 00              ??         00h
        1000930a 00              ??         00h
        1000930b 00              ??         00h
        1000930c 00              ??         00h
        1000930d 00              ??         00h
        1000930e 00              ??         00h
        1000930f 00              ??         00h
        10009310 00              ??         00h
        10009311 00              ??         00h
        10009312 00              ??         00h
        10009313 00              ??         00h
        10009314 00              ??         00h
        10009315 00              ??         00h
        10009316 00              ??         00h
        10009317 00              ??         00h
        10009318 00              ??         00h
        10009319 00              ??         00h
        1000931a 00              ??         00h
        1000931b 00              ??         00h
        1000931c 00              ??         00h
        1000931d 00              ??         00h
        1000931e 00              ??         00h
        1000931f 00              ??         00h
        10009320 00              ??         00h
        10009321 00              ??         00h
        10009322 00              ??         00h
        10009323 00              ??         00h
        10009324 00              ??         00h
        10009325 00              ??         00h
        10009326 00              ??         00h
        10009327 00              ??         00h
        10009328 00              ??         00h
        10009329 00              ??         00h
        1000932a 00              ??         00h
        1000932b 00              ??         00h
        1000932c 00              ??         00h
        1000932d 00              ??         00h
        1000932e 00              ??         00h
        1000932f 00              ??         00h
        10009330 00              ??         00h
        10009331 00              ??         00h
        10009332 00              ??         00h
        10009333 00              ??         00h
        10009334 00              ??         00h
        10009335 00              ??         00h
        10009336 00              ??         00h
        10009337 00              ??         00h
        10009338 00              ??         00h
        10009339 00              ??         00h
        1000933a 00              ??         00h
        1000933b 00              ??         00h
        1000933c 00              ??         00h
        1000933d 00              ??         00h
        1000933e 00              ??         00h
        1000933f 00              ??         00h
        10009340 00              ??         00h
        10009341 00              ??         00h
        10009342 00              ??         00h
        10009343 00              ??         00h
        10009344 00              ??         00h
        10009345 00              ??         00h
        10009346 00              ??         00h
        10009347 00              ??         00h
        10009348 00              ??         00h
        10009349 00              ??         00h
        1000934a 00              ??         00h
        1000934b 00              ??         00h
        1000934c 00              ??         00h
        1000934d 00              ??         00h
        1000934e 00              ??         00h
        1000934f 00              ??         00h
        10009350 00              ??         00h
        10009351 00              ??         00h
        10009352 00              ??         00h
        10009353 00              ??         00h
        10009354 00              ??         00h
        10009355 00              ??         00h
        10009356 00              ??         00h
        10009357 00              ??         00h
        10009358 00              ??         00h
        10009359 00              ??         00h
        1000935a 00              ??         00h
        1000935b 00              ??         00h
        1000935c 00              ??         00h
        1000935d 00              ??         00h
        1000935e 00              ??         00h
        1000935f 00              ??         00h
        10009360 00              ??         00h
        10009361 00              ??         00h
        10009362 00              ??         00h
        10009363 00              ??         00h
        10009364 00              ??         00h
        10009365 00              ??         00h
        10009366 00              ??         00h
        10009367 00              ??         00h
        10009368 00              ??         00h
        10009369 00              ??         00h
        1000936a 00              ??         00h
        1000936b 00              ??         00h
        1000936c 00              ??         00h
        1000936d 00              ??         00h
        1000936e 00              ??         00h
        1000936f 00              ??         00h
        10009370 00              ??         00h
        10009371 00              ??         00h
        10009372 00              ??         00h
        10009373 00              ??         00h
        10009374 00              ??         00h
        10009375 00              ??         00h
        10009376 00              ??         00h
        10009377 00              ??         00h
        10009378 00              ??         00h
        10009379 00              ??         00h
        1000937a 00              ??         00h
        1000937b 00              ??         00h
        1000937c 00              ??         00h
        1000937d 00              ??         00h
        1000937e 00              ??         00h
        1000937f 00              ??         00h
        10009380 00              ??         00h
        10009381 00              ??         00h
        10009382 00              ??         00h
        10009383 00              ??         00h
        10009384 00              ??         00h
        10009385 00              ??         00h
        10009386 00              ??         00h
        10009387 00              ??         00h
        10009388 00              ??         00h
        10009389 00              ??         00h
        1000938a 00              ??         00h
        1000938b 00              ??         00h
        1000938c 00              ??         00h
        1000938d 00              ??         00h
        1000938e 00              ??         00h
        1000938f 00              ??         00h
        10009390 00              ??         00h
        10009391 00              ??         00h
        10009392 00              ??         00h
        10009393 00              ??         00h
        10009394 00              ??         00h
        10009395 00              ??         00h
        10009396 00              ??         00h
        10009397 00              ??         00h
        10009398 00              ??         00h
        10009399 00              ??         00h
        1000939a 00              ??         00h
        1000939b 00              ??         00h
        1000939c 00              ??         00h
        1000939d 00              ??         00h
        1000939e 00              ??         00h
        1000939f 00              ??         00h
        100093a0 00              ??         00h
        100093a1 00              ??         00h
        100093a2 00              ??         00h
        100093a3 00              ??         00h
        100093a4 00              ??         00h
        100093a5 00              ??         00h
        100093a6 00              ??         00h
        100093a7 00              ??         00h
        100093a8 00              ??         00h
        100093a9 00              ??         00h
        100093aa 00              ??         00h
        100093ab 00              ??         00h
        100093ac 00              ??         00h
        100093ad 00              ??         00h
        100093ae 00              ??         00h
        100093af 00              ??         00h
        100093b0 00              ??         00h
        100093b1 00              ??         00h
        100093b2 00              ??         00h
        100093b3 00              ??         00h
        100093b4 00              ??         00h
        100093b5 00              ??         00h
        100093b6 00              ??         00h
        100093b7 00              ??         00h
        100093b8 00              ??         00h
        100093b9 00              ??         00h
        100093ba 00              ??         00h
        100093bb 00              ??         00h
        100093bc 00              ??         00h
        100093bd 00              ??         00h
        100093be 00              ??         00h
        100093bf 00              ??         00h
        100093c0 00              ??         00h
        100093c1 00              ??         00h
        100093c2 00              ??         00h
        100093c3 00              ??         00h
        100093c4 00              ??         00h
        100093c5 00              ??         00h
        100093c6 00              ??         00h
        100093c7 00              ??         00h
        100093c8 00              ??         00h
        100093c9 00              ??         00h
        100093ca 00              ??         00h
        100093cb 00              ??         00h
        100093cc 00              ??         00h
        100093cd 00              ??         00h
        100093ce 00              ??         00h
        100093cf 00              ??         00h
        100093d0 00              ??         00h
        100093d1 00              ??         00h
        100093d2 00              ??         00h
        100093d3 00              ??         00h
        100093d4 00              ??         00h
        100093d5 00              ??         00h
        100093d6 00              ??         00h
        100093d7 00              ??         00h
        100093d8 00              ??         00h
        100093d9 00              ??         00h
        100093da 00              ??         00h
        100093db 00              ??         00h
        100093dc 00              ??         00h
        100093dd 00              ??         00h
        100093de 00              ??         00h
        100093df 00              ??         00h
        100093e0 00              ??         00h
        100093e1 00              ??         00h
        100093e2 00              ??         00h
        100093e3 00              ??         00h
        100093e4 00              ??         00h
        100093e5 00              ??         00h
        100093e6 00              ??         00h
        100093e7 00              ??         00h
        100093e8 00              ??         00h
        100093e9 00              ??         00h
        100093ea 00              ??         00h
        100093eb 00              ??         00h
        100093ec 00              ??         00h
        100093ed 00              ??         00h
        100093ee 00              ??         00h
        100093ef 00              ??         00h
        100093f0 00              ??         00h
        100093f1 00              ??         00h
        100093f2 00              ??         00h
        100093f3 00              ??         00h
        100093f4 00              ??         00h
        100093f5 00              ??         00h
        100093f6 00              ??         00h
        100093f7 00              ??         00h
        100093f8 00              ??         00h
        100093f9 00              ??         00h
        100093fa 00              ??         00h
        100093fb 00              ??         00h
        100093fc 00              ??         00h
        100093fd 00              ??         00h
        100093fe 00              ??         00h
        100093ff 00              ??         00h
                             //
                             // .bss 
                             // ram:1000a000-ram:1000a01f
                             //
                             DAT_1000a000                                    XREF[3]:     1000025c(*), 
                                                                                          FUN_10001010:1000101e(R), 
                                                                                          FUN_100017b0:100017f5(W)  
        1000a000                 undefined4 ??
        1000a004                 ??         ??
        1000a005                 ??         ??
        1000a006                 ??         ??
        1000a007                 ??         ??
        1000a008                 ??         ??
        1000a009                 ??         ??
        1000a00a                 ??         ??
        1000a00b                 ??         ??
        1000a00c                 ??         ??
        1000a00d                 ??         ??
        1000a00e                 ??         ??
        1000a00f                 ??         ??
                             DAT_1000a010                                    XREF[5]:     100057e4(R), 
                                                                                          FUN_10005800:10005845(*), 
                                                                                          FUN_10005800:10005867(*), 
                                                                                          FUN_10005800:100058d4(R), 
                                                                                          FUN_10005800:100058e5(W)  
        1000a010                 undefined8 ??
        1000a018                 ??         ??
        1000a019                 ??         ??
        1000a01a                 ??         ??
        1000a01b                 ??         ??
        1000a01c                 ??         ??
        1000a01d                 ??         ??
        1000a01e                 ??         ??
        1000a01f                 ??         ??
                             //
                             // .edata 
                             // ram:1000b000-ram:1000b1ff
                             //
                             IMAGE_DIRECTORY_ENTRY_EXPORT_1000b000           XREF[2]:     10000108(*), 10000284(*)  
        1000b000 00 00 00        IMAGE_DI
                 00 19 31 
                 1d 64 00 
                             **************************************************************
                             * Export Function Pointers                                   *
                             **************************************************************
        1000b028 10 59 00 00     ddw        5910h
                             **************************************************************
                             * Export Name Pointers                                       *
                             **************************************************************
        1000b02c 40 b0 00 00     ddw        B040h                                            = "nxeng_init"
                             **************************************************************
                             * Export Ordinal Values                                      *
                             **************************************************************
        1000b030 00 00           dw         0h
                             **************************************************************
                             * Export Library Name                                        *
                             **************************************************************
        1000b032 6e 78 65        ds         "nxeng-x64.sys"
                 6e 67 2d 
                 78 36 34 
                             s_nxeng_init_1000b040                           XREF[1]:     1000b02c(*)  
        1000b040 6e 78 65        ds         "nxeng_init"
                 6e 67 5f 
                 69 6e 69 
        1000b04b 00              ??         00h
        1000b04c 00              ??         00h
        1000b04d 00              ??         00h
        1000b04e 00              ??         00h
        1000b04f 00              ??         00h
        1000b050 00              ??         00h
        1000b051 00              ??         00h
        1000b052 00              ??         00h
        1000b053 00              ??         00h
        1000b054 00              ??         00h
        1000b055 00              ??         00h
        1000b056 00              ??         00h
        1000b057 00              ??         00h
        1000b058 00              ??         00h
        1000b059 00              ??         00h
        1000b05a 00              ??         00h
        1000b05b 00              ??         00h
        1000b05c 00              ??         00h
        1000b05d 00              ??         00h
        1000b05e 00              ??         00h
        1000b05f 00              ??         00h
        1000b060 00              ??         00h
        1000b061 00              ??         00h
        1000b062 00              ??         00h
        1000b063 00              ??         00h
        1000b064 00              ??         00h
        1000b065 00              ??         00h
        1000b066 00              ??         00h
        1000b067 00              ??         00h
        1000b068 00              ??         00h
        1000b069 00              ??         00h
        1000b06a 00              ??         00h
        1000b06b 00              ??         00h
        1000b06c 00              ??         00h
        1000b06d 00              ??         00h
        1000b06e 00              ??         00h
        1000b06f 00              ??         00h
        1000b070 00              ??         00h
        1000b071 00              ??         00h
        1000b072 00              ??         00h
        1000b073 00              ??         00h
        1000b074 00              ??         00h
        1000b075 00              ??         00h
        1000b076 00              ??         00h
        1000b077 00              ??         00h
        1000b078 00              ??         00h
        1000b079 00              ??         00h
        1000b07a 00              ??         00h
        1000b07b 00              ??         00h
        1000b07c 00              ??         00h
        1000b07d 00              ??         00h
        1000b07e 00              ??         00h
        1000b07f 00              ??         00h
        1000b080 00              ??         00h
        1000b081 00              ??         00h
        1000b082 00              ??         00h
        1000b083 00              ??         00h
        1000b084 00              ??         00h
        1000b085 00              ??         00h
        1000b086 00              ??         00h
        1000b087 00              ??         00h
        1000b088 00              ??         00h
        1000b089 00              ??         00h
        1000b08a 00              ??         00h
        1000b08b 00              ??         00h
        1000b08c 00              ??         00h
        1000b08d 00              ??         00h
        1000b08e 00              ??         00h
        1000b08f 00              ??         00h
        1000b090 00              ??         00h
        1000b091 00              ??         00h
        1000b092 00              ??         00h
        1000b093 00              ??         00h
        1000b094 00              ??         00h
        1000b095 00              ??         00h
        1000b096 00              ??         00h
        1000b097 00              ??         00h
        1000b098 00              ??         00h
        1000b099 00              ??         00h
        1000b09a 00              ??         00h
        1000b09b 00              ??         00h
        1000b09c 00              ??         00h
        1000b09d 00              ??         00h
        1000b09e 00              ??         00h
        1000b09f 00              ??         00h
        1000b0a0 00              ??         00h
        1000b0a1 00              ??         00h
        1000b0a2 00              ??         00h
        1000b0a3 00              ??         00h
        1000b0a4 00              ??         00h
        1000b0a5 00              ??         00h
        1000b0a6 00              ??         00h
        1000b0a7 00              ??         00h
        1000b0a8 00              ??         00h
        1000b0a9 00              ??         00h
        1000b0aa 00              ??         00h
        1000b0ab 00              ??         00h
        1000b0ac 00              ??         00h
        1000b0ad 00              ??         00h
        1000b0ae 00              ??         00h
        1000b0af 00              ??         00h
        1000b0b0 00              ??         00h
        1000b0b1 00              ??         00h
        1000b0b2 00              ??         00h
        1000b0b3 00              ??         00h
        1000b0b4 00              ??         00h
        1000b0b5 00              ??         00h
        1000b0b6 00              ??         00h
        1000b0b7 00              ??         00h
        1000b0b8 00              ??         00h
        1000b0b9 00              ??         00h
        1000b0ba 00              ??         00h
        1000b0bb 00              ??         00h
        1000b0bc 00              ??         00h
        1000b0bd 00              ??         00h
        1000b0be 00              ??         00h
        1000b0bf 00              ??         00h
        1000b0c0 00              ??         00h
        1000b0c1 00              ??         00h
        1000b0c2 00              ??         00h
        1000b0c3 00              ??         00h
        1000b0c4 00              ??         00h
        1000b0c5 00              ??         00h
        1000b0c6 00              ??         00h
        1000b0c7 00              ??         00h
        1000b0c8 00              ??         00h
        1000b0c9 00              ??         00h
        1000b0ca 00              ??         00h
        1000b0cb 00              ??         00h
        1000b0cc 00              ??         00h
        1000b0cd 00              ??         00h
        1000b0ce 00              ??         00h
        1000b0cf 00              ??         00h
        1000b0d0 00              ??         00h
        1000b0d1 00              ??         00h
        1000b0d2 00              ??         00h
        1000b0d3 00              ??         00h
        1000b0d4 00              ??         00h
        1000b0d5 00              ??         00h
        1000b0d6 00              ??         00h
        1000b0d7 00              ??         00h
        1000b0d8 00              ??         00h
        1000b0d9 00              ??         00h
        1000b0da 00              ??         00h
        1000b0db 00              ??         00h
        1000b0dc 00              ??         00h
        1000b0dd 00              ??         00h
        1000b0de 00              ??         00h
        1000b0df 00              ??         00h
        1000b0e0 00              ??         00h
        1000b0e1 00              ??         00h
        1000b0e2 00              ??         00h
        1000b0e3 00              ??         00h
        1000b0e4 00              ??         00h
        1000b0e5 00              ??         00h
        1000b0e6 00              ??         00h
        1000b0e7 00              ??         00h
        1000b0e8 00              ??         00h
        1000b0e9 00              ??         00h
        1000b0ea 00              ??         00h
        1000b0eb 00              ??         00h
        1000b0ec 00              ??         00h
        1000b0ed 00              ??         00h
        1000b0ee 00              ??         00h
        1000b0ef 00              ??         00h
        1000b0f0 00              ??         00h
        1000b0f1 00              ??         00h
        1000b0f2 00              ??         00h
        1000b0f3 00              ??         00h
        1000b0f4 00              ??         00h
        1000b0f5 00              ??         00h
        1000b0f6 00              ??         00h
        1000b0f7 00              ??         00h
        1000b0f8 00              ??         00h
        1000b0f9 00              ??         00h
        1000b0fa 00              ??         00h
        1000b0fb 00              ??         00h
        1000b0fc 00              ??         00h
        1000b0fd 00              ??         00h
        1000b0fe 00              ??         00h
        1000b0ff 00              ??         00h
        1000b100 00              ??         00h
        1000b101 00              ??         00h
        1000b102 00              ??         00h
        1000b103 00              ??         00h
        1000b104 00              ??         00h
        1000b105 00              ??         00h
        1000b106 00              ??         00h
        1000b107 00              ??         00h
        1000b108 00              ??         00h
        1000b109 00              ??         00h
        1000b10a 00              ??         00h
        1000b10b 00              ??         00h
        1000b10c 00              ??         00h
        1000b10d 00              ??         00h
        1000b10e 00              ??         00h
        1000b10f 00              ??         00h
        1000b110 00              ??         00h
        1000b111 00              ??         00h
        1000b112 00              ??         00h
        1000b113 00              ??         00h
        1000b114 00              ??         00h
        1000b115 00              ??         00h
        1000b116 00              ??         00h
        1000b117 00              ??         00h
        1000b118 00              ??         00h
        1000b119 00              ??         00h
        1000b11a 00              ??         00h
        1000b11b 00              ??         00h
        1000b11c 00              ??         00h
        1000b11d 00              ??         00h
        1000b11e 00              ??         00h
        1000b11f 00              ??         00h
        1000b120 00              ??         00h
        1000b121 00              ??         00h
        1000b122 00              ??         00h
        1000b123 00              ??         00h
        1000b124 00              ??         00h
        1000b125 00              ??         00h
        1000b126 00              ??         00h
        1000b127 00              ??         00h
        1000b128 00              ??         00h
        1000b129 00              ??         00h
        1000b12a 00              ??         00h
        1000b12b 00              ??         00h
        1000b12c 00              ??         00h
        1000b12d 00              ??         00h
        1000b12e 00              ??         00h
        1000b12f 00              ??         00h
        1000b130 00              ??         00h
        1000b131 00              ??         00h
        1000b132 00              ??         00h
        1000b133 00              ??         00h
        1000b134 00              ??         00h
        1000b135 00              ??         00h
        1000b136 00              ??         00h
        1000b137 00              ??         00h
        1000b138 00              ??         00h
        1000b139 00              ??         00h
        1000b13a 00              ??         00h
        1000b13b 00              ??         00h
        1000b13c 00              ??         00h
        1000b13d 00              ??         00h
        1000b13e 00              ??         00h
        1000b13f 00              ??         00h
        1000b140 00              ??         00h
        1000b141 00              ??         00h
        1000b142 00              ??         00h
        1000b143 00              ??         00h
        1000b144 00              ??         00h
        1000b145 00              ??         00h
        1000b146 00              ??         00h
        1000b147 00              ??         00h
        1000b148 00              ??         00h
        1000b149 00              ??         00h
        1000b14a 00              ??         00h
        1000b14b 00              ??         00h
        1000b14c 00              ??         00h
        1000b14d 00              ??         00h
        1000b14e 00              ??         00h
        1000b14f 00              ??         00h
        1000b150 00              ??         00h
        1000b151 00              ??         00h
        1000b152 00              ??         00h
        1000b153 00              ??         00h
        1000b154 00              ??         00h
        1000b155 00              ??         00h
        1000b156 00              ??         00h
        1000b157 00              ??         00h
        1000b158 00              ??         00h
        1000b159 00              ??         00h
        1000b15a 00              ??         00h
        1000b15b 00              ??         00h
        1000b15c 00              ??         00h
        1000b15d 00              ??         00h
        1000b15e 00              ??         00h
        1000b15f 00              ??         00h
        1000b160 00              ??         00h
        1000b161 00              ??         00h
        1000b162 00              ??         00h
        1000b163 00              ??         00h
        1000b164 00              ??         00h
        1000b165 00              ??         00h
        1000b166 00              ??         00h
        1000b167 00              ??         00h
        1000b168 00              ??         00h
        1000b169 00              ??         00h
        1000b16a 00              ??         00h
        1000b16b 00              ??         00h
        1000b16c 00              ??         00h
        1000b16d 00              ??         00h
        1000b16e 00              ??         00h
        1000b16f 00              ??         00h
        1000b170 00              ??         00h
        1000b171 00              ??         00h
        1000b172 00              ??         00h
        1000b173 00              ??         00h
        1000b174 00              ??         00h
        1000b175 00              ??         00h
        1000b176 00              ??         00h
        1000b177 00              ??         00h
        1000b178 00              ??         00h
        1000b179 00              ??         00h
        1000b17a 00              ??         00h
        1000b17b 00              ??         00h
        1000b17c 00              ??         00h
        1000b17d 00              ??         00h
        1000b17e 00              ??         00h
        1000b17f 00              ??         00h
        1000b180 00              ??         00h
        1000b181 00              ??         00h
        1000b182 00              ??         00h
        1000b183 00              ??         00h
        1000b184 00              ??         00h
        1000b185 00              ??         00h
        1000b186 00              ??         00h
        1000b187 00              ??         00h
        1000b188 00              ??         00h
        1000b189 00              ??         00h
        1000b18a 00              ??         00h
        1000b18b 00              ??         00h
        1000b18c 00              ??         00h
        1000b18d 00              ??         00h
        1000b18e 00              ??         00h
        1000b18f 00              ??         00h
        1000b190 00              ??         00h
        1000b191 00              ??         00h
        1000b192 00              ??         00h
        1000b193 00              ??         00h
        1000b194 00              ??         00h
        1000b195 00              ??         00h
        1000b196 00              ??         00h
        1000b197 00              ??         00h
        1000b198 00              ??         00h
        1000b199 00              ??         00h
        1000b19a 00              ??         00h
        1000b19b 00              ??         00h
        1000b19c 00              ??         00h
        1000b19d 00              ??         00h
        1000b19e 00              ??         00h
        1000b19f 00              ??         00h
        1000b1a0 00              ??         00h
        1000b1a1 00              ??         00h
        1000b1a2 00              ??         00h
        1000b1a3 00              ??         00h
        1000b1a4 00              ??         00h
        1000b1a5 00              ??         00h
        1000b1a6 00              ??         00h
        1000b1a7 00              ??         00h
        1000b1a8 00              ??         00h
        1000b1a9 00              ??         00h
        1000b1aa 00              ??         00h
        1000b1ab 00              ??         00h
        1000b1ac 00              ??         00h
        1000b1ad 00              ??         00h
        1000b1ae 00              ??         00h
        1000b1af 00              ??         00h
        1000b1b0 00              ??         00h
        1000b1b1 00              ??         00h
        1000b1b2 00              ??         00h
        1000b1b3 00              ??         00h
        1000b1b4 00              ??         00h
        1000b1b5 00              ??         00h
        1000b1b6 00              ??         00h
        1000b1b7 00              ??         00h
        1000b1b8 00              ??         00h
        1000b1b9 00              ??         00h
        1000b1ba 00              ??         00h
        1000b1bb 00              ??         00h
        1000b1bc 00              ??         00h
        1000b1bd 00              ??         00h
        1000b1be 00              ??         00h
        1000b1bf 00              ??         00h
        1000b1c0 00              ??         00h
        1000b1c1 00              ??         00h
        1000b1c2 00              ??         00h
        1000b1c3 00              ??         00h
        1000b1c4 00              ??         00h
        1000b1c5 00              ??         00h
        1000b1c6 00              ??         00h
        1000b1c7 00              ??         00h
        1000b1c8 00              ??         00h
        1000b1c9 00              ??         00h
        1000b1ca 00              ??         00h
        1000b1cb 00              ??         00h
        1000b1cc 00              ??         00h
        1000b1cd 00              ??         00h
        1000b1ce 00              ??         00h
        1000b1cf 00              ??         00h
        1000b1d0 00              ??         00h
        1000b1d1 00              ??         00h
        1000b1d2 00              ??         00h
        1000b1d3 00              ??         00h
        1000b1d4 00              ??         00h
        1000b1d5 00              ??         00h
        1000b1d6 00              ??         00h
        1000b1d7 00              ??         00h
        1000b1d8 00              ??         00h
        1000b1d9 00              ??         00h
        1000b1da 00              ??         00h
        1000b1db 00              ??         00h
        1000b1dc 00              ??         00h
        1000b1dd 00              ??         00h
        1000b1de 00              ??         00h
        1000b1df 00              ??         00h
        1000b1e0 00              ??         00h
        1000b1e1 00              ??         00h
        1000b1e2 00              ??         00h
        1000b1e3 00              ??         00h
        1000b1e4 00              ??         00h
        1000b1e5 00              ??         00h
        1000b1e6 00              ??         00h
        1000b1e7 00              ??         00h
        1000b1e8 00              ??         00h
        1000b1e9 00              ??         00h
        1000b1ea 00              ??         00h
        1000b1eb 00              ??         00h
        1000b1ec 00              ??         00h
        1000b1ed 00              ??         00h
        1000b1ee 00              ??         00h
        1000b1ef 00              ??         00h
        1000b1f0 00              ??         00h
        1000b1f1 00              ??         00h
        1000b1f2 00              ??         00h
        1000b1f3 00              ??         00h
        1000b1f4 00              ??         00h
        1000b1f5 00              ??         00h
        1000b1f6 00              ??         00h
        1000b1f7 00              ??         00h
        1000b1f8 00              ??         00h
        1000b1f9 00              ??         00h
        1000b1fa 00              ??         00h
        1000b1fb 00              ??         00h
        1000b1fc 00              ??         00h
        1000b1fd 00              ??         00h
        1000b1fe 00              ??         00h
        1000b1ff 00              ??         00h
                             //
                             // .idata 
                             // ram:1000c000-ram:1000c5ff
                             //
                             **************************************************************
                             * IMAGE_IMPORT_DESCRIPTOR                                    *
                             **************************************************************
                             DWORD_1000c000                                  XREF[2]:     10000110(*), 100002ac(*)  
        1000c000 28 c0 00 00     ddw        C028h
        1000c004 00 00 00 00     ddw        0h
        1000c008 00 00 00 00     ddw        0h
        1000c00c 20 c4 00 00     ddw        C420h
        1000c010 f8 c0 00 00     ddw        C0F8h
        1000c014 00              ??         00h
        1000c015 00              ??         00h
        1000c016 00              ??         00h
        1000c017 00              ??         00h
        1000c018 00              ??         00h
        1000c019 00              ??         00h
        1000c01a 00              ??         00h
        1000c01b 00              ??         00h
        1000c01c 00              ??         00h
        1000c01d 00              ??         00h
        1000c01e 00              ??         00h
        1000c01f 00              ??         00h
        1000c020 00              ??         00h
        1000c021 00              ??         00h
        1000c022 00              ??         00h
        1000c023 00              ??         00h
        1000c024 00              ??         00h
        1000c025 00              ??         00h
        1000c026 00              ??         00h
        1000c027 00              ??         00h
        1000c028 c8 c1 00        dq         C1C8h                                            IMAGE_THUNK_DATA64
                 00 00 00 
                 00 00
        1000c030 e0 c1 00        dq         C1E0h                                            IMAGE_THUNK_DATA64
                 00 00 00 
                 00 00
        1000c038 ee c1 00        dq         C1EEh                                            IMAGE_THUNK_DATA64
                 00 00 00 
                 00 00
        1000c040 02 c2 00        dq         C202h                                            IMAGE_THUNK_DATA64
                 00 00 00 
                 00 00
        1000c048 14 c2 00        dq         C214h                                            IMAGE_THUNK_DATA64
                 00 00 00 
                 00 00
        1000c050 2c c2 00        dq         C22Ch                                            IMAGE_THUNK_DATA64
                 00 00 00 
                 00 00
        1000c058 3e c2 00        dq         C23Eh                                            IMAGE_THUNK_DATA64
                 00 00 00 
                 00 00
        1000c060 56 c2 00        dq         C256h                                            IMAGE_THUNK_DATA64
                 00 00 00 
                 00 00
        1000c068 6c c2 00        dq         C26Ch                                            IMAGE_THUNK_DATA64
                 00 00 00 
                 00 00
        1000c070 84 c2 00        dq         C284h                                            IMAGE_THUNK_DATA64
                 00 00 00 
                 00 00
        1000c078 9a c2 00        dq         C29Ah                                            IMAGE_THUNK_DATA64
                 00 00 00 
                 00 00
        1000c080 b2 c2 00        dq         C2B2h                                            IMAGE_THUNK_DATA64
                 00 00 00 
                 00 00
        1000c088 c2 c2 00        dq         C2C2h                                            IMAGE_THUNK_DATA64
                 00 00 00 
                 00 00
        1000c090 e2 c2 00        dq         C2E2h                                            IMAGE_THUNK_DATA64
                 00 00 00 
                 00 00
        1000c098 f8 c2 00        dq         C2F8h                                            IMAGE_THUNK_DATA64
                 00 00 00 
                 00 00
        1000c0a0 14 c3 00        dq         C314h                                            IMAGE_THUNK_DATA64
                 00 00 00 
                 00 00
        1000c0a8 24 c3 00        dq         C324h                                            IMAGE_THUNK_DATA64
                 00 00 00 
                 00 00
        1000c0b0 36 c3 00        dq         C336h                                            IMAGE_THUNK_DATA64
                 00 00 00 
                 00 00
        1000c0b8 4c c3 00        dq         C34Ch                                            IMAGE_THUNK_DATA64
                 00 00 00 
                 00 00
        1000c0c0 5c c3 00        dq         C35Ch                                            IMAGE_THUNK_DATA64
                 00 00 00 
                 00 00
        1000c0c8 6c c3 00        dq         C36Ch                                            IMAGE_THUNK_DATA64
                 00 00 00 
                 00 00
        1000c0d0 84 c3 00        dq         C384h                                            IMAGE_THUNK_DATA64
                 00 00 00 
                 00 00
        1000c0d8 9c c3 00        dq         C39Ch                                            IMAGE_THUNK_DATA64
                 00 00 00 
                 00 00
        1000c0e0 a6 c3 00        dq         C3A6h                                            IMAGE_THUNK_DATA64
                 00 00 00 
                 00 00
        1000c0e8 b0 c3 00        dq         C3B0h                                            IMAGE_THUNK_DATA64
                 00 00 00 
                 00 00
        1000c0f0 00              ??         00h
        1000c0f1 00              ??         00h
        1000c0f2 00              ??         00h
        1000c0f3 00              ??         00h
        1000c0f4 00              ??         00h
        1000c0f5 00              ??         00h
        1000c0f6 00              ??         00h
        1000c0f7 00              ??         00h
                             **************************************************************
                             *                                                            *
                             *  POINTER to EXTERNAL FUNCTION                              *
                             **************************************************************
                             undefined ExAllocatePoolWithTag()
             undefined         AL:1           <RETURN>
                             119  ExAllocatePoolWithTag  <<not bound>>
                             PTR_ExAllocatePoolWithTag_1000c0f8              XREF[2]:     10000168(*), 
                                                                                          FUN_10001010:10001027(R)  
        1000c0f8 c8 c1 00        addr       NTOSKRNL.EXE::ExAllocatePoolWithTag
                 00 00 00 
                 00 00
                             **************************************************************
                             *                                                            *
                             *  POINTER to EXTERNAL FUNCTION                              *
                             **************************************************************
                             undefined ExFreePool()
             undefined         AL:1           <RETURN>
                             142  ExFreePool  <<not bound>>
                             PTR_ExFreePool_1000c100                         XREF[3]:     FUN_100010c0:100010fe, 
                                                                                          FUN_100012a0:1000136c(R), 
                                                                                          FUN_100012a0:10001390(R)  
        1000c100 e0 c1 00        addr       NTOSKRNL.EXE::ExFreePool
                 00 00 00 
                 00 00
                             143  ExFreePoolWithTag  <<not bound>>
                             PTR_ExFreePoolWithTag_1000c108                  XREF[1]:     FUN_10001080:100010ad  
        1000c108 ee c1 00        addr       NTOSKRNL.EXE::ExFreePoolWithTag
                 00 00 00 
                 00 00
                             **************************************************************
                             *                                                            *
                             *  POINTER to EXTERNAL FUNCTION                              *
                             **************************************************************
                             undefined IoCreateDevice()
             undefined         AL:1           <RETURN>
                             468  IoCreateDevice  <<not bound>>
                             PTR_IoCreateDevice_1000c110                     XREF[1]:     FUN_10005800:1000586f(R)  
        1000c110 02 c2 00        addr       NTOSKRNL.EXE::IoCreateDevice
                 00 00 00 
                 00 00
                             **************************************************************
                             *                                                            *
                             *  POINTER to EXTERNAL FUNCTION                              *
                             **************************************************************
                             undefined IoCreateSymbolicLink()
             undefined         AL:1           <RETURN>
                             478  IoCreateSymbolicLink  <<not bound>>
                             PTR_IoCreateSymbolicLink_1000c118               XREF[1]:     FUN_10005800:100058b2(R)  
        1000c118 14 c2 00        addr       NTOSKRNL.EXE::IoCreateSymbolicLink
                 00 00 00 
                 00 00
                             **************************************************************
                             *                                                            *
                             *  POINTER to EXTERNAL FUNCTION                              *
                             **************************************************************
                             undefined IoDeleteDevice()
             undefined         AL:1           <RETURN>
                             489  IoDeleteDevice  <<not bound>>
                             PTR_IoDeleteDevice_1000c120                     XREF[2]:     FUN_10005780:100057cd(R), 
                                                                                          FUN_10005800:100058db(R)  
        1000c120 2c c2 00        addr       NTOSKRNL.EXE::IoDeleteDevice
                 00 00 00 
                 00 00
                             **************************************************************
                             *                                                            *
                             *  POINTER to EXTERNAL FUNCTION                              *
                             **************************************************************
                             undefined IoDeleteSymbolicLink()
             undefined         AL:1           <RETURN>
                             491  IoDeleteSymbolicLink  <<not bound>>
                             PTR_IoDeleteSymbolicLink_1000c128               XREF[1]:     FUN_10005780:100057c4(R)  
        1000c128 3e c2 00        addr       NTOSKRNL.EXE::IoDeleteSymbolicLink
                 00 00 00 
                 00 00
                             **************************************************************
                             *                                                            *
                             *  POINTER to EXTERNAL FUNCTION                              *
                             **************************************************************
                             undefined IofCompleteRequest()
             undefined         AL:1           <RETURN>
                             682  IofCompleteRequest  <<not bound>>
                             PTR_IofCompleteRequest_1000c130                 XREF[4]:     100013b8(R), 10001412(R), 
                                                                                          1000148c(R), 100014e5(R)  
        1000c130 56 c2 00        addr       NTOSKRNL.EXE::IofCompleteRequest
                 00 00 00 
                 00 00
                             **************************************************************
                             *                                                            *
                             *  POINTER to EXTERNAL FUNCTION                              *
                             **************************************************************
                             undefined MmAllocatePagesForMdl()
             undefined         AL:1           <RETURN>
                             949  MmAllocatePagesForMdl  <<not bound>>
                             PTR_MmAllocatePagesForMdl_1000c138              XREF[1]:     FUN_100012a0:100012d8(R)  
        1000c138 6c c2 00        addr       NTOSKRNL.EXE::MmAllocatePagesForMdl
                 00 00 00 
                 00 00
                             **************************************************************
                             *                                                            *
                             *  POINTER to EXTERNAL FUNCTION                              *
                             **************************************************************
                             undefined MmFreePagesFromMdl()
             undefined         AL:1           <RETURN>
                             967  MmFreePagesFromMdl  <<not bound>>
                             PTR_MmFreePagesFromMdl_1000c140                 XREF[3]:     FUN_100010c0:100010ef(R), 
                                                                                          FUN_100012a0:10001363(R), 
                                                                                          FUN_100012a0:10001387(R)  
        1000c140 84 c2 00        addr       NTOSKRNL.EXE::MmFreePagesFromMdl
                 00 00 00 
                 00 00
                             **************************************************************
                             *                                                            *
                             *  POINTER to EXTERNAL FUNCTION                              *
                             **************************************************************
                             undefined MmGetPhysicalAddress()
             undefined         AL:1           <RETURN>
                             968  MmGetPhysicalAddress  <<not bound>>
                             PTR_MmGetPhysicalAddress_1000c148               XREF[1]:     FUN_10001250:10001262(R)  
        1000c148 9a c2 00        addr       NTOSKRNL.EXE::MmGetPhysicalAddress
                 00 00 00 
                 00 00
                             985  MmMapIoSpace  <<not bound>>
                             PTR_MmMapIoSpace_1000c150                       XREF[1]:     FUN_10001230:10001236  
        1000c150 b2 c2 00        addr       NTOSKRNL.EXE::MmMapIoSpace
                 00 00 00 
                 00 00
                             **************************************************************
                             *                                                            *
                             *  POINTER to EXTERNAL FUNCTION                              *
                             **************************************************************
                             undefined MmMapLockedPagesSpecifyCache()
             undefined         AL:1           <RETURN>
                             987  MmMapLockedPagesSpecifyCache  <<not bound>>
                             PTR_MmMapLockedPagesSpecifyCache_1000c158       XREF[1]:     FUN_100012a0:1000130c(R)  
        1000c158 c2 c2 00        addr       NTOSKRNL.EXE::MmMapLockedPagesSpecifyCache
                 00 00 00 
                 00 00
                             999  MmProbeAndLockPages  <<not bound>>
                             PTR_MmProbeAndLockPages_1000c160                XREF[1]:     10001008  
        1000c160 e2 c2 00        addr       NTOSKRNL.EXE::MmProbeAndLockPages
                 00 00 00 
                 00 00
                             **************************************************************
                             *                                                            *
                             *  POINTER to EXTERNAL FUNCTION                              *
                             **************************************************************
                             undefined MmProtectMdlSystemAddress()
             undefined         AL:1           <RETURN>
                             1002  MmProtectMdlSystemAddress  <<not bound>>
                             PTR_MmProtectMdlSystemAddress_1000c168          XREF[1]:     FUN_100012a0:10001322(R)  
        1000c168 f8 c2 00        addr       NTOSKRNL.EXE::MmProtectMdlSystemAddress
                 00 00 00 
                 00 00
                             **************************************************************
                             *                                                            *
                             *  POINTER to EXTERNAL FUNCTION                              *
                             **************************************************************
                             undefined MmUnlockPages()
             undefined         AL:1           <RETURN>
                             1015  MmUnlockPages  <<not bound>>
                             PTR_MmUnlockPages_1000c170                      XREF[1]:     FUN_100011d0:100011f3(R)  
        1000c170 14 c3 00        addr       NTOSKRNL.EXE::MmUnlockPages
                 00 00 00 
                 00 00
                             1016  MmUnmapIoSpace  <<not bound>>
                             PTR_MmUnmapIoSpace_1000c178                     XREF[1]:     FUN_10001240:10001243  
        1000c178 24 c3 00        addr       NTOSKRNL.EXE::MmUnmapIoSpace
                 00 00 00 
                 00 00
                             **************************************************************
                             *                                                            *
                             *  POINTER to EXTERNAL FUNCTION                              *
                             **************************************************************
                             undefined MmUnmapLockedPages()
             undefined         AL:1           <RETURN>
                             1017  MmUnmapLockedPages  <<not bound>>
                             PTR_MmUnmapLockedPages_1000c180                 XREF[1]:     FUN_100010c0:100010e6(R)  
        1000c180 36 c3 00        addr       NTOSKRNL.EXE::MmUnmapLockedPages
                 00 00 00 
                 00 00
                             **************************************************************
                             *                                                            *
                             *  POINTER to EXTERNAL FUNCTION                              *
                             **************************************************************
                             undefined PsGetVersion()
             undefined         AL:1           <RETURN>
                             1276  PsGetVersion  <<not bound>>
                             PTR_PsGetVersion_1000c188                       XREF[1]:     nxeng_init:10005925(R)  
        1000c188 4c c3 00        addr       NTOSKRNL.EXE::PsGetVersion
                 00 00 00 
                 00 00
                             **************************************************************
                             *                                                            *
                             *  POINTER to EXTERNAL FUNCTION                              *
                             **************************************************************
                             undefined RtlGetVersion()
             undefined         AL:1           <RETURN>
                             1466  RtlGetVersion  <<not bound>>
                             PTR_RtlGetVersion_1000c190                      XREF[1]:     FUN_100017b0:100017da(R)  
        1000c190 5c c3 00        addr       NTOSKRNL.EXE::RtlGetVersion
                 00 00 00 
                 00 00
                             **************************************************************
                             *                                                            *
                             *  POINTER to EXTERNAL FUNCTION                              *
                             **************************************************************
                             undefined RtlInitUnicodeString()
             undefined         AL:1           <RETURN>
                             1478  RtlInitUnicodeString  <<not bound>>
                             PTR_RtlInitUnicodeString_1000c198               XREF[2]:     FUN_10005780:100057bb(R), 
                                                                                          FUN_10005800:1000583c(R)  
        1000c198 6c c3 00        addr       NTOSKRNL.EXE::RtlInitUnicodeString
                 00 00 00 
                 00 00
                             1998  __C_specific_handler  <<not bound>>
                             PTR___C_specific_handler_1000c1a0               XREF[1]:     10005a14  
        1000c1a0 84 c3 00        addr       NTOSKRNL.EXE::__C_specific_handler
                 00 00 00 
                 00 00
                             **************************************************************
                             *                                                            *
                             *  POINTER to EXTERNAL FUNCTION                              *
                             **************************************************************
                             void * __fastcall memset(void * _Dst, int _Val, size_t _
             void *            RAX:8          <RETURN>
             void *            RCX:8          _Dst
             int               EDX:4          _Val
             size_t            R8:8           _Size
                             2071  memset  <<not bound>>
                             PTR_memset_1000c1a8                             XREF[1]:     memset:10005a0c  
        1000c1a8 9c c3 00        addr       NTOSKRNL.EXE::memset
                 00 00 00 
                 00 00
                             **************************************************************
                             *                                                            *
                             *  POINTER to EXTERNAL FUNCTION                              *
                             **************************************************************
                             wchar_t * __fastcall wcscat(wchar_t * _Dest, wchar_t * _
             wchar_t *         RAX:8          <RETURN>
             wchar_t *         RCX:8          _Dest
             wchar_t *         RDX:8          _Source
                             2108  wcscat  <<not bound>>
                             PTR_wcscat_1000c1b0                             XREF[1]:     wcscat:10005a04  
        1000c1b0 a6 c3 00        addr       NTOSKRNL.EXE::wcscat
                 00 00 00 
                 00 00
                             **************************************************************
                             *                                                            *
                             *  POINTER to EXTERNAL FUNCTION                              *
                             **************************************************************
                             wchar_t * __fastcall wcscpy(wchar_t * _Dest, wchar_t * _
             wchar_t *         RAX:8          <RETURN>
             wchar_t *         RCX:8          _Dest
             wchar_t *         RDX:8          _Source
                             2112  wcscpy  <<not bound>>
                             PTR_wcscpy_1000c1b8                             XREF[1]:     wcscpy:100059fc  
        1000c1b8 b0 c3 00        addr       NTOSKRNL.EXE::wcscpy
                 00 00 00 
                 00 00
        1000c1c0 00              ??         00h
        1000c1c1 00              ??         00h
        1000c1c2 00              ??         00h
        1000c1c3 00              ??         00h
        1000c1c4 00              ??         00h
        1000c1c5 00              ??         00h
        1000c1c6 00              ??         00h
        1000c1c7 00              ??         00h
                             **************************************************************
                             * IMAGE_IMPORT_BY_NAME                                       *
                             **************************************************************
        1000c1c8 77 00           dw         77h
        1000c1ca 45 78 41        ds         "ExAllocatePoolWithTag"
                 6c 6c 6f 
                 63 61 74 
                             **************************************************************
                             * IMAGE_IMPORT_BY_NAME                                       *
                             **************************************************************
        1000c1e0 8e 00           dw         8Eh
        1000c1e2 45 78 46        ds         "ExFreePool"
                 72 65 65 
                 50 6f 6f 
        1000c1ed 00              ??         00h
                             **************************************************************
                             * IMAGE_IMPORT_BY_NAME                                       *
                             **************************************************************
        1000c1ee 8f 00           dw         8Fh
        1000c1f0 45 78 46        ds         "ExFreePoolWithTag"
                 72 65 65 
                 50 6f 6f 
                             **************************************************************
                             * IMAGE_IMPORT_BY_NAME                                       *
                             **************************************************************
        1000c202 d4 01           dw         1D4h
        1000c204 49 6f 43        ds         "IoCreateDevice"
                 72 65 61 
                 74 65 44 
        1000c213 00              ??         00h
                             **************************************************************
                             * IMAGE_IMPORT_BY_NAME                                       *
                             **************************************************************
        1000c214 de 01           dw         1DEh
        1000c216 49 6f 43        ds         "IoCreateSymbolicLink"
                 72 65 61 
                 74 65 53 
        1000c22b 00              ??         00h
                             **************************************************************
                             * IMAGE_IMPORT_BY_NAME                                       *
                             **************************************************************
        1000c22c e9 01           dw         1E9h
        1000c22e 49 6f 44        ds         "IoDeleteDevice"
                 65 6c 65 
                 74 65 44 
        1000c23d 00              ??         00h
                             **************************************************************
                             * IMAGE_IMPORT_BY_NAME                                       *
                             **************************************************************
        1000c23e eb 01           dw         1EBh
        1000c240 49 6f 44        ds         "IoDeleteSymbolicLink"
                 65 6c 65 
                 74 65 53 
        1000c255 00              ??         00h
                             **************************************************************
                             * IMAGE_IMPORT_BY_NAME                                       *
                             **************************************************************
        1000c256 aa 02           dw         2AAh
        1000c258 49 6f 66        ds         "IofCompleteRequest"
                 43 6f 6d 
                 70 6c 65 
        1000c26b 00              ??         00h
                             **************************************************************
                             * IMAGE_IMPORT_BY_NAME                                       *
                             **************************************************************
        1000c26c b5 03           dw         3B5h
        1000c26e 4d 6d 41        ds         "MmAllocatePagesForMdl"
                 6c 6c 6f 
                 63 61 74 
                             **************************************************************
                             * IMAGE_IMPORT_BY_NAME                                       *
                             **************************************************************
        1000c284 c7 03           dw         3C7h
        1000c286 4d 6d 46        ds         "MmFreePagesFromMdl"
                 72 65 65 
                 50 61 67 
        1000c299 00              ??         00h
                             **************************************************************
                             * IMAGE_IMPORT_BY_NAME                                       *
                             **************************************************************
        1000c29a c8 03           dw         3C8h
        1000c29c 4d 6d 47        ds         "MmGetPhysicalAddress"
                 65 74 50 
                 68 79 73 
        1000c2b1 00              ??         00h
                             **************************************************************
                             * IMAGE_IMPORT_BY_NAME                                       *
                             **************************************************************
        1000c2b2 d9 03           dw         3D9h
        1000c2b4 4d 6d 4d        ds         "MmMapIoSpace"
                 61 70 49 
                 6f 53 70 
        1000c2c1 00              ??         00h
                             **************************************************************
                             * IMAGE_IMPORT_BY_NAME                                       *
                             **************************************************************
        1000c2c2 db 03           dw         3DBh
        1000c2c4 4d 6d 4d        ds         "MmMapLockedPagesSpecifyCache"
                 61 70 4c 
                 6f 63 6b 
        1000c2e1 00              ??         00h
                             **************************************************************
                             * IMAGE_IMPORT_BY_NAME                                       *
                             **************************************************************
        1000c2e2 e7 03           dw         3E7h
        1000c2e4 4d 6d 50        ds         "MmProbeAndLockPages"
                 72 6f 62 
                 65 41 6e 
                             **************************************************************
                             * IMAGE_IMPORT_BY_NAME                                       *
                             **************************************************************
        1000c2f8 ea 03           dw         3EAh
        1000c2fa 4d 6d 50        ds         "MmProtectMdlSystemAddress"
                 72 6f 74 
                 65 63 74 
                             **************************************************************
                             * IMAGE_IMPORT_BY_NAME                                       *
                             **************************************************************
        1000c314 f7 03           dw         3F7h
        1000c316 4d 6d 55        ds         "MmUnlockPages"
                 6e 6c 6f 
                 63 6b 50 
                             **************************************************************
                             * IMAGE_IMPORT_BY_NAME                                       *
                             **************************************************************
        1000c324 f8 03           dw         3F8h
        1000c326 4d 6d 55        ds         "MmUnmapIoSpace"
                 6e 6d 61 
                 70 49 6f 
        1000c335 00              ??         00h
                             **************************************************************
                             * IMAGE_IMPORT_BY_NAME                                       *
                             **************************************************************
        1000c336 f9 03           dw         3F9h
        1000c338 4d 6d 55        ds         "MmUnmapLockedPages"
                 6e 6d 61 
                 70 4c 6f 
        1000c34b 00              ??         00h
                             **************************************************************
                             * IMAGE_IMPORT_BY_NAME                                       *
                             **************************************************************
        1000c34c fc 04           dw         4FCh
        1000c34e 50 73 47        ds         "PsGetVersion"
                 65 74 56 
                 65 72 73 
        1000c35b 00              ??         00h
                             **************************************************************
                             * IMAGE_IMPORT_BY_NAME                                       *
                             **************************************************************
        1000c35c ba 05           dw         5BAh
        1000c35e 52 74 6c        ds         "RtlGetVersion"
                 47 65 74 
                 56 65 72 
                             **************************************************************
                             * IMAGE_IMPORT_BY_NAME                                       *
                             **************************************************************
        1000c36c c6 05           dw         5C6h
        1000c36e 52 74 6c        ds         "RtlInitUnicodeString"
                 49 6e 69 
                 74 55 6e 
        1000c383 00              ??         00h
                             **************************************************************
                             * IMAGE_IMPORT_BY_NAME                                       *
                             **************************************************************
        1000c384 ce 07           dw         7CEh
        1000c386 5f 5f 43        ds         "__C_specific_handler"
                 5f 73 70 
                 65 63 69 
        1000c39b 00              ??         00h
                             **************************************************************
                             * IMAGE_IMPORT_BY_NAME                                       *
                             **************************************************************
        1000c39c 17 08           dw         817h
        1000c39e 6d 65 6d        ds         "memset"
                 73 65 74 00
        1000c3a5 00              ??         00h
                             **************************************************************
                             * IMAGE_IMPORT_BY_NAME                                       *
                             **************************************************************
        1000c3a6 3c 08           dw         83Ch
        1000c3a8 77 63 73        ds         "wcscat"
                 63 61 74 00
        1000c3af 00              ??         00h
                             **************************************************************
                             * IMAGE_IMPORT_BY_NAME                                       *
                             **************************************************************
        1000c3b0 40 08           dw         840h
        1000c3b2 77 63 73        ds         "wcscpy"
                 63 70 79 00
        1000c3b9 00              ??         00h
        1000c3ba 00              ??         00h
        1000c3bb 00              ??         00h
        1000c3bc 00              ??         00h
        1000c3bd c0              ??         C0h
        1000c3be 00              ??         00h
        1000c3bf 00              ??         00h
        1000c3c0 00              ??         00h
        1000c3c1 c0              ??         C0h
        1000c3c2 00              ??         00h
        1000c3c3 00              ??         00h
        1000c3c4 00              ??         00h
        1000c3c5 c0              ??         C0h
        1000c3c6 00              ??         00h
        1000c3c7 00              ??         00h
        1000c3c8 00              ??         00h
        1000c3c9 c0              ??         C0h
        1000c3ca 00              ??         00h
        1000c3cb 00              ??         00h
        1000c3cc 00              ??         00h
        1000c3cd c0              ??         C0h
        1000c3ce 00              ??         00h
        1000c3cf 00              ??         00h
        1000c3d0 00              ??         00h
        1000c3d1 c0              ??         C0h
        1000c3d2 00              ??         00h
        1000c3d3 00              ??         00h
        1000c3d4 00              ??         00h
        1000c3d5 c0              ??         C0h
        1000c3d6 00              ??         00h
        1000c3d7 00              ??         00h
        1000c3d8 00              ??         00h
        1000c3d9 c0              ??         C0h
        1000c3da 00              ??         00h
        1000c3db 00              ??         00h
        1000c3dc 00              ??         00h
        1000c3dd c0              ??         C0h
        1000c3de 00              ??         00h
        1000c3df 00              ??         00h
        1000c3e0 00              ??         00h
        1000c3e1 c0              ??         C0h
        1000c3e2 00              ??         00h
        1000c3e3 00              ??         00h
        1000c3e4 00              ??         00h
        1000c3e5 c0              ??         C0h
        1000c3e6 00              ??         00h
        1000c3e7 00              ??         00h
        1000c3e8 00              ??         00h
        1000c3e9 c0              ??         C0h
        1000c3ea 00              ??         00h
        1000c3eb 00              ??         00h
        1000c3ec 00              ??         00h
        1000c3ed c0              ??         C0h
        1000c3ee 00              ??         00h
        1000c3ef 00              ??         00h
        1000c3f0 00              ??         00h
        1000c3f1 c0              ??         C0h
        1000c3f2 00              ??         00h
        1000c3f3 00              ??         00h
        1000c3f4 00              ??         00h
        1000c3f5 c0              ??         C0h
        1000c3f6 00              ??         00h
        1000c3f7 00              ??         00h
        1000c3f8 00              ??         00h
        1000c3f9 c0              ??         C0h
        1000c3fa 00              ??         00h
        1000c3fb 00              ??         00h
        1000c3fc 00              ??         00h
        1000c3fd c0              ??         C0h
        1000c3fe 00              ??         00h
        1000c3ff 00              ??         00h
        1000c400 00              ??         00h
        1000c401 c0              ??         C0h
        1000c402 00              ??         00h
        1000c403 00              ??         00h
        1000c404 00              ??         00h
        1000c405 c0              ??         C0h
        1000c406 00              ??         00h
        1000c407 00              ??         00h
        1000c408 00              ??         00h
        1000c409 c0              ??         C0h
        1000c40a 00              ??         00h
        1000c40b 00              ??         00h
        1000c40c 00              ??         00h
        1000c40d c0              ??         C0h
        1000c40e 00              ??         00h
        1000c40f 00              ??         00h
        1000c410 00              ??         00h
        1000c411 c0              ??         C0h
        1000c412 00              ??         00h
        1000c413 00              ??         00h
        1000c414 00              ??         00h
        1000c415 c0              ??         C0h
        1000c416 00              ??         00h
        1000c417 00              ??         00h
        1000c418 00              ??         00h
        1000c419 c0              ??         C0h
        1000c41a 00              ??         00h
        1000c41b 00              ??         00h
        1000c41c 00              ??         00h
        1000c41d c0              ??         C0h
        1000c41e 00              ??         00h
        1000c41f 00              ??         00h
                             **************************************************************
                             * IMAGE_IMPORT_DESCRIPTOR - DLL NAME                         *
                             **************************************************************
        1000c420 6e 74 6f        ds         "ntoskrnl.exe"
                 73 6b 72 
                 6e 6c 2e 
        1000c42d 00              ??         00h
        1000c42e 00              ??         00h
        1000c42f 00              ??         00h
        1000c430 00              ??         00h
        1000c431 00              ??         00h
        1000c432 00              ??         00h
        1000c433 00              ??         00h
        1000c434 00              ??         00h
        1000c435 00              ??         00h
        1000c436 00              ??         00h
        1000c437 00              ??         00h
        1000c438 00              ??         00h
        1000c439 00              ??         00h
        1000c43a 00              ??         00h
        1000c43b 00              ??         00h
        1000c43c 00              ??         00h
        1000c43d 00              ??         00h
        1000c43e 00              ??         00h
        1000c43f 00              ??         00h
        1000c440 00              ??         00h
        1000c441 00              ??         00h
        1000c442 00              ??         00h
        1000c443 00              ??         00h
        1000c444 00              ??         00h
        1000c445 00              ??         00h
        1000c446 00              ??         00h
        1000c447 00              ??         00h
        1000c448 00              ??         00h
        1000c449 00              ??         00h
        1000c44a 00              ??         00h
        1000c44b 00              ??         00h
        1000c44c 00              ??         00h
        1000c44d 00              ??         00h
        1000c44e 00              ??         00h
        1000c44f 00              ??         00h
        1000c450 00              ??         00h
        1000c451 00              ??         00h
        1000c452 00              ??         00h
        1000c453 00              ??         00h
        1000c454 00              ??         00h
        1000c455 00              ??         00h
        1000c456 00              ??         00h
        1000c457 00              ??         00h
        1000c458 00              ??         00h
        1000c459 00              ??         00h
        1000c45a 00              ??         00h
        1000c45b 00              ??         00h
        1000c45c 00              ??         00h
        1000c45d 00              ??         00h
        1000c45e 00              ??         00h
        1000c45f 00              ??         00h
        1000c460 00              ??         00h
        1000c461 00              ??         00h
        1000c462 00              ??         00h
        1000c463 00              ??         00h
        1000c464 00              ??         00h
        1000c465 00              ??         00h
        1000c466 00              ??         00h
        1000c467 00              ??         00h
        1000c468 00              ??         00h
        1000c469 00              ??         00h
        1000c46a 00              ??         00h
        1000c46b 00              ??         00h
        1000c46c 00              ??         00h
        1000c46d 00              ??         00h
        1000c46e 00              ??         00h
        1000c46f 00              ??         00h
        1000c470 00              ??         00h
        1000c471 00              ??         00h
        1000c472 00              ??         00h
        1000c473 00              ??         00h
        1000c474 00              ??         00h
        1000c475 00              ??         00h
        1000c476 00              ??         00h
        1000c477 00              ??         00h
        1000c478 00              ??         00h
        1000c479 00              ??         00h
        1000c47a 00              ??         00h
        1000c47b 00              ??         00h
        1000c47c 00              ??         00h
        1000c47d 00              ??         00h
        1000c47e 00              ??         00h
        1000c47f 00              ??         00h
        1000c480 00              ??         00h
        1000c481 00              ??         00h
        1000c482 00              ??         00h
        1000c483 00              ??         00h
        1000c484 00              ??         00h
        1000c485 00              ??         00h
        1000c486 00              ??         00h
        1000c487 00              ??         00h
        1000c488 00              ??         00h
        1000c489 00              ??         00h
        1000c48a 00              ??         00h
        1000c48b 00              ??         00h
        1000c48c 00              ??         00h
        1000c48d 00              ??         00h
        1000c48e 00              ??         00h
        1000c48f 00              ??         00h
        1000c490 00              ??         00h
        1000c491 00              ??         00h
        1000c492 00              ??         00h
        1000c493 00              ??         00h
        1000c494 00              ??         00h
        1000c495 00              ??         00h
        1000c496 00              ??         00h
        1000c497 00              ??         00h
        1000c498 00              ??         00h
        1000c499 00              ??         00h
        1000c49a 00              ??         00h
        1000c49b 00              ??         00h
        1000c49c 00              ??         00h
        1000c49d 00              ??         00h
        1000c49e 00              ??         00h
        1000c49f 00              ??         00h
        1000c4a0 00              ??         00h
        1000c4a1 00              ??         00h
        1000c4a2 00              ??         00h
        1000c4a3 00              ??         00h
        1000c4a4 00              ??         00h
        1000c4a5 00              ??         00h
        1000c4a6 00              ??         00h
        1000c4a7 00              ??         00h
        1000c4a8 00              ??         00h
        1000c4a9 00              ??         00h
        1000c4aa 00              ??         00h
        1000c4ab 00              ??         00h
        1000c4ac 00              ??         00h
        1000c4ad 00              ??         00h
        1000c4ae 00              ??         00h
        1000c4af 00              ??         00h
        1000c4b0 00              ??         00h
        1000c4b1 00              ??         00h
        1000c4b2 00              ??         00h
        1000c4b3 00              ??         00h
        1000c4b4 00              ??         00h
        1000c4b5 00              ??         00h
        1000c4b6 00              ??         00h
        1000c4b7 00              ??         00h
        1000c4b8 00              ??         00h
        1000c4b9 00              ??         00h
        1000c4ba 00              ??         00h
        1000c4bb 00              ??         00h
        1000c4bc 00              ??         00h
        1000c4bd 00              ??         00h
        1000c4be 00              ??         00h
        1000c4bf 00              ??         00h
        1000c4c0 00              ??         00h
        1000c4c1 00              ??         00h
        1000c4c2 00              ??         00h
        1000c4c3 00              ??         00h
        1000c4c4 00              ??         00h
        1000c4c5 00              ??         00h
        1000c4c6 00              ??         00h
        1000c4c7 00              ??         00h
        1000c4c8 00              ??         00h
        1000c4c9 00              ??         00h
        1000c4ca 00              ??         00h
        1000c4cb 00              ??         00h
        1000c4cc 00              ??         00h
        1000c4cd 00              ??         00h
        1000c4ce 00              ??         00h
        1000c4cf 00              ??         00h
        1000c4d0 00              ??         00h
        1000c4d1 00              ??         00h
        1000c4d2 00              ??         00h
        1000c4d3 00              ??         00h
        1000c4d4 00              ??         00h
        1000c4d5 00              ??         00h
        1000c4d6 00              ??         00h
        1000c4d7 00              ??         00h
        1000c4d8 00              ??         00h
        1000c4d9 00              ??         00h
        1000c4da 00              ??         00h
        1000c4db 00              ??         00h
        1000c4dc 00              ??         00h
        1000c4dd 00              ??         00h
        1000c4de 00              ??         00h
        1000c4df 00              ??         00h
        1000c4e0 00              ??         00h
        1000c4e1 00              ??         00h
        1000c4e2 00              ??         00h
        1000c4e3 00              ??         00h
        1000c4e4 00              ??         00h
        1000c4e5 00              ??         00h
        1000c4e6 00              ??         00h
        1000c4e7 00              ??         00h
        1000c4e8 00              ??         00h
        1000c4e9 00              ??         00h
        1000c4ea 00              ??         00h
        1000c4eb 00              ??         00h
        1000c4ec 00              ??         00h
        1000c4ed 00              ??         00h
        1000c4ee 00              ??         00h
        1000c4ef 00              ??         00h
        1000c4f0 00              ??         00h
        1000c4f1 00              ??         00h
        1000c4f2 00              ??         00h
        1000c4f3 00              ??         00h
        1000c4f4 00              ??         00h
        1000c4f5 00              ??         00h
        1000c4f6 00              ??         00h
        1000c4f7 00              ??         00h
        1000c4f8 00              ??         00h
        1000c4f9 00              ??         00h
        1000c4fa 00              ??         00h
        1000c4fb 00              ??         00h
        1000c4fc 00              ??         00h
        1000c4fd 00              ??         00h
        1000c4fe 00              ??         00h
        1000c4ff 00              ??         00h
        1000c500 00              ??         00h
        1000c501 00              ??         00h
        1000c502 00              ??         00h
        1000c503 00              ??         00h
        1000c504 00              ??         00h
        1000c505 00              ??         00h
        1000c506 00              ??         00h
        1000c507 00              ??         00h
        1000c508 00              ??         00h
        1000c509 00              ??         00h
        1000c50a 00              ??         00h
        1000c50b 00              ??         00h
        1000c50c 00              ??         00h
        1000c50d 00              ??         00h
        1000c50e 00              ??         00h
        1000c50f 00              ??         00h
        1000c510 00              ??         00h
        1000c511 00              ??         00h
        1000c512 00              ??         00h
        1000c513 00              ??         00h
        1000c514 00              ??         00h
        1000c515 00              ??         00h
        1000c516 00              ??         00h
        1000c517 00              ??         00h
        1000c518 00              ??         00h
        1000c519 00              ??         00h
        1000c51a 00              ??         00h
        1000c51b 00              ??         00h
        1000c51c 00              ??         00h
        1000c51d 00              ??         00h
        1000c51e 00              ??         00h
        1000c51f 00              ??         00h
        1000c520 00              ??         00h
        1000c521 00              ??         00h
        1000c522 00              ??         00h
        1000c523 00              ??         00h
        1000c524 00              ??         00h
        1000c525 00              ??         00h
        1000c526 00              ??         00h
        1000c527 00              ??         00h
        1000c528 00              ??         00h
        1000c529 00              ??         00h
        1000c52a 00              ??         00h
        1000c52b 00              ??         00h
        1000c52c 00              ??         00h
        1000c52d 00              ??         00h
        1000c52e 00              ??         00h
        1000c52f 00              ??         00h
        1000c530 00              ??         00h
        1000c531 00              ??         00h
        1000c532 00              ??         00h
        1000c533 00              ??         00h
        1000c534 00              ??         00h
        1000c535 00              ??         00h
        1000c536 00              ??         00h
        1000c537 00              ??         00h
        1000c538 00              ??         00h
        1000c539 00              ??         00h
        1000c53a 00              ??         00h
        1000c53b 00              ??         00h
        1000c53c 00              ??         00h
        1000c53d 00              ??         00h
        1000c53e 00              ??         00h
        1000c53f 00              ??         00h
        1000c540 00              ??         00h
        1000c541 00              ??         00h
        1000c542 00              ??         00h
        1000c543 00              ??         00h
        1000c544 00              ??         00h
        1000c545 00              ??         00h
        1000c546 00              ??         00h
        1000c547 00              ??         00h
        1000c548 00              ??         00h
        1000c549 00              ??         00h
        1000c54a 00              ??         00h
        1000c54b 00              ??         00h
        1000c54c 00              ??         00h
        1000c54d 00              ??         00h
        1000c54e 00              ??         00h
        1000c54f 00              ??         00h
        1000c550 00              ??         00h
        1000c551 00              ??         00h
        1000c552 00              ??         00h
        1000c553 00              ??         00h
        1000c554 00              ??         00h
        1000c555 00              ??         00h
        1000c556 00              ??         00h
        1000c557 00              ??         00h
        1000c558 00              ??         00h
        1000c559 00              ??         00h
        1000c55a 00              ??         00h
        1000c55b 00              ??         00h
        1000c55c 00              ??         00h
        1000c55d 00              ??         00h
        1000c55e 00              ??         00h
        1000c55f 00              ??         00h
        1000c560 00              ??         00h
        1000c561 00              ??         00h
        1000c562 00              ??         00h
        1000c563 00              ??         00h
        1000c564 00              ??         00h
        1000c565 00              ??         00h
        1000c566 00              ??         00h
        1000c567 00              ??         00h
        1000c568 00              ??         00h
        1000c569 00              ??         00h
        1000c56a 00              ??         00h
        1000c56b 00              ??         00h
        1000c56c 00              ??         00h
        1000c56d 00              ??         00h
        1000c56e 00              ??         00h
        1000c56f 00              ??         00h
        1000c570 00              ??         00h
        1000c571 00              ??         00h
        1000c572 00              ??         00h
        1000c573 00              ??         00h
        1000c574 00              ??         00h
        1000c575 00              ??         00h
        1000c576 00              ??         00h
        1000c577 00              ??         00h
        1000c578 00              ??         00h
        1000c579 00              ??         00h
        1000c57a 00              ??         00h
        1000c57b 00              ??         00h
        1000c57c 00              ??         00h
        1000c57d 00              ??         00h
        1000c57e 00              ??         00h
        1000c57f 00              ??         00h
        1000c580 00              ??         00h
        1000c581 00              ??         00h
        1000c582 00              ??         00h
        1000c583 00              ??         00h
        1000c584 00              ??         00h
        1000c585 00              ??         00h
        1000c586 00              ??         00h
        1000c587 00              ??         00h
        1000c588 00              ??         00h
        1000c589 00              ??         00h
        1000c58a 00              ??         00h
        1000c58b 00              ??         00h
        1000c58c 00              ??         00h
        1000c58d 00              ??         00h
        1000c58e 00              ??         00h
        1000c58f 00              ??         00h
        1000c590 00              ??         00h
        1000c591 00              ??         00h
        1000c592 00              ??         00h
        1000c593 00              ??         00h
        1000c594 00              ??         00h
        1000c595 00              ??         00h
        1000c596 00              ??         00h
        1000c597 00              ??         00h
        1000c598 00              ??         00h
        1000c599 00              ??         00h
        1000c59a 00              ??         00h
        1000c59b 00              ??         00h
        1000c59c 00              ??         00h
        1000c59d 00              ??         00h
        1000c59e 00              ??         00h
        1000c59f 00              ??         00h
        1000c5a0 00              ??         00h
        1000c5a1 00              ??         00h
        1000c5a2 00              ??         00h
        1000c5a3 00              ??         00h
        1000c5a4 00              ??         00h
        1000c5a5 00              ??         00h
        1000c5a6 00              ??         00h
        1000c5a7 00              ??         00h
        1000c5a8 00              ??         00h
        1000c5a9 00              ??         00h
        1000c5aa 00              ??         00h
        1000c5ab 00              ??         00h
        1000c5ac 00              ??         00h
        1000c5ad 00              ??         00h
        1000c5ae 00              ??         00h
        1000c5af 00              ??         00h
        1000c5b0 00              ??         00h
        1000c5b1 00              ??         00h
        1000c5b2 00              ??         00h
        1000c5b3 00              ??         00h
        1000c5b4 00              ??         00h
        1000c5b5 00              ??         00h
        1000c5b6 00              ??         00h
        1000c5b7 00              ??         00h
        1000c5b8 00              ??         00h
        1000c5b9 00              ??         00h
        1000c5ba 00              ??         00h
        1000c5bb 00              ??         00h
        1000c5bc 00              ??         00h
        1000c5bd 00              ??         00h
        1000c5be 00              ??         00h
        1000c5bf 00              ??         00h
        1000c5c0 00              ??         00h
        1000c5c1 00              ??         00h
        1000c5c2 00              ??         00h
        1000c5c3 00              ??         00h
        1000c5c4 00              ??         00h
        1000c5c5 00              ??         00h
        1000c5c6 00              ??         00h
        1000c5c7 00              ??         00h
        1000c5c8 00              ??         00h
        1000c5c9 00              ??         00h
        1000c5ca 00              ??         00h
        1000c5cb 00              ??         00h
        1000c5cc 00              ??         00h
        1000c5cd 00              ??         00h
        1000c5ce 00              ??         00h
        1000c5cf 00              ??         00h
        1000c5d0 00              ??         00h
        1000c5d1 00              ??         00h
        1000c5d2 00              ??         00h
        1000c5d3 00              ??         00h
        1000c5d4 00              ??         00h
        1000c5d5 00              ??         00h
        1000c5d6 00              ??         00h
        1000c5d7 00              ??         00h
        1000c5d8 00              ??         00h
        1000c5d9 00              ??         00h
        1000c5da 00              ??         00h
        1000c5db 00              ??         00h
        1000c5dc 00              ??         00h
        1000c5dd 00              ??         00h
        1000c5de 00              ??         00h
        1000c5df 00              ??         00h
        1000c5e0 00              ??         00h
        1000c5e1 00              ??         00h
        1000c5e2 00              ??         00h
        1000c5e3 00              ??         00h
        1000c5e4 00              ??         00h
        1000c5e5 00              ??         00h
        1000c5e6 00              ??         00h
        1000c5e7 00              ??         00h
        1000c5e8 00              ??         00h
        1000c5e9 00              ??         00h
        1000c5ea 00              ??         00h
        1000c5eb 00              ??         00h
        1000c5ec 00              ??         00h
        1000c5ed 00              ??         00h
        1000c5ee 00              ??         00h
        1000c5ef 00              ??         00h
        1000c5f0 00              ??         00h
        1000c5f1 00              ??         00h
        1000c5f2 00              ??         00h
        1000c5f3 00              ??         00h
        1000c5f4 00              ??         00h
        1000c5f5 00              ??         00h
        1000c5f6 00              ??         00h
        1000c5f7 00              ??         00h
        1000c5f8 00              ??         00h
        1000c5f9 00              ??         00h
        1000c5fa 00              ??         00h
        1000c5fb 00              ??         00h
        1000c5fc 00              ??         00h
        1000c5fd 00              ??         00h
        1000c5fe 00              ??         00h
        1000c5ff 00              ??         00h
                             //
                             // .rsrc 
                             // ram:1000d000-ram:1000d3ff
                             //
                             IMAGE_RESOURCE_DIRECTORY_1000d000               XREF[2]:     10000118(*), 100002d4(*)  
        1000d000 00 00 00        IMAGE_RE
                 00 00 00 
                 00 00 00 
        1000d010 10 00 00        IMAGE_RE
                 00 18 00 
                 00 80
        1000d018 00 00 00        IMAGE_RE
                 00 00 00 
                 00 00 00 
        1000d028 01 00 00        IMAGE_RE
                 00 30 00 
                 00 80
        1000d030 00 00 00        IMAGE_RE
                 00 00 00 
                 00 00 00 
        1000d040 09 04 00        IMAGE_RE
                 00 48 00 
                 00 00
        1000d048 58 d0 00        IMAGE_RE
                 00 24 03 
                 00 00 00 
                             **************************************************************
                             * Rsrc_Version_1_409 Size of resource: 0x324 bytes           *
                             **************************************************************
                             Rsrc_Version_1_409
        1000d058 24 03 34        VS_VERSI
                 00 00 00 
                 56 00 53 
        1000d0b4 82 02 00        StringFi
                 00 01 00
        1000d0ba 53 00 74        unicode    u"StringFileInfo"
                 00 72 00 
                 69 00 6e 
        1000d0d8 5e 02 00        StringTa
                 00 01 00
        1000d0de 30 00 34        unicode    u"040904b0"
                 00 30 00 
                 39 00 30 
        1000d0f0 7a 00 2d        StringInfo
                 00 01 00
        1000d0f6 43 00 6f        unicode    u"CompanyName"
                 00 6d 00 
                 70 00 61 
        1000d10e 00              ??         00h
        1000d10f 00              ??         00h
        1000d110 42 00 65        unicode    u"Beijing Huorong Network Technology Co., Ltd."
                 00 69 00 
                 6a 00 69 
        1000d16a 00              ??         00h
        1000d16b 00              ??         00h
        1000d16c 34 00 06        StringInfo
                 00 01 00
        1000d172 46 00 69        unicode    u"FileDescription"
                 00 6c 00 
                 65 00 44 
        1000d192 00              ??         00h
        1000d193 00              ??         00h
        1000d194 6e 00 78        unicode    u"nxeng"
                 00 65 00 
                 6e 00 67 
        1000d1a0 36 00 0b        StringInfo
                 00 01 00
        1000d1a6 46 00 69        unicode    u"FileVersion"
                 00 6c 00 
                 65 00 56 
        1000d1be 00              ??         00h
        1000d1bf 00              ??         00h
        1000d1c0 30 00 2c        unicode    u"0, 0, 0, 0"
                 00 20 00 
                 30 00 2c 
        1000d1d6 00              ??         00h
        1000d1d7 00              ??         00h
        1000d1d8 2c 00 06        StringInfo
                 00 01 00
        1000d1de 49 00 6e        unicode    u"InternalName"
                 00 74 00 
                 65 00 72 
        1000d1f8 6e 00 78        unicode    u"nxeng"
                 00 65 00 
                 6e 00 67 
        1000d204 50 00 16        StringInfo
                 00 01 00
        1000d20a 4c 00 65        unicode    u"LegalCopyright"
                 00 67 00 
                 61 00 6c 
        1000d228 48 00 75        unicode    u"Huorong Security Lab."
                 00 6f 00 
                 72 00 6f 
        1000d254 3c 00 0a        StringInfo
                 00 01 00
        1000d25a 4f 00 72        unicode    u"OriginalFilename"
                 00 69 00 
                 67 00 69 
        1000d27c 6e 00 78        unicode    u"nxeng.sys"
                 00 65 00 
                 6e 00 67 
        1000d290 6c 00 26        StringInfo
                 00 01 00
        1000d296 50 00 72        unicode    u"ProductName"
                 00 6f 00 
                 64 00 75 
        1000d2ae 00              ??         00h
        1000d2af 00              ??         00h
        1000d2b0 48 00 75        unicode    u"Huorong eXtendible Stream Scan Engine"
                 00 6f 00 
                 72 00 6f 
        1000d2fc 3a 00 0b        StringInfo
                 00 01 00
        1000d302 50 00 72        unicode    u"ProductVersion"
                 00 6f 00 
                 64 00 75 
        1000d320 30 00 2c        unicode    u"0, 0, 0, 0"
                 00 20 00 
                 30 00 2c 
        1000d336 00              ??         00h
        1000d337 00              ??         00h
        1000d338 44 00 00        VarFileI
                 00 01 00
        1000d33e 56 00 61        unicode    u"VarFileInfo"
                 00 72 00 
                 46 00 69 
        1000d356 00              ??         00h
        1000d357 00              ??         00h
        1000d358 24 00 04        Var
                 00 00 00
        1000d35e 54 00 72        unicode    u"Translation"
                 00 61 00 
                 6e 00 73 
        1000d376 00              ??         00h
        1000d377 00              ??         00h
        1000d378 09 04 b0 04     ddw        4B00409h
        1000d37c 00              ??         00h
        1000d37d 00              ??         00h
        1000d37e 00              ??         00h
        1000d37f 00              ??         00h
        1000d380 00              ??         00h
        1000d381 00              ??         00h
        1000d382 00              ??         00h
        1000d383 00              ??         00h
        1000d384 00              ??         00h
        1000d385 00              ??         00h
        1000d386 00              ??         00h
        1000d387 00              ??         00h
        1000d388 00              ??         00h
        1000d389 00              ??         00h
        1000d38a 00              ??         00h
        1000d38b 00              ??         00h
        1000d38c 00              ??         00h
        1000d38d 00              ??         00h
        1000d38e 00              ??         00h
        1000d38f 00              ??         00h
        1000d390 00              ??         00h
        1000d391 00              ??         00h
        1000d392 00              ??         00h
        1000d393 00              ??         00h
        1000d394 00              ??         00h
        1000d395 00              ??         00h
        1000d396 00              ??         00h
        1000d397 00              ??         00h
        1000d398 00              ??         00h
        1000d399 00              ??         00h
        1000d39a 00              ??         00h
        1000d39b 00              ??         00h
        1000d39c 00              ??         00h
        1000d39d 00              ??         00h
        1000d39e 00              ??         00h
        1000d39f 00              ??         00h
        1000d3a0 00              ??         00h
        1000d3a1 00              ??         00h
        1000d3a2 00              ??         00h
        1000d3a3 00              ??         00h
        1000d3a4 00              ??         00h
        1000d3a5 00              ??         00h
        1000d3a6 00              ??         00h
        1000d3a7 00              ??         00h
        1000d3a8 00              ??         00h
        1000d3a9 00              ??         00h
        1000d3aa 00              ??         00h
        1000d3ab 00              ??         00h
        1000d3ac 00              ??         00h
        1000d3ad 00              ??         00h
        1000d3ae 00              ??         00h
        1000d3af 00              ??         00h
        1000d3b0 00              ??         00h
        1000d3b1 00              ??         00h
        1000d3b2 00              ??         00h
        1000d3b3 00              ??         00h
        1000d3b4 00              ??         00h
        1000d3b5 00              ??         00h
        1000d3b6 00              ??         00h
        1000d3b7 00              ??         00h
        1000d3b8 00              ??         00h
        1000d3b9 00              ??         00h
        1000d3ba 00              ??         00h
        1000d3bb 00              ??         00h
        1000d3bc 00              ??         00h
        1000d3bd 00              ??         00h
        1000d3be 00              ??         00h
        1000d3bf 00              ??         00h
        1000d3c0 00              ??         00h
        1000d3c1 00              ??         00h
        1000d3c2 00              ??         00h
        1000d3c3 00              ??         00h
        1000d3c4 00              ??         00h
        1000d3c5 00              ??         00h
        1000d3c6 00              ??         00h
        1000d3c7 00              ??         00h
        1000d3c8 00              ??         00h
        1000d3c9 00              ??         00h
        1000d3ca 00              ??         00h
        1000d3cb 00              ??         00h
        1000d3cc 00              ??         00h
        1000d3cd 00              ??         00h
        1000d3ce 00              ??         00h
        1000d3cf 00              ??         00h
        1000d3d0 00              ??         00h
        1000d3d1 00              ??         00h
        1000d3d2 00              ??         00h
        1000d3d3 00              ??         00h
        1000d3d4 00              ??         00h
        1000d3d5 00              ??         00h
        1000d3d6 00              ??         00h
        1000d3d7 00              ??         00h
        1000d3d8 00              ??         00h
        1000d3d9 00              ??         00h
        1000d3da 00              ??         00h
        1000d3db 00              ??         00h
        1000d3dc 00              ??         00h
        1000d3dd 00              ??         00h
        1000d3de 00              ??         00h
        1000d3df 00              ??         00h
        1000d3e0 00              ??         00h
        1000d3e1 00              ??         00h
        1000d3e2 00              ??         00h
        1000d3e3 00              ??         00h
        1000d3e4 00              ??         00h
        1000d3e5 00              ??         00h
        1000d3e6 00              ??         00h
        1000d3e7 00              ??         00h
        1000d3e8 00              ??         00h
        1000d3e9 00              ??         00h
        1000d3ea 00              ??         00h
        1000d3eb 00              ??         00h
        1000d3ec 00              ??         00h
        1000d3ed 00              ??         00h
        1000d3ee 00              ??         00h
        1000d3ef 00              ??         00h
        1000d3f0 00              ??         00h
        1000d3f1 00              ??         00h
        1000d3f2 00              ??         00h
        1000d3f3 00              ??         00h
        1000d3f4 00              ??         00h
        1000d3f5 00              ??         00h
        1000d3f6 00              ??         00h
        1000d3f7 00              ??         00h
        1000d3f8 00              ??         00h
        1000d3f9 00              ??         00h
        1000d3fa 00              ??         00h
        1000d3fb 00              ??         00h
        1000d3fc 00              ??         00h
        1000d3fd 00              ??         00h
        1000d3fe 00              ??         00h
        1000d3ff 00              ??         00h
                             //
                             // .reloc 
                             // ram:1000e000-ram:1000e1ff
                             //
                             DWORD_1000e000                                  XREF[2]:     10000130(*), 100002fc(*)  
        1000e000 00 60 00 00     ddw        6000h
        1000e004 0c 00 00 00     ddw        Ch
        1000e008 18 a0           dw         A018h
        1000e00a 00 00           dw         0h
        1000e00c 00 70 00 00     ddw        7000h
        1000e010 14 00 00 00     ddw        14h
        1000e014 40 a0           dw         A040h
        1000e016 50 a0           dw         A050h
        1000e018 60 a0           dw         A060h
        1000e01a 70 a0           dw         A070h
        1000e01c 80 a0           dw         A080h
        1000e01e 00 00           dw         0h
        1000e020 00              ??         00h
        1000e021 00              ??         00h
        1000e022 00              ??         00h
        1000e023 00              ??         00h
        1000e024 00              ??         00h
        1000e025 00              ??         00h
        1000e026 00              ??         00h
        1000e027 00              ??         00h
        1000e028 00              ??         00h
        1000e029 00              ??         00h
        1000e02a 00              ??         00h
        1000e02b 00              ??         00h
        1000e02c 00              ??         00h
        1000e02d 00              ??         00h
        1000e02e 00              ??         00h
        1000e02f 00              ??         00h
        1000e030 00              ??         00h
        1000e031 00              ??         00h
        1000e032 00              ??         00h
        1000e033 00              ??         00h
        1000e034 00              ??         00h
        1000e035 00              ??         00h
        1000e036 00              ??         00h
        1000e037 00              ??         00h
        1000e038 00              ??         00h
        1000e039 00              ??         00h
        1000e03a 00              ??         00h
        1000e03b 00              ??         00h
        1000e03c 00              ??         00h
        1000e03d 00              ??         00h
        1000e03e 00              ??         00h
        1000e03f 00              ??         00h
        1000e040 00              ??         00h
        1000e041 00              ??         00h
        1000e042 00              ??         00h
        1000e043 00              ??         00h
        1000e044 00              ??         00h
        1000e045 00              ??         00h
        1000e046 00              ??         00h
        1000e047 00              ??         00h
        1000e048 00              ??         00h
        1000e049 00              ??         00h
        1000e04a 00              ??         00h
        1000e04b 00              ??         00h
        1000e04c 00              ??         00h
        1000e04d 00              ??         00h
        1000e04e 00              ??         00h
        1000e04f 00              ??         00h
        1000e050 00              ??         00h
        1000e051 00              ??         00h
        1000e052 00              ??         00h
        1000e053 00              ??         00h
        1000e054 00              ??         00h
        1000e055 00              ??         00h
        1000e056 00              ??         00h
        1000e057 00              ??         00h
        1000e058 00              ??         00h
        1000e059 00              ??         00h
        1000e05a 00              ??         00h
        1000e05b 00              ??         00h
        1000e05c 00              ??         00h
        1000e05d 00              ??         00h
        1000e05e 00              ??         00h
        1000e05f 00              ??         00h
        1000e060 00              ??         00h
        1000e061 00              ??         00h
        1000e062 00              ??         00h
        1000e063 00              ??         00h
        1000e064 00              ??         00h
        1000e065 00              ??         00h
        1000e066 00              ??         00h
        1000e067 00              ??         00h
        1000e068 00              ??         00h
        1000e069 00              ??         00h
        1000e06a 00              ??         00h
        1000e06b 00              ??         00h
        1000e06c 00              ??         00h
        1000e06d 00              ??         00h
        1000e06e 00              ??         00h
        1000e06f 00              ??         00h
        1000e070 00              ??         00h
        1000e071 00              ??         00h
        1000e072 00              ??         00h
        1000e073 00              ??         00h
        1000e074 00              ??         00h
        1000e075 00              ??         00h
        1000e076 00              ??         00h
        1000e077 00              ??         00h
        1000e078 00              ??         00h
        1000e079 00              ??         00h
        1000e07a 00              ??         00h
        1000e07b 00              ??         00h
        1000e07c 00              ??         00h
        1000e07d 00              ??         00h
        1000e07e 00              ??         00h
        1000e07f 00              ??         00h
        1000e080 00              ??         00h
        1000e081 00              ??         00h
        1000e082 00              ??         00h
        1000e083 00              ??         00h
        1000e084 00              ??         00h
        1000e085 00              ??         00h
        1000e086 00              ??         00h
        1000e087 00              ??         00h
        1000e088 00              ??         00h
        1000e089 00              ??         00h
        1000e08a 00              ??         00h
        1000e08b 00              ??         00h
        1000e08c 00              ??         00h
        1000e08d 00              ??         00h
        1000e08e 00              ??         00h
        1000e08f 00              ??         00h
        1000e090 00              ??         00h
        1000e091 00              ??         00h
        1000e092 00              ??         00h
        1000e093 00              ??         00h
        1000e094 00              ??         00h
        1000e095 00              ??         00h
        1000e096 00              ??         00h
        1000e097 00              ??         00h
        1000e098 00              ??         00h
        1000e099 00              ??         00h
        1000e09a 00              ??         00h
        1000e09b 00              ??         00h
        1000e09c 00              ??         00h
        1000e09d 00              ??         00h
        1000e09e 00              ??         00h
        1000e09f 00              ??         00h
        1000e0a0 00              ??         00h
        1000e0a1 00              ??         00h
        1000e0a2 00              ??         00h
        1000e0a3 00              ??         00h
        1000e0a4 00              ??         00h
        1000e0a5 00              ??         00h
        1000e0a6 00              ??         00h
        1000e0a7 00              ??         00h
        1000e0a8 00              ??         00h
        1000e0a9 00              ??         00h
        1000e0aa 00              ??         00h
        1000e0ab 00              ??         00h
        1000e0ac 00              ??         00h
        1000e0ad 00              ??         00h
        1000e0ae 00              ??         00h
        1000e0af 00              ??         00h
        1000e0b0 00              ??         00h
        1000e0b1 00              ??         00h
        1000e0b2 00              ??         00h
        1000e0b3 00              ??         00h
        1000e0b4 00              ??         00h
        1000e0b5 00              ??         00h
        1000e0b6 00              ??         00h
        1000e0b7 00              ??         00h
        1000e0b8 00              ??         00h
        1000e0b9 00              ??         00h
        1000e0ba 00              ??         00h
        1000e0bb 00              ??         00h
        1000e0bc 00              ??         00h
        1000e0bd 00              ??         00h
        1000e0be 00              ??         00h
        1000e0bf 00              ??         00h
        1000e0c0 00              ??         00h
        1000e0c1 00              ??         00h
        1000e0c2 00              ??         00h
        1000e0c3 00              ??         00h
        1000e0c4 00              ??         00h
        1000e0c5 00              ??         00h
        1000e0c6 00              ??         00h
        1000e0c7 00              ??         00h
        1000e0c8 00              ??         00h
        1000e0c9 00              ??         00h
        1000e0ca 00              ??         00h
        1000e0cb 00              ??         00h
        1000e0cc 00              ??         00h
        1000e0cd 00              ??         00h
        1000e0ce 00              ??         00h
        1000e0cf 00              ??         00h
        1000e0d0 00              ??         00h
        1000e0d1 00              ??         00h
        1000e0d2 00              ??         00h
        1000e0d3 00              ??         00h
        1000e0d4 00              ??         00h
        1000e0d5 00              ??         00h
        1000e0d6 00              ??         00h
        1000e0d7 00              ??         00h
        1000e0d8 00              ??         00h
        1000e0d9 00              ??         00h
        1000e0da 00              ??         00h
        1000e0db 00              ??         00h
        1000e0dc 00              ??         00h
        1000e0dd 00              ??         00h
        1000e0de 00              ??         00h
        1000e0df 00              ??         00h
        1000e0e0 00              ??         00h
        1000e0e1 00              ??         00h
        1000e0e2 00              ??         00h
        1000e0e3 00              ??         00h
        1000e0e4 00              ??         00h
        1000e0e5 00              ??         00h
        1000e0e6 00              ??         00h
        1000e0e7 00              ??         00h
        1000e0e8 00              ??         00h
        1000e0e9 00              ??         00h
        1000e0ea 00              ??         00h
        1000e0eb 00              ??         00h
        1000e0ec 00              ??         00h
        1000e0ed 00              ??         00h
        1000e0ee 00              ??         00h
        1000e0ef 00              ??         00h
        1000e0f0 00              ??         00h
        1000e0f1 00              ??         00h
        1000e0f2 00              ??         00h
        1000e0f3 00              ??         00h
        1000e0f4 00              ??         00h
        1000e0f5 00              ??         00h
        1000e0f6 00              ??         00h
        1000e0f7 00              ??         00h
        1000e0f8 00              ??         00h
        1000e0f9 00              ??         00h
        1000e0fa 00              ??         00h
        1000e0fb 00              ??         00h
        1000e0fc 00              ??         00h
        1000e0fd 00              ??         00h
        1000e0fe 00              ??         00h
        1000e0ff 00              ??         00h
        1000e100 00              ??         00h
        1000e101 00              ??         00h
        1000e102 00              ??         00h
        1000e103 00              ??         00h
        1000e104 00              ??         00h
        1000e105 00              ??         00h
        1000e106 00              ??         00h
        1000e107 00              ??         00h
        1000e108 00              ??         00h
        1000e109 00              ??         00h
        1000e10a 00              ??         00h
        1000e10b 00              ??         00h
        1000e10c 00              ??         00h
        1000e10d 00              ??         00h
        1000e10e 00              ??         00h
        1000e10f 00              ??         00h
        1000e110 00              ??         00h
        1000e111 00              ??         00h
        1000e112 00              ??         00h
        1000e113 00              ??         00h
        1000e114 00              ??         00h
        1000e115 00              ??         00h
        1000e116 00              ??         00h
        1000e117 00              ??         00h
        1000e118 00              ??         00h
        1000e119 00              ??         00h
        1000e11a 00              ??         00h
        1000e11b 00              ??         00h
        1000e11c 00              ??         00h
        1000e11d 00              ??         00h
        1000e11e 00              ??         00h
        1000e11f 00              ??         00h
        1000e120 00              ??         00h
        1000e121 00              ??         00h
        1000e122 00              ??         00h
        1000e123 00              ??         00h
        1000e124 00              ??         00h
        1000e125 00              ??         00h
        1000e126 00              ??         00h
        1000e127 00              ??         00h
        1000e128 00              ??         00h
        1000e129 00              ??         00h
        1000e12a 00              ??         00h
        1000e12b 00              ??         00h
        1000e12c 00              ??         00h
        1000e12d 00              ??         00h
        1000e12e 00              ??         00h
        1000e12f 00              ??         00h
        1000e130 00              ??         00h
        1000e131 00              ??         00h
        1000e132 00              ??         00h
        1000e133 00              ??         00h
        1000e134 00              ??         00h
        1000e135 00              ??         00h
        1000e136 00              ??         00h
        1000e137 00              ??         00h
        1000e138 00              ??         00h
        1000e139 00              ??         00h
        1000e13a 00              ??         00h
        1000e13b 00              ??         00h
        1000e13c 00              ??         00h
        1000e13d 00              ??         00h
        1000e13e 00              ??         00h
        1000e13f 00              ??         00h
        1000e140 00              ??         00h
        1000e141 00              ??         00h
        1000e142 00              ??         00h
        1000e143 00              ??         00h
        1000e144 00              ??         00h
        1000e145 00              ??         00h
        1000e146 00              ??         00h
        1000e147 00              ??         00h
        1000e148 00              ??         00h
        1000e149 00              ??         00h
        1000e14a 00              ??         00h
        1000e14b 00              ??         00h
        1000e14c 00              ??         00h
        1000e14d 00              ??         00h
        1000e14e 00              ??         00h
        1000e14f 00              ??         00h
        1000e150 00              ??         00h
        1000e151 00              ??         00h
        1000e152 00              ??         00h
        1000e153 00              ??         00h
        1000e154 00              ??         00h
        1000e155 00              ??         00h
        1000e156 00              ??         00h
        1000e157 00              ??         00h
        1000e158 00              ??         00h
        1000e159 00              ??         00h
        1000e15a 00              ??         00h
        1000e15b 00              ??         00h
        1000e15c 00              ??         00h
        1000e15d 00              ??         00h
        1000e15e 00              ??         00h
        1000e15f 00              ??         00h
        1000e160 00              ??         00h
        1000e161 00              ??         00h
        1000e162 00              ??         00h
        1000e163 00              ??         00h
        1000e164 00              ??         00h
        1000e165 00              ??         00h
        1000e166 00              ??         00h
        1000e167 00              ??         00h
        1000e168 00              ??         00h
        1000e169 00              ??         00h
        1000e16a 00              ??         00h
        1000e16b 00              ??         00h
        1000e16c 00              ??         00h
        1000e16d 00              ??         00h
        1000e16e 00              ??         00h
        1000e16f 00              ??         00h
        1000e170 00              ??         00h
        1000e171 00              ??         00h
        1000e172 00              ??         00h
        1000e173 00              ??         00h
        1000e174 00              ??         00h
        1000e175 00              ??         00h
        1000e176 00              ??         00h
        1000e177 00              ??         00h
        1000e178 00              ??         00h
        1000e179 00              ??         00h
        1000e17a 00              ??         00h
        1000e17b 00              ??         00h
        1000e17c 00              ??         00h
        1000e17d 00              ??         00h
        1000e17e 00              ??         00h
        1000e17f 00              ??         00h
        1000e180 00              ??         00h
        1000e181 00              ??         00h
        1000e182 00              ??         00h
        1000e183 00              ??         00h
        1000e184 00              ??         00h
        1000e185 00              ??         00h
        1000e186 00              ??         00h
        1000e187 00              ??         00h
        1000e188 00              ??         00h
        1000e189 00              ??         00h
        1000e18a 00              ??         00h
        1000e18b 00              ??         00h
        1000e18c 00              ??         00h
        1000e18d 00              ??         00h
        1000e18e 00              ??         00h
        1000e18f 00              ??         00h
        1000e190 00              ??         00h
        1000e191 00              ??         00h
        1000e192 00              ??         00h
        1000e193 00              ??         00h
        1000e194 00              ??         00h
        1000e195 00              ??         00h
        1000e196 00              ??         00h
        1000e197 00              ??         00h
        1000e198 00              ??         00h
        1000e199 00              ??         00h
        1000e19a 00              ??         00h
        1000e19b 00              ??         00h
        1000e19c 00              ??         00h
        1000e19d 00              ??         00h
        1000e19e 00              ??         00h
        1000e19f 00              ??         00h
        1000e1a0 00              ??         00h
        1000e1a1 00              ??         00h
        1000e1a2 00              ??         00h
        1000e1a3 00              ??         00h
        1000e1a4 00              ??         00h
        1000e1a5 00              ??         00h
        1000e1a6 00              ??         00h
        1000e1a7 00              ??         00h
        1000e1a8 00              ??         00h
        1000e1a9 00              ??         00h
        1000e1aa 00              ??         00h
        1000e1ab 00              ??         00h
        1000e1ac 00              ??         00h
        1000e1ad 00              ??         00h
        1000e1ae 00              ??         00h
        1000e1af 00              ??         00h
        1000e1b0 00              ??         00h
        1000e1b1 00              ??         00h
        1000e1b2 00              ??         00h
        1000e1b3 00              ??         00h
        1000e1b4 00              ??         00h
        1000e1b5 00              ??         00h
        1000e1b6 00              ??         00h
        1000e1b7 00              ??         00h
        1000e1b8 00              ??         00h
        1000e1b9 00              ??         00h
        1000e1ba 00              ??         00h
        1000e1bb 00              ??         00h
        1000e1bc 00              ??         00h
        1000e1bd 00              ??         00h
        1000e1be 00              ??         00h
        1000e1bf 00              ??         00h
        1000e1c0 00              ??         00h
        1000e1c1 00              ??         00h
        1000e1c2 00              ??         00h
        1000e1c3 00              ??         00h
        1000e1c4 00              ??         00h
        1000e1c5 00              ??         00h
        1000e1c6 00              ??         00h
        1000e1c7 00              ??         00h
        1000e1c8 00              ??         00h
        1000e1c9 00              ??         00h
        1000e1ca 00              ??         00h
        1000e1cb 00              ??         00h
        1000e1cc 00              ??         00h
        1000e1cd 00              ??         00h
        1000e1ce 00              ??         00h
        1000e1cf 00              ??         00h
        1000e1d0 00              ??         00h
        1000e1d1 00              ??         00h
        1000e1d2 00              ??         00h
        1000e1d3 00              ??         00h
        1000e1d4 00              ??         00h
        1000e1d5 00              ??         00h
        1000e1d6 00              ??         00h
        1000e1d7 00              ??         00h
        1000e1d8 00              ??         00h
        1000e1d9 00              ??         00h
        1000e1da 00              ??         00h
        1000e1db 00              ??         00h
        1000e1dc 00              ??         00h
        1000e1dd 00              ??         00h
        1000e1de 00              ??         00h
        1000e1df 00              ??         00h
        1000e1e0 00              ??         00h
        1000e1e1 00              ??         00h
        1000e1e2 00              ??         00h
        1000e1e3 00              ??         00h
        1000e1e4 00              ??         00h
        1000e1e5 00              ??         00h
        1000e1e6 00              ??         00h
        1000e1e7 00              ??         00h
        1000e1e8 00              ??         00h
        1000e1e9 00 00           ADD        byte ptr [RAX],AL
        1000e1eb 00 00           ADD        byte ptr [RAX],AL
        1000e1ed 00 00           ADD        byte ptr [RAX],AL
        1000e1ef 00 00           ADD        byte ptr [RAX],AL
        1000e1f1 00 00           ADD        byte ptr [RAX],AL
        1000e1f3 00 00           ADD        byte ptr [RAX],AL
        1000e1f5 00 00           ADD        byte ptr [RAX],AL
        1000e1f7 00 00           ADD        byte ptr [RAX],AL
        1000e1f9 00 00           ADD        byte ptr [RAX],AL
        1000e1fb 00 00           ADD        byte ptr [RAX],AL
        1000e1fd 00 00           ADD        byte ptr [RAX],AL
        1000e1ff 00              ??         00h
