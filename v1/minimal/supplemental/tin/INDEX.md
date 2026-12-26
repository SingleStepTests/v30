# Timed supplemental sequences

Cycle-timed `INTR`/`NMI`/`TEST` and `TF` sequences. See [index.csv](index.csv) for individual cases and [index.json](index.json) for file hashes.

| File                   | Tests | What it tests                                                                                                                        |
| ---------------------- | ----: | ------------------------------------------------------------------------------------------------------------------------------------ |
| [07.MOO.gz](07.MOO.gz) |    18 | Testing POP ES followed by MOV AX,BX for segment-load interrupt/trap shadow behavior.                                                |
| [17.MOO.gz](17.MOO.gz) |    74 | Testing POP SS interrupt/trap shadow chaining, flag changes and event priority before MOV SP, POPF, POP SS, INT3 or divide-by-zero.  |
| [1F.MOO.gz](1F.MOO.gz) |    18 | Testing POP DS followed by MOV AX,BX for segment-load interrupt/trap shadow behavior.                                                |
| [8C.MOO.gz](8C.MOO.gz) |    18 | Testing MOV AX,SS followed by MOV BX,CX as segment-register read controls for interrupt/trap shadows.                                |
| [8E.MOO.gz](8E.MOO.gz) |    36 | Testing MOV SS followed by MOV SP or REP MOVSB for TF/INTR/NMI deferral across edge timings, alignments and queue states.            |
| [9B.MOO.gz](9B.MOO.gz) |    72 | Testing WAIT followed by CLI, MOV AX,BX or HLT with TF/INTR/NMI and TEST already-low or held-high pulses.                            |
| [9D.MOO.gz](9D.MOO.gz) |     2 | Testing POPF loading FLAGS=7FFFh (MD=0, TF=1, IF=1) and trapping while staying in native mode.                                       |
| [A4.MOO.gz](A4.MOO.gz) |    32 | Testing interrupted REP MOVSB after ES+LOCK arithmetic or early-exit ES REPNE SCASB for prefix-class cleanup and restart IP.         |
| [A6.MOO.gz](A6.MOO.gz) |    96 | Testing conditional REPE/REPNE CMPSB exit vs INTR across single-clock sweep edges, queue states, alignments and continuing controls. |
| [CF.MOO.gz](CF.MOO.gz) |     2 | Testing IRET loading FLAGS=7FFFh (MD=0, TF=1, IF=1) and trapping while staying in native mode.                                       |
| [FB.MOO.gz](FB.MOO.gz) |    54 | Testing STI followed by CLI, MOV SS/NOP or REP MOVSB for interrupt enabling, disabling and chained shadows.                          |
