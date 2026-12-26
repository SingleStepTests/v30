# V30 undefined core index

See [index.csv](index.csv) for individual cases and [index.json](index.json) for file hashes.

| File | Tests | What it tests |
| --- | ---: | --- |
| [0F21.MOO.gz](0F21.MOO.gz) | 10 | Testing ADD4S continuation (0F21) after decimal setup and after positive/negative IMUL. |
| [0F23.MOO.gz](0F23.MOO.gz) | 2 | Testing SUB4S continuation (0F23) after decimal setup. |
| [0F24.MOO.gz](0F24.MOO.gz) | 2 | Testing ALU4S decoder-hole opcode (0F24) after decimal setup. |
| [0F25.MOO.gz](0F25.MOO.gz) | 2 | Testing ALU4S continuation (0F25) after decimal setup. |
| [0F27.MOO.gz](0F27.MOO.gz) | 2 | Testing CMP4S continuation (0F27) after decimal setup. |
| [0F30.MOO.gz](0F30.MOO.gz) | 1 | Testing undefined opcode 0F30 (falls through to 0F31 BINS, reg form C1). |
| [0F31.MOO.gz](0F31.MOO.gz) | 2 | Testing undefined 0F31 memory form after explicit PUSHF OPR setup, plus standalone 0F31 C1. |
| [0F32.MOO.gz](0F32.MOO.gz) | 1 | Testing undefined opcode 0F32 (falls through to 0F33 BEXT, reg form C1). |
| [0F34.MOO.gz](0F34.MOO.gz) | 23 | Testing BEXT continuation (0F34) with loop count seeded via JCXZ and temporary setup via MUL. |
| [0F35.MOO.gz](0F35.MOO.gz) | 1 | Testing undefined opcode 0F35 (falls through to 0F39 BINS imm8, with explicit immediate byte 90h). |
| [0F36.MOO.gz](0F36.MOO.gz) | 1 | Testing undefined opcode 0F36 (falls through to 0F39 BINS imm8, with explicit immediate byte 90h). |
| [0F37.MOO.gz](0F37.MOO.gz) | 1 | Testing undefined opcode 0F37 (falls through to 0F39 BINS imm8, with explicit immediate byte 90h). |
| [0F38.MOO.gz](0F38.MOO.gz) | 1 | Testing undefined opcode 0F38 (falls through to 0F39 BINS imm8, with explicit immediate byte 90h). |
| [0F39.MOO.gz](0F39.MOO.gz) | 1 | Testing undefined 0F39 [BX] memory form after explicit PUSHF OPR setup. |
| [0F3B.MOO.gz](0F3B.MOO.gz) | 1 | Testing undefined 0F3B [BX] memory form after explicit PUSHF OPR setup. |
| [0F3C.MOO.gz](0F3C.MOO.gz) | 17 | Testing aliased BEXT continuation (0F3C) with loop count seeded via JCXZ and temporary setup via MUL. |
| [63.MOO.gz](63.MOO.gz) | 2 | Testing undefined opcode 63 (memory ModR/M 07 and register ModR/M C0 forms). |
| [8C.MOO.gz](8C.MOO.gz) | 4 | Testing reserved segment selectors (/4–/7) in MOV reg,sreg. |
| [8D.MOO.gz](8D.MOO.gz) | 65 | Testing register-form LEA exposing prepared internal arithmetic/address operands. |
| [8E.MOO.gz](8E.MOO.gz) | 4 | Testing reserved segment selectors (/4–/7) in MOV sreg,reg. |
| [8F.MOO.gz](8F.MOO.gz) | 1063 | Testing undefined POP (8F) register forms and reserved selectors, including deferred-read effects on following instructions. |
| [D6.MOO.gz](D6.MOO.gz) | 4 | Testing undocumented XLAT alias (D6). |
| [F6.1.MOO.gz](F6.1.MOO.gz) | 2 | Testing undocumented byte TEST alias (F6 /1) with memory and register operands. |
| [F7.1.MOO.gz](F7.1.MOO.gz) | 2 | Testing undocumented word TEST alias (F7 /1) with memory and register operands. |
| [FE.2.MOO.gz](FE.2.MOO.gz) | 4 | Testing undefined 8-bit group FE /2 (CALL) with and without operand setup. |
| [FE.3.MOO.gz](FE.3.MOO.gz) | 1 | Testing undefined 8-bit group FE /3 (CALLF) with memory operand. |
| [FE.4.MOO.gz](FE.4.MOO.gz) | 4 | Testing undefined 8-bit group FE /4 (JMP) with and without operand setup. |
| [FE.5.MOO.gz](FE.5.MOO.gz) | 1 | Testing undefined 8-bit group FE /5 (JMPF) with memory operand. |
| [FE.6.MOO.gz](FE.6.MOO.gz) | 4 | Testing undefined 8-bit group FE /6 (PUSH) with and without operand setup. |
| [FE.7.MOO.gz](FE.7.MOO.gz) | 4 | Testing undefined 8-bit group FE /7 (PUSH) with and without operand setup. |
| [FF.0.MOO.gz](FF.0.MOO.gz) | 8 | Testing undocumented F1 prefix on memory INC (LOCK pin behavior, including after CLC). |
| [FF.7.MOO.gz](FF.7.MOO.gz) | 1 | Testing undocumented group FF /7 (PUSH) with register operand. |
