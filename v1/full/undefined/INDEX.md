# Undefined-form test index

See [index.csv](index.csv) for individual cases and [index.json](index.json) for file hashes.

| File | Tests | What it tests |
| --- | ---: | --- |
| [core/0F21.MOO.gz](core/0F21.MOO.gz) | 10 | Testing ADD4S continuation (0F21) after decimal setup and after positive/negative IMUL. |
| [core/0F23.MOO.gz](core/0F23.MOO.gz) | 2 | Testing SUB4S continuation (0F23) after decimal setup. |
| [core/0F24.MOO.gz](core/0F24.MOO.gz) | 2 | Testing ALU4S decoder-hole opcode (0F24) after decimal setup. |
| [core/0F25.MOO.gz](core/0F25.MOO.gz) | 2 | Testing ALU4S continuation (0F25) after decimal setup. |
| [core/0F27.MOO.gz](core/0F27.MOO.gz) | 2 | Testing CMP4S continuation (0F27) after decimal setup. |
| [core/0F30.MOO.gz](core/0F30.MOO.gz) | 1 | Testing undefined opcode 0F30 (falls through to 0F31 BINS, reg form C1). |
| [core/0F31.MOO.gz](core/0F31.MOO.gz) | 2 | Testing undefined 0F31 memory form after explicit PUSHF OPR setup, plus standalone 0F31 C1. |
| [core/0F32.MOO.gz](core/0F32.MOO.gz) | 1 | Testing undefined opcode 0F32 (falls through to 0F33 BEXT, reg form C1). |
| [core/0F34.MOO.gz](core/0F34.MOO.gz) | 23 | Testing BEXT continuation (0F34) with loop count seeded via JCXZ and temporary setup via MUL. |
| [core/0F35.MOO.gz](core/0F35.MOO.gz) | 1 | Testing undefined opcode 0F35 (falls through to 0F39 BINS imm8, with explicit immediate byte 90h). |
| [core/0F36.MOO.gz](core/0F36.MOO.gz) | 1 | Testing undefined opcode 0F36 (falls through to 0F39 BINS imm8, with explicit immediate byte 90h). |
| [core/0F37.MOO.gz](core/0F37.MOO.gz) | 1 | Testing undefined opcode 0F37 (falls through to 0F39 BINS imm8, with explicit immediate byte 90h). |
| [core/0F38.MOO.gz](core/0F38.MOO.gz) | 1 | Testing undefined opcode 0F38 (falls through to 0F39 BINS imm8, with explicit immediate byte 90h). |
| [core/0F39.MOO.gz](core/0F39.MOO.gz) | 1 | Testing undefined 0F39 [BX] memory form after explicit PUSHF OPR setup. |
| [core/0F3B.MOO.gz](core/0F3B.MOO.gz) | 1 | Testing undefined 0F3B [BX] memory form after explicit PUSHF OPR setup. |
| [core/0F3C.MOO.gz](core/0F3C.MOO.gz) | 17 | Testing aliased BEXT continuation (0F3C) with loop count seeded via JCXZ and temporary setup via MUL. |
| [core/63.MOO.gz](core/63.MOO.gz) | 2 | Testing undefined opcode 63 (memory ModR/M 07 and register ModR/M C0 forms). |
| [core/8C.MOO.gz](core/8C.MOO.gz) | 4 | Testing reserved segment selectors (/4–/7) in MOV reg,sreg. |
| [core/8D.MOO.gz](core/8D.MOO.gz) | 65 | Testing register-form LEA exposing prepared internal arithmetic/address operands. |
| [core/8E.MOO.gz](core/8E.MOO.gz) | 4 | Testing reserved segment selectors (/4–/7) in MOV sreg,reg. |
| [core/8F.MOO.gz](core/8F.MOO.gz) | 1063 | Testing undefined POP (8F) register forms and reserved selectors, including deferred-read effects on following instructions. |
| [core/D6.MOO.gz](core/D6.MOO.gz) | 4 | Testing undocumented XLAT alias (D6). |
| [core/F6.1.MOO.gz](core/F6.1.MOO.gz) | 2 | Testing undocumented byte TEST alias (F6 /1) with memory and register operands. |
| [core/F7.1.MOO.gz](core/F7.1.MOO.gz) | 2 | Testing undocumented word TEST alias (F7 /1) with memory and register operands. |
| [core/FE.2.MOO.gz](core/FE.2.MOO.gz) | 4 | Testing undefined 8-bit group FE /2 (CALL) with and without operand setup. |
| [core/FE.3.MOO.gz](core/FE.3.MOO.gz) | 1 | Testing undefined 8-bit group FE /3 (CALLF) with memory operand. |
| [core/FE.4.MOO.gz](core/FE.4.MOO.gz) | 4 | Testing undefined 8-bit group FE /4 (JMP) with and without operand setup. |
| [core/FE.5.MOO.gz](core/FE.5.MOO.gz) | 1 | Testing undefined 8-bit group FE /5 (JMPF) with memory operand. |
| [core/FE.6.MOO.gz](core/FE.6.MOO.gz) | 4 | Testing undefined 8-bit group FE /6 (PUSH) with and without operand setup. |
| [core/FE.7.MOO.gz](core/FE.7.MOO.gz) | 4 | Testing undefined 8-bit group FE /7 (PUSH) with and without operand setup. |
| [core/FF.0.MOO.gz](core/FF.0.MOO.gz) | 8 | Testing undocumented F1 prefix on memory INC (LOCK pin behavior, including after CLC). |
| [core/FF.7.MOO.gz](core/FF.7.MOO.gz) | 1 | Testing undocumented group FF /7 (PUSH) with register operand. |
| [long/0F20.MOO.gz](long/0F20.MOO.gz) | 1 | Testing million-cycle ADD4S with CL=0 (65,536-iteration loop counter underflow). |
| [long/0F22.MOO.gz](long/0F22.MOO.gz) | 1 | Testing million-cycle SUB4S with CL=255 (65,536-iteration loop counter underflow). |
| [long/0F26.MOO.gz](long/0F26.MOO.gz) | 1 | Testing million-cycle CMP4S with CL=0 (65,536-iteration loop counter underflow). |
| [long/0F33.MOO.gz](long/0F33.MOO.gz) | 1 | Testing long undefined 0F33 [BX] memory form after explicit PUSHF OPR setup. |
| [long/0F3A.MOO.gz](long/0F3A.MOO.gz) | 1 | Testing long undefined 0F3A (falls through to 0F3B BEXT imm8, with explicit immediate byte 90h). |
| [tin/A4.MOO.gz](tin/A4.MOO.gz) | 16 | Testing interrupted REP MOVSB with undocumented F1 prefix (LOCK pin and restart IP with INTR/NMI at +2 and +8 clocks). |
