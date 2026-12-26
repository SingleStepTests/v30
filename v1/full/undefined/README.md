# NEC V30 V1 undefined forms

Hardware captures of undefined encodings, direct microcode continuations, and out-of-range operand forms. This covers a selected set of interesting behaviors rather than every unused encoding.

**1,262 tests in 38 files**, MOO 1.2 / collection 1.0. See [INDEX.md](INDEX.md) for per-file descriptions and [index.csv](index.csv) for individual test entries, including the timed probes.

| Directory | Files | Tests | Captured cycles | Gzip bytes |
| --- | ---: | ---: | ---: | ---: |
| [core](core/) | 32 | 1,241 | 54,628 | 1,013,143 |
| [long](long/) | 5 | 5 | 4,390,929 | 6,096,835 |
| [tin](tin/) | 1 | 16 | 1,268 | 3,342 |

`core` holds the short captures, including setup/consumer sequences. `long` keeps the five million- or 65K-cycle captures separate so you can skip them during quick runs. The `IMUL`-to-`0F21` and inactive-input `F1` probes live in `core`; timed `F1`/`REP` probes live in `tin`.

## Executing the tests

Load registers, RAM and the prefetch queue from `INIT` once, then run the entire `BYTS` sequence. `NAME` separates setup and target instructions with semicolons; skipping the setup instructions skips the internal state the target depends on. Some undefined forms consume immediate bytes after sliding through a decoder gap, and those bytes are included in `BYTS`.

Final registers and RAM are sparse—anything missing from `FINA` keeps its `INIT` value. Apply each test's `FLAGS` `RMSK`, including to the stacked `FLAGS` word when an `EXCP` chunk is present. `core` and `long` run with `TF`, `INTR` and `NMI` inactive. Most tests compare all 16 `FLAGS` bits; `core/0F21.MOO.gz` tests 2–9 mask undefined arithmetic flags, while its first two decimal-setup tests compare all bits. The `tin` file requires replaying the recorded pin schedule.

Compare control and queue activity, `address`/`BHE` on `ALE`, and valid data lanes at the sampling phase. Floating bus residue is kept in the trace but doesn't need to match. No wait states are inserted.

## Explicit OPR preparation

Four memory forms depend on the internal `OPR` latch holding `F002h`. Rather than relying on whatever the register loader left in `OPR`, these tests prepend `PUSHF`, which explicitly writes `INIT`'s `FLAGS=F002h` into `OPR` (and onto the stack):

| File | Sequence | Captured clocks |
| --- | --- | ---: |
| [core/0F31.MOO.gz](core/0F31.MOO.gz) | `PUSHF; 0F 31 07` | 309 |
| [long/0F33.MOO.gz](long/0F33.MOO.gz) | `PUSHF; 0F 33 07` | 65,558 |
| [core/0F39.MOO.gz](core/0F39.MOO.gz) | `PUSHF; 0F 39 07 08` | 300 |
| [core/0F3B.MOO.gz](core/0F3B.MOO.gz) | `PUSHF; 0F 3B 07 08` | 63 |

`PUSH 0000h` / `PUSH FFFFh` controls confirmed the target behavior doesn't change once `PUSHF` reloads `OPR`. Only the setup stack write, `IP` and timing are added. `0F39` still writes `FFFFh` to `ES:0300h`.

The standalone register form `0F 31 C1` is [core/0F31.MOO.gz](core/0F31.MOO.gz), test 1; the `PUSHF` pair is [core/0F31.MOO.gz](core/0F31.MOO.gz), test 0.

`core`, `long` and `tin` each have their own reports, and the root index covers all three. Generation scripts, raw captures and replay logs are kept outside this repository.

## Expanded 8F register-form successor matrix

[core/8F.MOO.gz](core/8F.MOO.gz) contains **1,063 tests**: 1,042 register-form cases and 21 reserved-selector memory-form cases.

The matrix crosses all 64 ModR/M bytes `C0h`–`FFh` with empty/prefetched queues, even/odd code addresses, and four tails: four `NOP`s; `POP BX` plus two `NOP`s; `MOV AX,[SI]` and `MOV [DI],AX` plus two `NOP`s; or `PUSH AX` and `POP DX` plus two `NOP`s. Each sequence begins with `MOV DX,[BX]` to set up internal address state. Registers, segments, operand data, alignment and stack boundaries vary, with `TF`, `INTR`, `NMI` and `TEST` inactive. Run the entire sequence—don't stop when `8F` retires.

On some odd-stack cases, a sequential `CS` prefetch is tagged as `MEMR` and shifts the address of the split stack read. Those raw bus/status samples are preserved in the trace. Captures ran with `raw_capture = true`, `capture_cycle_limit = 4000`, and `nec_memr_prefetch = true` on updated `SHIELD_8088_V1` firmware (that flag only affects queue/readout accounting and is safe here because these sequences have no `CS`-relative data operands).

Capture lengths run from 28 to 64 clocks. Twelve empty-queue odd-stack `pushpop` cases didn't finish within 4,000 clocks and are omitted, though every ModR/M byte `C0h`–`FFh` is still covered by the remaining tests.

As a concrete example of a following-instruction side effect, check [core/8F.MOO.gz](core/8F.MOO.gz), test 59 (`pop-matrix-c0-memory-q0-odd0`): after `8F C0`, the following `MOV AX,[SI]` ends up with `AX=3291h`—the word read from the native stack—even though `DS:SI` holds `8903h` and its bus read also appears in the trace. The `MOV [DI],AX` after it writes `3291h`.
