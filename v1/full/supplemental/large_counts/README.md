# Large-count shift, rotate and ENTER tests

Single-instruction tests using counts beyond the randomized core range (**156 tests in 33 files**, MOO 1.2 / collection 1.0, 43,644 clocks):

- `C0.0`–`C0.7`, `C1.0`–`C1.7`: byte and word immediate-count shifts/rotates at counts **64, 127, 128 and 255** (including the undocumented `/6` `SHL` alias).
- `D2.0`–`D2.7`, `D3.0`–`D3.7`: byte and word `CL`-count shifts/rotates at counts **64, 127, 128 and 255**.
- `C8.MOO.gz`: `ENTER` with nesting levels **31, 32, 63, 64, 127, 128 and 255** across both initial queue states and IP alignments.

These run with no external interrupt inputs or initial `TF`. See [INDEX.md](INDEX.md) | [Case index](index.csv) | [File hashes](index.json) | [HTML report](moo_report.html) | [CSV report](moo_report.csv).
