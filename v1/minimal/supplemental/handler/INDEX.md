# Exception-handler continuation test

Faulting `IDIV` jumping via vector 0 directly into zero-operand `ADD4S`. See [index.csv](index.csv) for individual cases and [index.json](index.json) for file hashes.

| File                       | Tests | What it tests                                                                                   |
| -------------------------- | ----: | ----------------------------------------------------------------------------------------------- |
| [0F20.MOO.gz](0F20.MOO.gz) |     4 | Testing faulting byte IDIV (0100h / FFh) jumping via vector 0 directly into zero-operand ADD4S. |
