# NEC V30 V1 K-selection and CWD regressions

Directed hardware tests for interactions between decimal adjustment, bit-mask generation and `CWD`, exercising all 16 native microcode `K`-read sites. These are valid native V30 instructions executed consecutively, without resetting the CPU between instructions.

The collection contains **188 tests in 24 MOO files**: 180 pairs and eight three-instruction sequences. The format is **MOO 1.2**, CPU **V30**, collection **1.0**. Every file is individually gzip-compressed. [INDEX.md](INDEX.md) describes every file; [index.csv](index.csv) lists each test, its fixture, SHA-1 hash and capture length. [index.json](index.json) provides file descriptions and compressed-file hashes.

The captures total **3,711 cycles** and **80,752 compressed MOO bytes** (78.9 KiB). There are **116 negative-CWD cases** and **72 nonnegative-CWD cases**.

## The regression

The reported emulator bug retained a previous decimal-adjustment value in its internal `k` variable. On the negative path of `CWD`, its `readK()` fallback returned that stale value instead of `FFFFh`. A single-instruction `CWD` test, started after a reset that initializes `k` to `FFFFh`, cannot distinguish these implementations.

The smallest reproducer uses AX from INIT, so no MOV is needed:

```text
INIT: AX = 809Ah, AF = 0, CF = 0

DAA             ; AX = 8000h
CWD             ; DX = FFFFh
```

The affected emulator produced DX=`0066h`. The physical V30 produces DX=`FFFFh`. The suite includes this case, decimal cases with zero adjustment, positive-CWD controls, and transitions between decimal and bit-mask operations.

These tests check the externally visible `DX` result rather than requiring a specific internal `K` register implementation.

## Coverage

| Family                        | Tests | Purpose                                                                                                              |
| ----------------------------- | ----: | -------------------------------------------------------------------------------------------------------------------- |
| DAA/DAS; CWD                  |    48 | No, low, high and combined adjustment; AF/CF inputs; NEC decimal threshold boundaries; positive/negative CWD inputs. |
| AAA/AAS; CWD                  |    24 | Adjustment/no adjustment, incoming AF/CF, and AH crossing the signed boundary in both directions.                    |
| ADD4S/SUB4S/CMP4S; CWD        |    36 | Valid packed-decimal inputs, low/high correction, carry/borrow, and two-byte chains. CL is 2 or 4.                   |
| TEST1/CLR1/SET1/NOT1; CWD     |    68 | CL/immediate and byte/word forms, endpoint and wrapping bit indices, and every one of the 16 bit-mask outputs.       |
| NOP; CWD                      |     4 | AX=`0000h`, `7FFFh`, `8000h`, `FFFFh` controls.                                                                      |
| Three-instruction transitions |     8 | DAA/NOP, decimal/bit-mask transitions, DAA/DAS and AAA/AAS transitions, all followed by CWD.                         |

The test inputs are evenly split across the four combinations of even/odd initial IP and empty/populated initial queue: 47 cases each. This balances the collection; it is not a complete cross-product for every individual arithmetic input. Initial TF and IF are clear, and INTR/NMI remain inactive.

The sequences exercise all **16 native-instruction K-read locations** in the [V30 microcode disassembly](https://github.com/dbalsom/x86_microcode/blob/1ced423082b10611452aac6c81d9b75ebe0486a6/v20/v30_disassembly.txt):

| ROM word(s)                | K consumer          |
| -------------------------- | ------------------- |
| `011`, `015`, `019`, `021` | DAA, DAS, AAA, AAS  |
| `066`                      | Negative CWD        |
| `2A9`, `2AD`               | TEST1 CL/immediate  |
| `2B1`, `2B5`               | SET1 CL/immediate   |
| `2B9`, `2BD`               | CLR1 CL/immediate   |
| `2C1`, `2C5`               | NOT1 CL/immediate   |
| `2D2`, `2E2`, `2E6`        | ADD4S, SUB4S, CMP4S |

The capture doesn't expose the internal ROM address or `K` value, so site coverage is inferred from the executed instructions and inputs. Positive `CWD` cases skip the `K` read at `066`. Two other ROM `K` reads are outside this suite: reset at `1D2` and 8080-mode `DAA` at `39D`.

## Executing the tests

Initialize registers, RAM and the queue from `INIT` once. Execute the **entire BYTS sequence**, then compare against `FINA`. `NAME` separates instructions with semicolons; an instruction-stepped emulator should execute all two or three instructions with no intermediate reset or register reload. Do not stop after the first opcode named by the file.

Final registers and RAM can be sparse; absent entries inherit `INIT` values. Compare every bit of `DX`. All cases finish with `DX = FFFFh` when the final `AX` is negative, or `0000h` otherwise.

If not emulating undefined flags, apply each test's `FINA`/`RMSK` to `FLAGS`. The masks compose flag effects across the sequence: a flag made undefined stays excluded across flag-preserving instructions, and becomes comparable again if a later instruction defines it. The masks use the `marty_isadb` flag definitions. These masks do not hide the `CWD` regression, which changes `DX`.

Cycle-aware consumers should additionally reproduce the saved prefetch state and compare valid bus observations. Idle bus residue is not a stable address/data comparison. Captures include the full sequence through its queue-based termination boundary; ordinary following fetch padding is `NOP`-filled.
