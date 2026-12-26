# Supplemental test index (full)

Per-file descriptions across all seven supplemental directories. See [index.csv](index.csv) for individual test cases and [index.json](index.json) for file hashes.

| File | Tests | What it tests |
| --- | ---: | --- |
| [ea/01.MOO.gz](ea/01.MOO.gz) | 8 | Testing memory ADD read-modify-write timing with and without byte displacements. |
| [ea/89.MOO.gz](ea/89.MOO.gz) | 6 | Testing MOV mem,AX store timing issued by microcode. |
| [ea/8A.MOO.gz](ea/8A.MOO.gz) | 8 | Testing MOV AL,mem byte read timing with and without byte displacements. |
| [ea/8B.MOO.gz](ea/8B.MOO.gz) | 66 | Testing MOV AX,mem load timing across queue phases, IP alignments, addressing modes and displacements. |
| [ea/8C.MOO.gz](ea/8C.MOO.gz) | 8 | Testing MOV mem,DS write timing through DS and SS. |
| [handler/0F20.MOO.gz](handler/0F20.MOO.gz) | 4 | Testing faulting byte IDIV (0100h / FFh) jumping via vector 0 directly into zero-operand ADD4S. |
| [hlt/F4.MOO.gz](hlt/F4.MOO.gz) | 6 | Testing HLT wake-up timing with INTR asserted during T2, T3 or T4 of the second code fetch at odd and even IP. |
| [k_selection/0F10.MOO.gz](k_selection/0F10.MOO.gz) | 3 | Testing byte TEST1 (CL index) followed by CWD for K-source selection and wrapping bit indices. |
| [k_selection/0F11.MOO.gz](k_selection/0F11.MOO.gz) | 3 | Testing word TEST1 (CL index) followed by CWD for K-source selection and wrapping bit indices. |
| [k_selection/0F12.MOO.gz](k_selection/0F12.MOO.gz) | 3 | Testing byte CLR1 (CL index) followed by CWD for K-source selection and wrapping bit indices. |
| [k_selection/0F13.MOO.gz](k_selection/0F13.MOO.gz) | 3 | Testing word CLR1 (CL index) followed by CWD for K-source selection and wrapping bit indices. |
| [k_selection/0F14.MOO.gz](k_selection/0F14.MOO.gz) | 3 | Testing byte SET1 (CL index) followed by CWD for K-source selection and wrapping bit indices. |
| [k_selection/0F15.MOO.gz](k_selection/0F15.MOO.gz) | 3 | Testing word SET1 (CL index) followed by CWD for K-source selection and wrapping bit indices. |
| [k_selection/0F16.MOO.gz](k_selection/0F16.MOO.gz) | 3 | Testing byte NOT1 (CL index) followed by CWD for K-source selection and wrapping bit indices. |
| [k_selection/0F17.MOO.gz](k_selection/0F17.MOO.gz) | 3 | Testing word NOT1 (CL index) followed by CWD for K-source selection and wrapping bit indices. |
| [k_selection/0F18.MOO.gz](k_selection/0F18.MOO.gz) | 9 | Testing byte TEST1 (immediate index) followed by CWD for K-source selection and bit-mask positions. |
| [k_selection/0F19.MOO.gz](k_selection/0F19.MOO.gz) | 18 | Testing word TEST1 (immediate index) followed by CWD for K-source selection and bit-mask positions. |
| [k_selection/0F1A.MOO.gz](k_selection/0F1A.MOO.gz) | 3 | Testing byte CLR1 (immediate index) followed by CWD for K-source selection and bit-mask positions. |
| [k_selection/0F1B.MOO.gz](k_selection/0F1B.MOO.gz) | 3 | Testing word CLR1 (immediate index) followed by CWD for K-source selection and bit-mask positions. |
| [k_selection/0F1C.MOO.gz](k_selection/0F1C.MOO.gz) | 3 | Testing byte SET1 (immediate index) followed by CWD for K-source selection and bit-mask positions. |
| [k_selection/0F1D.MOO.gz](k_selection/0F1D.MOO.gz) | 3 | Testing word SET1 (immediate index) followed by CWD for K-source selection and bit-mask positions. |
| [k_selection/0F1E.MOO.gz](k_selection/0F1E.MOO.gz) | 3 | Testing byte NOT1 (immediate index) followed by CWD for K-source selection and bit-mask positions. |
| [k_selection/0F1F.MOO.gz](k_selection/0F1F.MOO.gz) | 3 | Testing word NOT1 (immediate index) followed by CWD for K-source selection and bit-mask positions. |
| [k_selection/0F20.MOO.gz](k_selection/0F20.MOO.gz) | 12 | Testing ADD4S followed by CWD across zero, unadjusted, decimal-correction and multi-byte carry cases. |
| [k_selection/0F22.MOO.gz](k_selection/0F22.MOO.gz) | 12 | Testing SUB4S followed by CWD across zero, unadjusted, decimal-correction and multi-byte borrow cases. |
| [k_selection/0F26.MOO.gz](k_selection/0F26.MOO.gz) | 12 | Testing CMP4S followed by CWD across zero, unadjusted, decimal-correction and multi-byte borrow cases. |
| [k_selection/27.MOO.gz](k_selection/27.MOO.gz) | 28 | Testing DAA followed by CWD across adjustment thresholds, AF/CF combinations and decimal/bit-mask transitions. |
| [k_selection/2F.MOO.gz](k_selection/2F.MOO.gz) | 25 | Testing DAS followed by CWD across adjustment thresholds, AF/CF combinations and DAS-to-DAA transitions. |
| [k_selection/37.MOO.gz](k_selection/37.MOO.gz) | 13 | Testing AAA followed by CWD across adjustment states, AH sign-boundary crossings and AAA-to-AAS transitions. |
| [k_selection/3F.MOO.gz](k_selection/3F.MOO.gz) | 13 | Testing AAS followed by CWD across adjustment states, AH sign-boundary crossings and AAS-to-AAA transitions. |
| [k_selection/99.MOO.gz](k_selection/99.MOO.gz) | 4 | Testing NOP followed by CWD as baseline sign-extension controls (AX=0000h, 7FFFh, 8000h and FFFFh). |
| [large_counts/C0.0.MOO.gz](large_counts/C0.0.MOO.gz) | 4 | Testing byte ROL with large immediate counts (64, 127, 128 and 255). |
| [large_counts/C0.1.MOO.gz](large_counts/C0.1.MOO.gz) | 4 | Testing byte ROR with large immediate counts (64, 127, 128 and 255). |
| [large_counts/C0.2.MOO.gz](large_counts/C0.2.MOO.gz) | 4 | Testing byte RCL with large immediate counts (64, 127, 128 and 255). |
| [large_counts/C0.3.MOO.gz](large_counts/C0.3.MOO.gz) | 4 | Testing byte RCR with large immediate counts (64, 127, 128 and 255). |
| [large_counts/C0.4.MOO.gz](large_counts/C0.4.MOO.gz) | 4 | Testing byte SHL with large immediate counts (64, 127, 128 and 255). |
| [large_counts/C0.5.MOO.gz](large_counts/C0.5.MOO.gz) | 4 | Testing byte SHR with large immediate counts (64, 127, 128 and 255). |
| [large_counts/C0.6.MOO.gz](large_counts/C0.6.MOO.gz) | 4 | Testing byte SHL (undocumented /6 alias) with large immediate counts (64, 127, 128 and 255). |
| [large_counts/C0.7.MOO.gz](large_counts/C0.7.MOO.gz) | 4 | Testing byte SAR with large immediate counts (64, 127, 128 and 255). |
| [large_counts/C1.0.MOO.gz](large_counts/C1.0.MOO.gz) | 4 | Testing word ROL with large immediate counts (64, 127, 128 and 255). |
| [large_counts/C1.1.MOO.gz](large_counts/C1.1.MOO.gz) | 4 | Testing word ROR with large immediate counts (64, 127, 128 and 255). |
| [large_counts/C1.2.MOO.gz](large_counts/C1.2.MOO.gz) | 4 | Testing word RCL with large immediate counts (64, 127, 128 and 255). |
| [large_counts/C1.3.MOO.gz](large_counts/C1.3.MOO.gz) | 4 | Testing word RCR with large immediate counts (64, 127, 128 and 255). |
| [large_counts/C1.4.MOO.gz](large_counts/C1.4.MOO.gz) | 4 | Testing word SHL with large immediate counts (64, 127, 128 and 255). |
| [large_counts/C1.5.MOO.gz](large_counts/C1.5.MOO.gz) | 4 | Testing word SHR with large immediate counts (64, 127, 128 and 255). |
| [large_counts/C1.6.MOO.gz](large_counts/C1.6.MOO.gz) | 4 | Testing word SHL (undocumented /6 alias) with large immediate counts (64, 127, 128 and 255). |
| [large_counts/C1.7.MOO.gz](large_counts/C1.7.MOO.gz) | 4 | Testing word SAR with large immediate counts (64, 127, 128 and 255). |
| [large_counts/C8.MOO.gz](large_counts/C8.MOO.gz) | 28 | Testing ENTER with large nesting levels (31, 32, 63, 64, 127, 128 and 255) across queue states and IP alignments. |
| [large_counts/D2.0.MOO.gz](large_counts/D2.0.MOO.gz) | 4 | Testing byte ROL with large CL counts (64, 127, 128 and 255). |
| [large_counts/D2.1.MOO.gz](large_counts/D2.1.MOO.gz) | 4 | Testing byte ROR with large CL counts (64, 127, 128 and 255). |
| [large_counts/D2.2.MOO.gz](large_counts/D2.2.MOO.gz) | 4 | Testing byte RCL with large CL counts (64, 127, 128 and 255). |
| [large_counts/D2.3.MOO.gz](large_counts/D2.3.MOO.gz) | 4 | Testing byte RCR with large CL counts (64, 127, 128 and 255). |
| [large_counts/D2.4.MOO.gz](large_counts/D2.4.MOO.gz) | 4 | Testing byte SHL with large CL counts (64, 127, 128 and 255). |
| [large_counts/D2.5.MOO.gz](large_counts/D2.5.MOO.gz) | 4 | Testing byte SHR with large CL counts (64, 127, 128 and 255). |
| [large_counts/D2.6.MOO.gz](large_counts/D2.6.MOO.gz) | 4 | Testing byte SHL (undocumented /6 alias) with large CL counts (64, 127, 128 and 255). |
| [large_counts/D2.7.MOO.gz](large_counts/D2.7.MOO.gz) | 4 | Testing byte SAR with large CL counts (64, 127, 128 and 255). |
| [large_counts/D3.0.MOO.gz](large_counts/D3.0.MOO.gz) | 4 | Testing word ROL with large CL counts (64, 127, 128 and 255). |
| [large_counts/D3.1.MOO.gz](large_counts/D3.1.MOO.gz) | 4 | Testing word ROR with large CL counts (64, 127, 128 and 255). |
| [large_counts/D3.2.MOO.gz](large_counts/D3.2.MOO.gz) | 4 | Testing word RCL with large CL counts (64, 127, 128 and 255). |
| [large_counts/D3.3.MOO.gz](large_counts/D3.3.MOO.gz) | 4 | Testing word RCR with large CL counts (64, 127, 128 and 255). |
| [large_counts/D3.4.MOO.gz](large_counts/D3.4.MOO.gz) | 4 | Testing word SHL with large CL counts (64, 127, 128 and 255). |
| [large_counts/D3.5.MOO.gz](large_counts/D3.5.MOO.gz) | 4 | Testing word SHR with large CL counts (64, 127, 128 and 255). |
| [large_counts/D3.6.MOO.gz](large_counts/D3.6.MOO.gz) | 4 | Testing word SHL (undocumented /6 alias) with large CL counts (64, 127, 128 and 255). |
| [large_counts/D3.7.MOO.gz](large_counts/D3.7.MOO.gz) | 4 | Testing word SAR with large CL counts (64, 127, 128 and 255). |
| [sequences/01.MOO.gz](sequences/01.MOO.gz) | 4 | Testing ADD consuming AX and BX modified by a preceding ROL4. |
| [sequences/04.MOO.gz](sequences/04.MOO.gz) | 4 | Testing byte immediate ADD ignoring stale temporary high bytes left by a word ADD. |
| [sequences/0F18.MOO.gz](sequences/0F18.MOO.gz) | 16 | Testing byte TEST1 preserving BH and ignoring stale word temporary bits, plus bit-mask K-selection after CWD and decimal adjustment. |
| [sequences/0F1A.MOO.gz](sequences/0F1A.MOO.gz) | 4 | Testing byte CLR1 preserving BH and ignoring stale word temporary bits. |
| [sequences/0F1C.MOO.gz](sequences/0F1C.MOO.gz) | 4 | Testing byte SET1 preserving BH and ignoring stale word temporary bits. |
| [sequences/0F1E.MOO.gz](sequences/0F1E.MOO.gz) | 4 | Testing byte NOT1 preserving BH and ignoring stale word temporary bits. |
| [sequences/0F20.MOO.gz](sequences/0F20.MOO.gz) | 20 | Testing ADD4S zero, carry and borrow handling after word ADD, negative IMUL and bit-mask K-state changes. |
| [sequences/0F22.MOO.gz](sequences/0F22.MOO.gz) | 12 | Testing SUB4S zero, carry and borrow handling after word ADD populates internal temporary high bytes. |
| [sequences/0F26.MOO.gz](sequences/0F26.MOO.gz) | 16 | Testing CMP4S zero, carry and borrow handling after word ADD and negative IMUL. |
| [sequences/27.MOO.gz](sequences/27.MOO.gz) | 44 | Testing DAA after word ADD leaving nonzero temporary high bytes, plus decimal K-selection after CWD. |
| [sequences/2F.MOO.gz](sequences/2F.MOO.gz) | 4096 | Testing DAS after ADD AX,AX populates word temporaries across seeded inputs, queue states and alignments. |
| [sequences/37.MOO.gz](sequences/37.MOO.gz) | 24 | Testing AAA after word ADD leaving nonzero temporary high bytes. |
| [sequences/3C.MOO.gz](sequences/3C.MOO.gz) | 4 | Testing byte immediate CMP ignoring stale temporary high bytes left by a word ADD. |
| [sequences/3F.MOO.gz](sequences/3F.MOO.gz) | 24 | Testing AAS after word ADD leaving nonzero temporary high bytes. |
| [sequences/50.MOO.gz](sequences/50.MOO.gz) | 8 | Testing PUSH AX using the updated SP committed by a preceding PUSHF or ENTER. |
| [sequences/58.MOO.gz](sequences/58.MOO.gz) | 4 | Testing POP AX reading the stack word after POPF rather than the popped FLAGS word. |
| [sequences/5B.MOO.gz](sequences/5B.MOO.gz) | 4 | Testing POP BX consuming the value and SP restored by an immediately preceding PUSH. |
| [sequences/6C.MOO.gz](sequences/6C.MOO.gz) | 16 | Testing non-REP INSB 16-bit address updates after a preceding instruction. |
| [sequences/6D.MOO.gz](sequences/6D.MOO.gz) | 8 | Testing non-REP INSW 16-bit address updates after a preceding instruction. |
| [sequences/6E.MOO.gz](sequences/6E.MOO.gz) | 16 | Testing non-REP OUTSB 16-bit address updates after a preceding instruction. |
| [sequences/6F.MOO.gz](sequences/6F.MOO.gz) | 8 | Testing non-REP OUTSW 16-bit address updates after a preceding instruction. |
| [sequences/72.MOO.gz](sequences/72.MOO.gz) | 8 | Testing JC consuming decimal-adjust carry (taken and not-taken cases). |
| [sequences/74.MOO.gz](sequences/74.MOO.gz) | 24 | Testing JZ consuming ZF written by a preceding SAHF, TEST or AAM. |
| [sequences/75.MOO.gz](sequences/75.MOO.gz) | 8 | Testing JNZ consuming ZF written by a preceding SAHF. |
| [sequences/8B.MOO.gz](sequences/8B.MOO.gz) | 20 | Testing MOV load clearing prior segment override, seeing immediate writes, and using updated DI or LEA results. |
| [sequences/99.MOO.gz](sequences/99.MOO.gz) | 8 | Testing CWD sign-extending AX after CBW replaces an initially opposite-sign AH. |
| [sequences/9D.MOO.gz](sequences/9D.MOO.gz) | 12 | Testing POPF loading raw FLAGS with MD=0 and noncanonical reserved bits while staying in native mode. |
| [sequences/A4.MOO.gz](sequences/A4.MOO.gz) | 20 | Testing MOVSB ignoring stale REP from prior non-string, zero-trip or completed REP instructions, plus back-to-back REP exits. |
| [sequences/A6.MOO.gz](sequences/A6.MOO.gz) | 20 | Testing CMPSB ignoring stale REP from arithmetic, plus no-IRQ controls for REPE/REPNE conditional exit. |
| [sequences/A8.MOO.gz](sequences/A8.MOO.gz) | 4 | Testing byte immediate TEST ignoring stale temporary high bytes left by a word ADD. |
| [sequences/AE.MOO.gz](sequences/AE.MOO.gz) | 4 | Testing SCASB ignoring a stale REPC prefix with CF=1 set by a preceding ADD. |
| [sequences/CE.MOO.gz](sequences/CE.MOO.gz) | 8 | Testing INTO observing overflow set by a preceding INC, including the word-register path. |
| [sequences/CF.MOO.gz](sequences/CF.MOO.gz) | 12 | Testing IRET loading raw FLAGS with MD=0 and noncanonical reserved bits while staying in native mode. |
| [sequences/D4.MOO.gz](sequences/D4.MOO.gz) | 4 | Testing AAM using its byte radix after MUL populates word temporaries. |
| [sequences/D7.MOO.gz](sequences/D7.MOO.gz) | 28 | Testing XLAT resetting address-addition state after SUB, DEC, SHR, MOVSB, STOSW, XOR and byte arithmetic (16-bit sum wrap). |
| [sequences/EC.MOO.gz](sequences/EC.MOO.gz) | 4 | Testing back-to-back I/O write/read bus ordering (unconnected input returns FFh). |
| [sequences/F5.MOO.gz](sequences/F5.MOO.gz) | 12 | Testing CMC complementing CF written by a preceding SAHF or byte ADD. |
| [sequences/F6.7.MOO.gz](sequences/F6.7.MOO.gz) | 8 | Testing signed byte IDIV after a nonzero packed-decimal subtraction. |
| [sequences/F7.5.MOO.gz](sequences/F7.5.MOO.gz) | 24 | Testing word IMUL sign initialization after a prior IMUL, negative IDIV or nonzero packed-decimal result. |
| [sequences/F8.MOO.gz](sequences/F8.MOO.gz) | 8 | Testing CLC clearing CF written by a preceding SAHF. |
| [sequences/FF.0.MOO.gz](sequences/FF.0.MOO.gz) | 4 | Testing whether a LOCK prefix on CLC leaks onto a following memory INC bus cycle. |
| [tin/07.MOO.gz](tin/07.MOO.gz) | 18 | Testing POP ES followed by MOV AX,BX for segment-load interrupt/trap shadow behavior. |
| [tin/17.MOO.gz](tin/17.MOO.gz) | 74 | Testing POP SS interrupt/trap shadow chaining, flag changes and event priority before MOV SP, POPF, POP SS, INT3 or divide-by-zero. |
| [tin/1F.MOO.gz](tin/1F.MOO.gz) | 18 | Testing POP DS followed by MOV AX,BX for segment-load interrupt/trap shadow behavior. |
| [tin/8C.MOO.gz](tin/8C.MOO.gz) | 18 | Testing MOV AX,SS followed by MOV BX,CX as segment-register read controls for interrupt/trap shadows. |
| [tin/8E.MOO.gz](tin/8E.MOO.gz) | 36 | Testing MOV SS followed by MOV SP or REP MOVSB for TF/INTR/NMI deferral across edge timings, alignments and queue states. |
| [tin/9B.MOO.gz](tin/9B.MOO.gz) | 72 | Testing WAIT followed by CLI, MOV AX,BX or HLT with TF/INTR/NMI and TEST already-low or held-high pulses. |
| [tin/9D.MOO.gz](tin/9D.MOO.gz) | 2 | Testing POPF loading FLAGS=7FFFh (MD=0, TF=1, IF=1) and trapping while staying in native mode. |
| [tin/A4.MOO.gz](tin/A4.MOO.gz) | 32 | Testing interrupted REP MOVSB after ES+LOCK arithmetic or early-exit ES REPNE SCASB for prefix-class cleanup and restart IP. |
| [tin/A6.MOO.gz](tin/A6.MOO.gz) | 96 | Testing conditional REPE/REPNE CMPSB exit vs INTR across single-clock sweep edges, queue states, alignments and continuing controls. |
| [tin/CF.MOO.gz](tin/CF.MOO.gz) | 2 | Testing IRET loading FLAGS=7FFFh (MD=0, TF=1, IF=1) and trapping while staying in native mode. |
| [tin/FB.MOO.gz](tin/FB.MOO.gz) | 54 | Testing STI followed by CLI, MOV SS/NOP or REP MOVSB for interrupt enabling, disabling and chained shadows. |
