# V30 supplemental regressions

**5,452 tests in 116 files**, MOO 1.2 / collection 1.0. These tests cover multi-instruction interactions and large-count edge cases that don't fit in the single-instruction core suite. Every test was captured and replayed on a physical NEC V30.

See [INDEX.md](INDEX.md) for per-file descriptions, [index.csv](index.csv) for individual cases (disassembly, SHA-1, initial registers, queue selection and input schedule), and [index.json](index.json) for file descriptions, counts and compressed SHA-256 hashes.

| Location | Files | Tests | Purpose | Replay |
| --- | ---: | ---: | --- | --- |
| [large_counts](large_counts/README.md) | 33 | 156 | Single-instruction shifts/rotates (64, 127, 128, 255) and `ENTER` nesting levels (31–255) | Standard single-instruction replay. No external inputs or initial `TF`. |
| [sequences](sequences/README.md) | 41 | 4,580 | Stale temporary high bytes, flag forwarding, prefix cleanup, stack `SP` updates, `ADD`/`DAA`/`DAS`/`AAA`/`AAS` and raw `POPF`/`IRET` `FLAGS` | Run the complete sequence without resetting between instructions. No external inputs or initial `TF`. |
| [k_selection](k_selection/README.md) | 24 | 188 | Decimal-adjustment and bit-mask instructions followed by `CWD` across all 16 native `K`-read sites | Run the complete sequence without resetting between instructions. No active `TF`/`INTR`/`NMI`. |
| [ea](ea/README.md) | 5 | 96 | Effective address timing across queue refills, back-to-back fetches, byte displacements and split words | Use the recorded queue and run each sequence without resetting between instructions. No external inputs. |
| [hlt](hlt/README.md) | 1 | 6 | `HLT` wake-up at odd and even `IP` | Begin with an empty queue. Assert `INTR` at the recorded clock and continue through interrupt entry. |
| [tin](tin/README.md#file-descriptions) | 11 | 422 | Segment-register and `STI` shadows, `POPF` clearing flags, interrupted adjacent `REP` operations, raw `TF`-setting `FLAGS`, and `WAIT` followed by a non-`NOP` | Reproduce `TF` and the recorded `CYCL` `INTR`/`NMI`/`TEST` pin schedule. An event may interrupt the sequence before its later instructions run. |
| [handler](handler/README.md) | 1 | 4 | Faulting `IDIV` followed by zero-operand `ADD4S` inside the divide-error handler | Continue into the handler; don't stop at its first fetch. See the handler notes below. |

The undocumented `IMUL`-to-`0F21` continuation and `F1` probes live in [v1/full/undefined/core](../undefined/core/INDEX.md), with timed `F1`/`REP` probes in [v1/full/undefined/tin](../undefined/tin/INDEX.md).

## Notes on the test sequences

- `XOR`/`XLAT` starts with `AX=0100h`, `BX=0130h`. After `XOR`, `AL=30h`, so the table read hits `0160h` instead of stale `0100h` and returns a different byte from RAM.
- `ADD`-before-adjust cases choose `AX` to set up the desired `AF`/`CF` and low-nibble conditions (`ADD` overwrites initial arithmetic flags). `AX=0A04h` is the no-adjust control; `AX=0A05h` triggers adjustment.
- The adjacent `REP` pair is `ES REPNE SCASB; REP MOVSB`: equality stops the first instruction after one iteration with `CX=4` left. Separate zero-trip and completed `REP` cases precede an unprefixed `MOVSB` with no `CX` reload in between.
- I/O reads return the harness's unconnected bus value (`FFh`/`FFFFh`), not loopback.
- `POPF` and `IRET` pop raw noncanonical `FLAGS`, including `MD=0`. All tests start in reset-native mode (no `BRKEM`/`RETEM` session), and native mode remains set on the chip.

Normal sequences cover both initial queue states and both `IP` alignments. `TIN` sequences include early and late input edges (with prefetch disabled when initial `TF` is set).

## Handler continuation and FLAGS masks

The handler test runs `IDIV BL; ADD4S; LAHF; AND AH,40h`. `IDIV` overflows and vector 0 jumps directly to the adjacent `ADD4S`. The `LAHF`/`AND` tail isolates `ADD4S`'s `ZF` into `AH=40h` without comparing its undefined arithmetic flags. Apply the `FLAGS` mask to the pushed exception frame too—conservative masking keeps `IDIV`'s undefined stacked flags out of comparisons while `AH` still checks the BCD zero result.

Replaying the handler file on ArduinoX86 requires:

```toml
[test_exec]
raw_capture = true
capture_cycle_limit = 4000
follow_in_range_branches = true
```

This keeps capturing across branches and exceptions that land inside `BYTS` (by default the firmware stops on any control transfer). All other supplemental files use ordinary queue termination with `follow_in_range_branches = false`.

`FLAGS` masks cover the full sequence. Where an interrupt can arrive before a later instruction redefines a flag, the mask conservatively excludes the union of possible undefined outputs.

All seven directories have matching subsets in `v1/minimal`: [large_counts](../../minimal/supplemental/large_counts/), [sequences](../../minimal/supplemental/sequences/), [k_selection](../../minimal/supplemental/k_selection/), [ea](../../minimal/supplemental/ea/) (all 96 cases), [hlt](../../minimal/supplemental/hlt/) (all 6 cases), [tin](../../minimal/supplemental/tin/) and [handler](../../minimal/supplemental/handler/). Generation scripts, raw captures and replay receipts are kept outside this publication repository.

See [Conditional REP exit versus IRQ](../../../docs/interrupts.md#interrupted-conditional-rep-exit) for 112 additional comparisons covering `REPE`-mismatch and `REPNE`-match collisions, queue/alignment checks and continuing-repeat controls.
