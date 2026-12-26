# Effective address timing tests

Consecutive sequences testing memory-transfer timing across queue phases, alignments and displacements. See [index.csv](index.csv) for individual cases and [index.json](index.json) for file hashes.

| File | Tests | What it tests |
| --- | ---: | --- |
| [01.MOO.gz](01.MOO.gz) | 8 | Testing memory ADD read-modify-write timing with and without byte displacements. |
| [89.MOO.gz](89.MOO.gz) | 6 | Testing MOV mem,AX store timing issued by microcode. |
| [8A.MOO.gz](8A.MOO.gz) | 8 | Testing MOV AL,mem byte read timing with and without byte displacements. |
| [8B.MOO.gz](8B.MOO.gz) | 66 | Testing MOV AX,mem load timing across queue phases, IP alignments, addressing modes and displacements. |
| [8C.MOO.gz](8C.MOO.gz) | 8 | Testing MOV mem,DS write timing through DS and SS. |
