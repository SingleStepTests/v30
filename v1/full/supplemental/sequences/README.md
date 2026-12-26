# Instruction-sequence regressions

Multi-instruction sequences testing stale internal temporaries, flag forwarding, prefix cleanup, stack `SP` updates, back-to-back I/O ordering, and raw `MD=0` `POPF`/`IRET` handling (**4,580 tests in 41 files**, MOO 1.2 / collection 1.0, 52,018 clocks).

Run each complete `BYTS` sequence from `INIT` without resetting internal CPU state between instructions. No external interrupt inputs or initial `TF` are used. Apply `FINA`/`RMSK` when comparing `FLAGS`.

See [INDEX.md](INDEX.md) | [Case index](index.csv) | [File hashes](index.json) | [HTML report](moo_report.html) | [CSV report](moo_report.csv).
