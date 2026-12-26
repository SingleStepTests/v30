# V30 undefined long index

See [index.csv](index.csv) for individual cases and [index.json](index.json) for file hashes.

| File | Tests | What it tests |
| --- | ---: | --- |
| [0F20.MOO.gz](0F20.MOO.gz) | 1 | Testing million-cycle ADD4S with CL=0 (65,536-iteration loop counter underflow). |
| [0F22.MOO.gz](0F22.MOO.gz) | 1 | Testing million-cycle SUB4S with CL=255 (65,536-iteration loop counter underflow). |
| [0F26.MOO.gz](0F26.MOO.gz) | 1 | Testing million-cycle CMP4S with CL=0 (65,536-iteration loop counter underflow). |
| [0F33.MOO.gz](0F33.MOO.gz) | 1 | Testing long undefined 0F33 [BX] memory form after explicit PUSHF OPR setup. |
| [0F3A.MOO.gz](0F3A.MOO.gz) | 1 | Testing long undefined 0F3A (falls through to 0F3B BEXT imm8, with explicit immediate byte 90h). |
