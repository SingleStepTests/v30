# HLT wake-up timing test

Single `HLT` with `INTR` asserted at T2, T3 or T4 of the second code fetch at odd and even `IP`. See [index.csv](index.csv) for individual cases and [index.json](index.json) for file hashes.

| File                   | Tests | What it tests                                                                                                  |
| ---------------------- | ----: | -------------------------------------------------------------------------------------------------------------- |
| [F4.MOO.gz](F4.MOO.gz) |     6 | Testing HLT wake-up timing with INTR asserted during T2, T3 or T4 of the second code fetch at odd and even IP. |
