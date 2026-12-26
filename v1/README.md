# NEC V30 V1 tests

Choose [full](full/README.md) for the complete collection or [minimal](minimal/README.md)
for a shorter regression run. Search the chosen directory recursively for `*.MOO.gz`.
The minimal tests also appear in the full suite, so running both repeats work.

| Collection           | MOO 1.2 files |     Tests | Recorded clocks |
| -------------------- | ------------: | --------: | --------------: |
| [full/](full/)       |         1,213 | 2,497,431 |     136,219,471 |
| [minimal/](minimal/) |         1,175 |    47,507 |       3,325,790 |

The minimal selection includes supplemental sequences. The [undefined tests](full/undefined/) are
available in the full collection only.

The [archive manifest](manifest.csv) lists every file relative to this directory,
with its test count, recorded clocks, compressed size in bytes and SHA-256.
Before comparing a result, check the test's `HASH` against the
[revocation list](revocation_list.txt). The list uses one hexadecimal hash per line.
Lines starting with `#` are comments.

See the [repository guide](../README.md) for CPU behavior and replay instructions.
