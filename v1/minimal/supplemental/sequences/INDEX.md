# Instruction-sequence regressions

Multi-instruction sequences testing stale temporaries, flag forwarding, prefix cleanup, stack SP updates and raw `MD=0` `POPF`/`IRET`. See [index.csv](index.csv) for individual cases and [index.json](index.json) for file hashes.

| File                       | Tests | What it tests                                                                                                                        |
| -------------------------- | ----: | ------------------------------------------------------------------------------------------------------------------------------------ |
| [01.MOO.gz](01.MOO.gz)     |     4 | Testing ADD consuming AX and BX modified by a preceding ROL4.                                                                        |
| [04.MOO.gz](04.MOO.gz)     |     4 | Testing byte immediate ADD ignoring stale temporary high bytes left by a word ADD.                                                   |
| [0F18.MOO.gz](0F18.MOO.gz) |    16 | Testing byte TEST1 preserving BH and ignoring stale word temporary bits, plus bit-mask K-selection after CWD and decimal adjustment. |
| [0F1A.MOO.gz](0F1A.MOO.gz) |     4 | Testing byte CLR1 preserving BH and ignoring stale word temporary bits.                                                              |
| [0F1C.MOO.gz](0F1C.MOO.gz) |     4 | Testing byte SET1 preserving BH and ignoring stale word temporary bits.                                                              |
| [0F1E.MOO.gz](0F1E.MOO.gz) |     4 | Testing byte NOT1 preserving BH and ignoring stale word temporary bits.                                                              |
| [0F20.MOO.gz](0F20.MOO.gz) |    20 | Testing ADD4S zero, carry and borrow handling after word ADD, negative IMUL and bit-mask K-state changes.                            |
| [0F22.MOO.gz](0F22.MOO.gz) |    12 | Testing SUB4S zero, carry and borrow handling after word ADD populates internal temporary high bytes.                                |
| [0F26.MOO.gz](0F26.MOO.gz) |    16 | Testing CMP4S zero, carry and borrow handling after word ADD and negative IMUL.                                                      |
| [27.MOO.gz](27.MOO.gz)     |    44 | Testing DAA after word ADD leaving nonzero temporary high bytes, plus decimal K-selection after CWD.                                 |
| [2F.MOO.gz](2F.MOO.gz)     |   259 | Testing DAS after ADD AX,AX populates word temporaries across seeded inputs, queue states and alignments.                            |
| [37.MOO.gz](37.MOO.gz)     |    24 | Testing AAA after word ADD leaving nonzero temporary high bytes.                                                                     |
| [3C.MOO.gz](3C.MOO.gz)     |     4 | Testing byte immediate CMP ignoring stale temporary high bytes left by a word ADD.                                                   |
| [3F.MOO.gz](3F.MOO.gz)     |    24 | Testing AAS after word ADD leaving nonzero temporary high bytes.                                                                     |
| [50.MOO.gz](50.MOO.gz)     |     8 | Testing PUSH AX using the updated SP committed by a preceding PUSHF or ENTER.                                                        |
| [58.MOO.gz](58.MOO.gz)     |     4 | Testing POP AX reading the stack word after POPF rather than the popped FLAGS word.                                                  |
| [5B.MOO.gz](5B.MOO.gz)     |     4 | Testing POP BX consuming the value and SP restored by an immediately preceding PUSH.                                                 |
| [6C.MOO.gz](6C.MOO.gz)     |    16 | Testing non-REP INSB 16-bit address updates after a preceding instruction.                                                           |
| [6D.MOO.gz](6D.MOO.gz)     |     8 | Testing non-REP INSW 16-bit address updates after a preceding instruction.                                                           |
| [6E.MOO.gz](6E.MOO.gz)     |    16 | Testing non-REP OUTSB 16-bit address updates after a preceding instruction.                                                          |
| [6F.MOO.gz](6F.MOO.gz)     |     8 | Testing non-REP OUTSW 16-bit address updates after a preceding instruction.                                                          |
| [72.MOO.gz](72.MOO.gz)     |     8 | Testing JC consuming decimal-adjust carry (taken and not-taken cases).                                                               |
| [74.MOO.gz](74.MOO.gz)     |    24 | Testing JZ consuming ZF written by a preceding SAHF, TEST or AAM.                                                                    |
| [75.MOO.gz](75.MOO.gz)     |     8 | Testing JNZ consuming ZF written by a preceding SAHF.                                                                                |
| [8B.MOO.gz](8B.MOO.gz)     |    20 | Testing MOV load clearing prior segment override, seeing immediate writes, and using updated DI or LEA results.                      |
| [99.MOO.gz](99.MOO.gz)     |     8 | Testing CWD sign-extending AX after CBW replaces an initially opposite-sign AH.                                                      |
| [9D.MOO.gz](9D.MOO.gz)     |    12 | Testing POPF loading raw FLAGS with MD=0 and noncanonical reserved bits while staying in native mode.                                |
| [A4.MOO.gz](A4.MOO.gz)     |    20 | Testing MOVSB ignoring stale REP from prior non-string, zero-trip or completed REP instructions, plus back-to-back REP exits.        |
| [A6.MOO.gz](A6.MOO.gz)     |    20 | Testing CMPSB ignoring stale REP from arithmetic, plus no-IRQ controls for REPE/REPNE conditional exit.                              |
| [A8.MOO.gz](A8.MOO.gz)     |     4 | Testing byte immediate TEST ignoring stale temporary high bytes left by a word ADD.                                                  |
| [AE.MOO.gz](AE.MOO.gz)     |     4 | Testing SCASB ignoring a stale REPC prefix with CF=1 set by a preceding ADD.                                                         |
| [CE.MOO.gz](CE.MOO.gz)     |     8 | Testing INTO observing overflow set by a preceding INC, including the word-register path.                                            |
| [CF.MOO.gz](CF.MOO.gz)     |    12 | Testing IRET loading raw FLAGS with MD=0 and noncanonical reserved bits while staying in native mode.                                |
| [D4.MOO.gz](D4.MOO.gz)     |     4 | Testing AAM using its byte radix after MUL populates word temporaries.                                                               |
| [D7.MOO.gz](D7.MOO.gz)     |    28 | Testing XLAT resetting address-addition state after SUB, DEC, SHR, MOVSB, STOSW, XOR and byte arithmetic (16-bit sum wrap).          |
| [EC.MOO.gz](EC.MOO.gz)     |     4 | Testing back-to-back I/O write/read bus ordering (unconnected input returns FFh).                                                    |
| [F5.MOO.gz](F5.MOO.gz)     |    12 | Testing CMC complementing CF written by a preceding SAHF or byte ADD.                                                                |
| [F6.7.MOO.gz](F6.7.MOO.gz) |     8 | Testing signed byte IDIV after a nonzero packed-decimal subtraction.                                                                 |
| [F7.5.MOO.gz](F7.5.MOO.gz) |    24 | Testing word IMUL sign initialization after a prior IMUL, negative IDIV or nonzero packed-decimal result.                            |
| [F8.MOO.gz](F8.MOO.gz)     |     8 | Testing CLC clearing CF written by a preceding SAHF.                                                                                 |
| [FF.0.MOO.gz](FF.0.MOO.gz) |     4 | Testing whether a LOCK prefix on CLC leaks onto a following memory INC bus cycle.                                                    |
