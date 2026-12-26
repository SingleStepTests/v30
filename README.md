# NEC V30 V1

Hardware-derived emulator tests for the **NEC V30**, produced by [Daniel Balsom](https://github.com/dbalsom) using the [ArduinoX86](https://github.com/dbalsom/arduinoX86) interface and test generator.

## Check out the interactive [NEC V30 CPU Test Explorer!](https://singlesteptests.github.io/v30/)

## Current version: 1.0

Browse the [V1 test guide](./v1/README.md), [full suite](./v1/full/), [minimal suite](./v1/minimal/) or [revocation list](./v1/revocation_list.txt).

This is the first V30 release. The tests cover the V30's **native x86 instruction set**.

The collection version is **1.0**. The binary file format is **MOO 1.2**, which includes the interrupt pin states and per-test register masks used by this release.

| Directory                                                               |     Files |         Tests | Description                                                            |
| ----------------------------------------------------------------------- | --------: | ------------: | ---------------------------------------------------------------------- |
| [v1/full/core](v1/full/core/)                                           |       349 |     1,743,883 | Main instruction tests and directed arithmetic/BCD boundaries.         |
| [v1/full/tin_cycle](v1/full/tin_cycle/)                                 |       350 |       367,071 | Cycle-timed TF/INTR/NMI, including early NMI and paired HLT.           |
| [v1/full/tin_instruction](v1/full/tin_instruction/)                     |       349 |       360,967 | TF/INTR/NMI established before instruction entry.                      |
| [v1/full/tin_rep_prefix](v1/full/tin_rep_prefix/)                       |        10 |        12,900 | Interrupted REP prefix classes, duplicates, and CX=0/1 boundaries.     |
| [v1/full/wait](v1/full/wait/)                                           |         1 |         5,896 | WAIT/POLL waveforms, interrupt entry, prefixes, and TF.                |
| **Main profiles subtotal**                                              | **1,059** | **2,490,717** |                                                                        |
| [v1/full/supplemental/large_counts](v1/full/supplemental/large_counts/) |        33 |           156 | Large-count shifts/rotates (64–255) and `ENTER` nesting (31–255).      |
| [v1/full/supplemental/sequences](v1/full/supplemental/sequences/)       |        41 |         4,580 | Multi-instruction sequences, `ADD`/`DAA`/`DAS`/`AAA`/`AAS` and `MD=0`. |
| [v1/full/supplemental/k_selection](v1/full/supplemental/k_selection/)   |        24 |           188 | Decimal adjustments and bit operations followed by `CWD` (`K` reads).  |
| [v1/full/supplemental/ea](v1/full/supplemental/ea/)                     |         5 |            96 | Effective address timing during instruction queue refills.             |
| [v1/full/supplemental/hlt](v1/full/supplemental/hlt/)                   |         1 |             6 | HLT wake-up with INTR at three phases of a code fetch.                 |
| [v1/full/supplemental/tin](v1/full/supplemental/tin/)                   |        11 |           422 | Interrupt shadows, interrupted `REP` and timed `WAIT` sequences.       |
| [v1/full/supplemental/handler](v1/full/supplemental/handler/)           |         1 |             4 | Divide error followed by `ADD4S` in the interrupt handler.             |
| **v1/full/supplemental subtotal**                                       |   **116** |     **5,452** |                                                                        |
| [v1/full/undefined/core](v1/full/undefined/core/)                       |        32 |         1,241 | Undefined encodings, setup instructions and microcode continuations.   |
| [v1/full/undefined/long](v1/full/undefined/long/)                       |         5 |             5 | Long packed BCD and bit-field captures.                                |
| [v1/full/undefined/tin](v1/full/undefined/tin/)                         |         1 |            16 | Interrupts during `REP MOVSB` with an undocumented `F1` prefix.        |
| **v1/full/undefined subtotal**                                          |    **38** |     **1,262** |                                                                        |
| **Total**                                                               | **1,213** | **2,497,431** |                                                                        |

Each directory row counts only the `.MOO.gz` files directly in that directory. The [minimal regression suite](#minimal-regression-suite) is a selection of these tests and is excluded from the total.

The [supplemental file index](v1/full/supplemental/INDEX.md) describes the instruction sequences across all seven supplemental directories. The [HLT tests](v1/full/supplemental/hlt/README.md) compare wake-up timing at odd and even IP with INTR during a code fetch. The [effective address tests](v1/full/supplemental/ea/README.md) compare operand timing at different code fetch phases. The [K-selection tests](v1/full/supplemental/k_selection/) exercise all 16 places where the native microcode reads `K`. Following a decimal adjustment or bit operation with `CWD` can expose a stale `K` value that a single-instruction test would miss.

The [undefined suite](v1/full/undefined/) has its own [guide](v1/full/undefined/README.md) and [file descriptions](v1/full/undefined/INDEX.md).

### Test indexes and reports

Each test file is individually gzip-compressed. The HTML and CSV reports cover the files directly in each directory. The [combined supplemental index](v1/full/supplemental/index.csv) covers all seven supplemental directories. The [combined undefined index](v1/full/undefined/index.csv) covers all three undefined directories.

| Suite                     | Test index                                               | Report                                                               | Report data                                                        |
| ------------------------- | -------------------------------------------------------- | -------------------------------------------------------------------- | ------------------------------------------------------------------ |
| Core                      | [index.csv.gz](v1/full/core/index.csv.gz)                | [moo_report.html](v1/full/core/moo_report.html)                      | [moo_report.csv](v1/full/core/moo_report.csv)                      |
| Cycle-timed TIN           | [index.csv](v1/full/tin_cycle/index.csv)                 | [moo_report.html](v1/full/tin_cycle/moo_report.html)                 | [moo_report.csv](v1/full/tin_cycle/moo_report.csv)                 |
| Instruction-stepped TIN   | [index.csv](v1/full/tin_instruction/index.csv)           | [moo_report.html](v1/full/tin_instruction/moo_report.html)           | [moo_report.csv](v1/full/tin_instruction/moo_report.csv)           |
| Interrupted REP prefixes  | [index.csv](v1/full/tin_rep_prefix/index.csv)            | [moo_report.html](v1/full/tin_rep_prefix/moo_report.html)            | [moo_report.csv](v1/full/tin_rep_prefix/moo_report.csv)            |
| WAIT/POLL                 | [index.csv](v1/full/wait/index.csv)                      | [moo_report.html](v1/full/wait/moo_report.html)                      | [moo_report.csv](v1/full/wait/moo_report.csv)                      |
| Supplemental large counts | [index.csv](v1/full/supplemental/large_counts/index.csv) | [moo_report.html](v1/full/supplemental/large_counts/moo_report.html) | [moo_report.csv](v1/full/supplemental/large_counts/moo_report.csv) |
| Supplemental sequences    | [index.csv](v1/full/supplemental/sequences/index.csv)    | [moo_report.html](v1/full/supplemental/sequences/moo_report.html)    | [moo_report.csv](v1/full/supplemental/sequences/moo_report.csv)    |
| Supplemental K-selection  | [index.csv](v1/full/supplemental/k_selection/index.csv)  | [moo_report.html](v1/full/supplemental/k_selection/moo_report.html)  | [moo_report.csv](v1/full/supplemental/k_selection/moo_report.csv)  |
| Supplemental EA           | [index.csv](v1/full/supplemental/ea/index.csv)           | [moo_report.html](v1/full/supplemental/ea/moo_report.html)           | [moo_report.csv](v1/full/supplemental/ea/moo_report.csv)           |
| Supplemental HLT          | [index.csv](v1/full/supplemental/hlt/index.csv)          | [moo_report.html](v1/full/supplemental/hlt/moo_report.html)          | [moo_report.csv](v1/full/supplemental/hlt/moo_report.csv)          |
| Supplemental TIN          | [index.csv](v1/full/supplemental/tin/index.csv)          | [moo_report.html](v1/full/supplemental/tin/moo_report.html)          | [moo_report.csv](v1/full/supplemental/tin/moo_report.csv)          |
| Supplemental handler      | [index.csv](v1/full/supplemental/handler/index.csv)      | [moo_report.html](v1/full/supplemental/handler/moo_report.html)      | [moo_report.csv](v1/full/supplemental/handler/moo_report.csv)      |
| Undefined core            | [index.csv](v1/full/undefined/core/index.csv)            | [moo_report.html](v1/full/undefined/core/moo_report.html)            | [moo_report.csv](v1/full/undefined/core/moo_report.csv)            |
| Undefined long            | [index.csv](v1/full/undefined/long/index.csv)            | [moo_report.html](v1/full/undefined/long/moo_report.html)            | [moo_report.csv](v1/full/undefined/long/moo_report.csv)            |
| Undefined TIN             | [index.csv](v1/full/undefined/tin/index.csv)             | [moo_report.html](v1/full/undefined/tin/moo_report.html)             | [moo_report.csv](v1/full/undefined/tin/moo_report.csv)             |

Download the HTML reports and open them in a browser. The core index is gzip-compressed because it exceeds GitHub's file size limit. All indexes include `filename`, `test_number`, `disassembly` and `hash`. Some also include initial registers, input schedules or other details specific to the test.

## About the tests

These captures were produced with an `NEC V30` CPU in *maximum mode*, using an [ArduinoX86](https://github.com/dbalsom/arduinox86) **8088 Shield V1.1**. Bus signals are provided via an `OKI M82C88` bus controller.

Each test records an execution sequence consisting of one or more instructions. The test records the initial and final registers, memory and instruction queue, together with per-clock bus activity. 

All tests assume a writable **1 MiB address space**, with physical addresses wrapping at `0xFFFFF`. 

This test suite exercises the V30's **prefetch queue**. Approximately half of eligible tests start with a populated prefetch queue.

Before filtering, the randomized core baseline contains **5,000 tests per opcode or extension**, with 158 directed arithmetic and packed-BCD boundary cases appended to relevant files. Randomized TIN baselines contain **512** tests per ordinary opcode/extension and **2,048** for selected interrupt-sensitive instructions. Directed additions and the exclusion of MOV CS change some file counts. Use the MOO header or index for the actual count.

The [interrupted-`REP` prefix subset](v1/full/tin_rep_prefix/) contains **1,290 tests per string opcode** testing the V30's restart rule: rewind by one opcode byte plus one byte per present prefix class (`LOCK`, segment override, repeat), counting repeated classes only once. The matrix covers redundant and mixed prefix values, all three-class orders, both `DF` values, both initial queue states, and separate `TF`/`INTR`/`NMI` events, plus 160 `CX=0/1` boundary cases per file (where a finished or zero-iteration string can return past the instruction instead of rewinding). The index records the exact prefix bytes, restart offset, and remaining restart bytes (empty when past `BYTS`). Captures end at interrupt entry without executing `IRET`.

`v1/full/tin_cycle/F4.MOO.gz` adds **5,000 paired `HLT` tests**, each pairing a random non-branching instruction with `; hlt` (`TF` clear; balanced across `INTR`, `NMI`, and both, with `IF` set and `CLI` excluded for `INTR`-only pairs). Half the wake edges land before or on the baseline `HALT` bus cycle, and the rest fall within the next 100 clocks—so early assertions can interrupt the first instruction or prevent `HALT` altogether. Every pair was replayed from its saved `INIT` state on hardware. It also includes **192 directed pairs** testing `TF` loaded by `POPF` or set before `POP SS`, `MOV SS,AX` or `NOP`, with `INTR`/`NMI` before and after the baseline `HALT` point.

Register randomization uses a beta distribution (α=0.65, β=0.65), favoring values near the extremes, with additional injections of boundary values and bit patterns. Memory also includes deliberately zeroed and all-ones cases. 

The [SingleStepTests](https://github.com/SingleStepTests) organization name reflects the original design intent that each test represents a *single* instruction execution. Internal state carried between instructions makes testing all CPU behavior with isolated instructions impractical. Therefore, some tests in this repository may contain multiple instructions that execute sequentially.

### Accuracy

The tests are derived directly from hardware, using CPU control hardware and software that is now quite mature. Errors in the test suites are usually caused by test generator bugs or electrical capture issues. Each test in the corpus is replayed against the CPU after generation to ensure that the test is reproducible. This eliminates many issues.

In the event that a problematic test is discovered within the test corpus, the hexadecimal string of the faulty test's `hash` key will be added to a [revocation_list.txt](v1/revocation_list.txt), one hash per line.

You are encouraged to [open an issue](https://github.com/SingleStepTests/v30/issues/new) for any suspect tests you may encounter, or if you simply have a question. Please include the filename, test index and SHA-1 hash when reporting an issue with any test.

### Native instruction coverage

Alongside the common x86 instructions, the suite includes NEC-specific bit operations, packed-decimal string instructions, bit-field operations, and the `REPC`/`REPNC` prefixes. It also includes the V30's additional instructions such as `PUSHA`, `POPA`, `BOUND`, `ENTER`, `LEAVE`, immediate-count shifts, and port string operations.

The main `v1` collection omits opcode `63h`, NEC FPO opcodes `66h`/`67h`, and `BRKEM` (`0F FF`). `WAIT` has its own standalone subset. `D8` is included as a representative ESC opcode; `D9` through `DF` are omitted. No coprocessor arithmetic or [8080-mode state](docs/8080_emulation.md) is tested.

Some undocumented encodings are included. Use the captured results and per-test masks rather than applying the behavior of an Intel 8086 or a later x86 CPU to these cases.

## Using the tests

1. Decompress the selected `.MOO.gz` file and read its tests using a MOO 1.2 reader.
2. Initialize memory, registers and `CS:IP` from `INIT`.
3. Initialize the instruction queue from `INIT/QUEU`, when present.
4. For a TIN test, reproduce its initial TF and the appropriate INTR/NMI input schedule described below. For a WAIT test, reproduce the recorded TEST/POLL input waveform.
5. Execute to the recorded end state, then compare registers and memory with `FINA`, applying its register masks. A cycle-accurate emulator can additionally compare `CYCL` and the final queue contents.

Final registers and memory may be sparse: values absent from `FINA` retain their initial values. The final queue represents its recorded end-state contents; do not infer it from the register delta.

### Prefetched tests

An empty initial queue means the instruction must be fetched from memory. A nonempty initial queue contains bytes already fetched before the capture starts.

Install those bytes in the emulated queue and advance the internal fetch pointer by their length, while keeping the architectural instruction pointer at the test's initial `CS:IP`. Use the supplied queue length rather than assuming that every prefetched test starts with six bytes; alignment affects the available initial contents.

Instruction-stepped emulators can use the initial code bytes in RAM without modeling the queue, but precise bus timing requires the recorded initial queue and prefetch state.

### Capture boundaries

The generator uses the CPU's queue-status outputs to delimit execution. Captures include the stalls and bus activity needed to reach the next instruction boundary. Their lengths therefore need not equal a manual's best-case execution timing.

TIN tests can continue through `NOP` padding and interrupt entry. Instructions that defer an event, set `TF`/`IF`, or repeat can require more than a single emulator step to reach the recorded final state. Use the complete capture and final state when validating such tests.

After the instruction under test, ordinary instruction fetches are supplied with `90h` (`NOP`). Interrupted `REP` instructions can require their original restart bytes again, so do not assume that every later fetch or final queue byte must be a `NOP`.

## WAIT/POLL tests

The [v1/full/wait](v1/full/wait/) subset contains **5,896 `WAIT` (`9Bh`) tests**: 5,000 original waveform cases and 896 directed interrupt/trap cases. NEC calls the instruction and its input pin `POLL`. The Arduino drives that input directly, without a coprocessor, and records its physical level in `CYCL` `pin_bitfield0` bit 6 (`BUSY`). High holds the processor in WAIT; a sampled low permits execution to continue.

Test 0 keeps the input low. Tests 1–7 hold it high and then release it. Tests 8–12 apply a one-clock low pulse at five adjacent positions; a later sustained low releases the processor if it misses the pulse. The rest of the original 5,000 cases vary registers, IP alignment and wrapping, initial queue contents, hold duration, pulse width, and multiple pulses.

Replay the input levels on their recorded clocks; a test can end with `TEST`/`POLL` high again after the CPU already sampled an earlier low pulse. In the original 5,000 cases, `TF` is clear, `INTR`/`NMI` stay low, and `WAIT` leaves `FLAGS`, memory and every register except `IP` untouched. The appended 896 cases add eight prefix patterns, interrupt edges across six clocks, `TF` with external inputs, and `TF`-only / masked-`INTR` controls. An interrupt can restart at `WAIT` itself, and nested entries mean `EXCP` may point to a later frame. Refetched `WAIT` bytes are preserved until interrupt-vector access.

## TIN tests

**TIN** means **T**rap, **I**nterrupt and **N**MI. The randomized baseline cycles through all eight combinations of initial `TF`, requested `INTR`, and requested `NMI` at equal frequency per file. Certain directed test additions may not preserve those frequencies. Initial `IF` is independently randomized, so the tests include both enabled and masked `INTR` cases. The interrupt-acknowledge vector supplied for `INTA` bus cycles is **`20h`**.

The MOO 1.2 `CYCL` pin bitfield records these input levels:

| `pin_bitfield0` bit | Input                   |
| ------------------- | ----------------------- |
| 4                   | INTR: 1 means asserted. |
| 5                   | NMI: 1 means asserted.  |
| 6                   | BUSY: 1 means asserted. |

`TF` comes from the register state. The remaining cycle fields describe the address/data bus, bus controls, status, T-state and queue activity; see the [MOO specification](https://github.com/dbalsom/moo/blob/main/doc/moo_format_v1.md) for their encodings.

See [Testing V30 Interrupts, NMI and the Trap Flag](docs/interrupts.md) for interrupt timing, priority and instruction restart examples.

### Cycle-accurate TIN

In [v1/full/tin_cycle](v1/full/tin_cycle/), `INTR` and `NMI` pins may be asserted on any cycle of instruction execution. This requires a cycle-stepped emulator to effectively reproduce the input levels on the recorded clock. The exact cycle on which an interrupt pin asserts has an actual effect on instruction timings.

The cycle-timed files also include **912 directed early-`NMI` tests** across 14 opcode files. Four `DS` prefixes provide a lead window for asserting `NMI` from three clocks before through two clocks after the target opcode queue read, across both `IF` values, queue states and alignments, with `NOP`/`INC` controls to tell late-edge timing apart from instruction inhibition.

### Instruction-stepped TIN

In [v1/full/tin_instruction](v1/full/tin_instruction/), `INTR` and `NMI` inputs are asserted, if applicable, **before instruction entry**. An instruction-stepped emulator should set these inputs before executing the instruction.

## Flags and Exceptions

Each test contains a **`RMSK`** chunk in the final state with a `FLAGS` comparison mask. You can ignore undefined flag values by applying the mask to both the emulator's `FLAGS` and the expected `FLAGS` before comparing:

```text
(actual_flags & mask) == (expected_flags & mask)
```

The mask is specific to the test. In particular, shift/rotate masks account for the actual `CL` or immediate count: a zero count preserves the flags, while `OF` is masked for counts greater than one. A fixed opcode-only mask cannot express all of these cases. NEC carry stays defined for nonzero shifts even when the count exceeds the operand width. Immediate `TEST1` leaves `SF`/`PF` masked while keeping `AF` clear, and `DAA`'s `OF` remains undefined.

The captured values of undefined flags remain in the test. If you wish to emulate them, see [Undefined Flags on the V30](docs/undefined_flags.md). Otherwise, use `RMSK` when comparing `FLAGS`.

An **`EXCP` chunk**, when present, identifies an exception or interrupt occurred during the instruction sequence under test. This chunk provides the physical address of the `FLAGS` word pushed onto the stack. This is particularly useful for divide exceptions: apply the undefined-`FLAGS` mask to that saved word when validating memory as well as to the register comparison. The captured return address and stack contents are authoritative for the tested V30; do not substitute another CPU generation's exception semantics.

`EXCP` is not a complete interrupt history. Nested entries can occur in TIN tests, and software `INT n` is excluded from the generator's automatic exception classification. Use the cycle trace and saved stack frames when inspecting event order.

## Prefixes and Count Limits

Random segment overrides and `F0h` `LOCK` prefixes are included. String instructions can receive `F2h`, `F3h`, `64h` (`REPNC`) or `65h` (`REPC`) prefixes. These NEC repeat prefixes are part of the native instruction set.

The generator limits the counts in randomized tests to keep captures manageable. **When replaying a test, use the full count it supplies.** The [supplemental tests](v1/full/supplemental/) deliberately include counts outside these ranges.

| Instruction family                             | Generation limits                                                              |
| ---------------------------------------------- | ------------------------------------------------------------------------------ |
| REP-prefixed memory and port string operations | Mask `CX` to seven bits (0–127). Unprefixed cases keep the full `CX`.          |
| `D2`/`D3` shifts and rotates                   | Limit `CL` to 0–63 and preserve `CH`.                                          |
| `C0`/`C1` immediate-count shifts and rotates   | Limit the immediate byte to 0–63.                                              |
| `ADD4S`, `SUB4S`, `CMP4S`                      | Limit `CL` to 1–127.                                                           |
| `ENTER`                                        | Mask the nesting byte with `1Fh` (0–31). Randomize the full 16-bit allocation. |
| `JCXZ`                                         | Set `CX` to zero in half of the generated candidates.                          |

### Shifts and rotates

The V30 uses the full eight-bit shift or rotate count. As in the V20 suite, the randomized tests go up to 63 so they'll catch an emulator that masks the count to five bits. The [128 supplemental tests](v1/full/supplemental/INDEX.md) cover counts of 64, 127, 128 and 255 for every opcode extension, both operand sizes and both immediate and `CL` counts.

### ENTER nesting levels

The V30 uses all eight bits of the `ENTER` nesting level. Masking it to five bits gives you the wrong stack frame and final `SP` for levels above 31. The [28 supplemental tests](v1/full/supplemental/large_counts/C8.MOO.gz) cover levels 31, 32, 63, 64, 127, 128 and 255.

### Long BEXT captures

Some `BEXT` tests run for thousands of clocks even though the length operand is only four bits wide. The reason is [operand overlap](docs/bext.md). The [V30 microcode](https://github.com/dbalsom/x86_microcode/blob/main/v20/v30_disassembly.txt#L763-L790) uses `AX` as a temporary, updates the position register, then reads `AX` into the loop counter.

For example, in `BEXT AH,0Eh`, updating `AH` changes `AX` from `0001h` to `0F01h`. That gives us a loop count of 3,841, regardless of `CL`. Core captures using `AH` take up to 3,901 clocks. Those using `AL` take 44–66 clocks.

NEC's description of `EXT` doesn't explicitly exclude `AL` or `AH` as position registers. Both forms remain in [`0F33.MOO.gz`](v1/full/core/0F33.MOO.gz) and [`0F3B.MOO.gz`](v1/full/core/0F3B.MOO.gz) as distinct operands of the same instruction.

## Instruction and Operand Notes

The notes below describe the main `v1` collection. For undefined forms, see the [undefined suite guide](v1/full/undefined/README.md).

A suffix such as `.3` in `FF.3.MOO.gz` means the ModR/M `reg` field is 3. The `mod` and `r/m` fields still select the operand.

| Opcode(s)                          | Instruction and operand notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `4C`                               | Some `DEC SP` tests start with `SP = 1` so that decrementing it sets the zero flag.                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `62`                               | `BOUND` with a second register operand is invalid. The V30 will hang if given this form, so only memory operands are provided here.                                                                                                                                                                                                                                                                                                                                                                                                                |
| `63`                               | On the V30 this is an undefined instruction that does nothing, but spends some time doing it. It is omitted from the main suite; measured V30 register/memory forms are now in [v1/full/undefined](v1/full/undefined/).                                                                                                                                                                                                                                                                                                                            |
| `6C`–`6F`                          | `REPC`/`REPNC` prefixes on `INS` and `OUTS` act as regular `REP` prefixes. They repeat until `CX` reaches zero regardless of the carry flag, unless interrupted.                                                                                                                                                                                                                                                                                                                                                                                   |
| `6C`, `6D`, `E4`, `E5`, `EC`, `ED` | All reads of I/O port addresses should return `0xFF` for a byte or `0xFFFF` for a word and incur no wait states.                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `8C`, `8E`                         | These instructions are only defined for a ModR/M `reg` value of 0–3. However, only the low two bits are checked, so the reserved values alias the low four selectors. Values 4–7 select `ES`, `CS`, `SS` and `DS` respectively, just as 0–3 do.                                                                                                                                                                                                                                                                                                    |
| `8D`, `C4`, `C5`                   | `reg, reg` forms of `LEA`, `LES` and `LDS` are undefined. On a real CPU they may leak the value of the last calculated effective address. The last calculated EA is unknown in a single-instruction context, so these forms are omitted. To test them you could pair them with an initializing `LEA` instruction.                                                                                                                                                                                                                                  |
| `8E`                               | The defined suites exclude `8E /1` and `8E /5` because both load `CS`. The [undefined suite](v1/full/undefined/core/8E.MOO.gz) retains a `/5` example. The V30 loads `CS` without flushing the prefetch queue, so bytes fetched from the old code segment can still execute.                                                                                                                                                                                                                                                                       |
| `8F.0`                             | NEC documents `8F /0` as `POP mem16`; register POP uses `58` through `5F`. The main suite contains memory destinations only. Register forms (`mod=3`) and reserved selectors are covered separately in [v1/full/undefined/core/8F.MOO.gz](v1/full/undefined/core/8F.MOO.gz), including effects on following instructions.                                                                                                                                                                                                                          |
| `9B`                               | The standalone [v1/full/wait](v1/full/wait/) subset tests WAIT/POLL with the Arduino driving TEST/POLL, including detected and missed low pulses.                                                                                                                                                                                                                                                                                                                                                                                                  |
| `9D`                               | `POPF` stack words include both `MD` (bit 15) values, and `MD` stays set in native mode even when bit 15 is zero. Supplemental `IRET` tests also pop `MD=0` with the same result.                                                                                                                                                                                                                                                                                                                                                                  |
| `9D`, `CF`, `FB`                   | The TIN tests show when the CPU takes a trap or interrupt after `POPF` or `IRET` loads `FLAGS`, or after `STI` sets `IF`.                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `A4`–`A7`, `AA`–`AF`, `6C`–`6F`    | When a repeat prefix is present, `CX` is masked to 7 bits. This provides a reasonable test length, as the full 65535 value in `CX` with a `REP` prefix could result in over one million cycles. Unprefixed instructions keep the full randomized `CX`.                                                                                                                                                                                                                                                                                             |
| `A6`, `A7`                         | `CMPS` reverses the order in which it accesses its operands when prefixed with a `REPE`/`REPNE` prefix, due to separate microcode routines for prefixed and unprefixed string instructions. Plain `CMPS` reads `DS:SI` (or the segment override) first. With `REPE`, `REPNE`, `REPC` or `REPNC` it reads `ES:DI` first. The subtraction is still source minus destination. I mention this here in the hope it will help you avoid the lengthy confusion it caused me.                                                                              |
| `C0`, `C1`, `D2`, `D3`             | The V30 implements several 186 instructions, but it does not mask the shift count. A shift of up to 255 is therefore possible, similar to the 8088. In the test set, the immediate count (`C0`/`C1`) or `CL` (`D2`/`D3`) is masked to 6 bits. This shortens the possible test length, while still catching the case where the count is improperly masked to 5 bits. For shifts and rotates, a count of 0 preserves the flags. The overflow flag is defined for a count of 1 and undefined for larger counts. Each test's `RMSK` accounts for this. |
| `C6`, `C7`                         | Although the ModR/M `reg != 0` forms of these instructions are officially undefined, this field is ignored. Therefore, the test set contains random values for `reg`. All eight values appear in one file per opcode.                                                                                                                                                                                                                                                                                                                              |
| `C8`                               | The 80286 uses the low five bits of the `ENTER` nesting level. The V30 uses [all eight bits](#enter-nesting-levels).                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `D8`                               | `D8` is included so you can check the bus cycles for an `ESC` instruction with no coprocessor attached.                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `F0`                               | A `LOCK` prefix is randomly prepended to some instructions.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `F4`                               | The cycle-timed TIN tests include 5,000 pairs with `HLT` as the second instruction. An early `INTR` or `NMI` can interrupt the first instruction or prevent the `HALT` bus cycle. `TF` is clear. Tests using `INTR` alone start with `IF` set and exclude `CLI`.                                                                                                                                                                                                                                                                                   |
| `F6.6`, `F6.7`, `F7.6`, `F7.7`     | These instructions can generate division exceptions on overflow or division by 0. The V30 generates a Type-0 interrupt. The address pushed to the stack is the address of the *next* instruction after `DIV` or `IDIV`. In the core tests the cycle trace continues through the first fetch from the handler. You can find the handler's offset and segment in the IVT entry at physical addresses 0–3 in each test's initial RAM. The `EXCP` chunk tells you where `FLAGS` was pushed so you can apply the test's `RMSK` to the saved word.       |
| `F6.5`, `F7.5`, `F6.7`, `F7.7`     | On the V30, the `REP` prefix has no effect on `IMUL` or `IDIV`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `FE`                               | Only `FE.0` (`INC`) and `FE.1` (`DEC`) are included. `FE.2`–`FE.7` are invalid instructions, but on the V30 they attempt to execute their `FF` counterpart microcode with the width bit set to 0. `FE.3` and `FE.5` register forms cause the V30 to hang.                                                                                                                                                                                                                                                                                          |
| `FF`                               | Extensions `/0` through `/6` are included. `FF.3` and `FF.5` register forms are invalid. They cause the V30 to hang and are excluded. The far indirect `CALL` and `JMP` tests use a pointer in memory.                                                                                                                                                                                                                                                                                                                                             |

When the V20/V30 hangs due to an illegal instruction, there is no `HALT` bus state indicated. See the [V20 per-instruction notes](https://github.com/SingleStepTests/v20#per-instruction-notes).

### NEC extended opcodes

The two opcode bytes appear together in the filename. For example, `0F19.MOO.gz` contains opcode `0F 19`.

| Opcode(s)                      | Instruction and operand notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0F20`, `0F22`, `0F26`         | Providing a length of 0 or 255 to the string BCD instructions on the V30 causes the internal loop counter to underflow and the instructions to execute 65,535 iterations for over a million cycles. The `ADD4S`, `SUB4S` and `CMP4S` tests here use lengths of 1–127 in `CL`. The test data is random, meaning the strings provided to these instructions are almost always invalid BCD. Their behavior is deterministic regardless. If you add/subtract them as normal, carrying or borrowing between bytes, and apply `DAA`/`DAS` to each byte, they should validate. |
| `0F31`, `0F33`, `0F39`, `0F3B` | These instructions (`BINS` and `BEXT` in the index) are only valid with a ModR/M register operand (`mod == 0b11`). Providing a memory operand will cause them to run for over 130,000 cycles on the V30. These invalid forms are omitted.                                                                                                                                                                                                                                                                                                                               |
| `0F33`, `0F3B`                 | The V20 corpus omits AL/AH first operands; both V30 `BEXT` files retain them. Operand overlap changes the result and can produce long AH captures. See [Handling V30 BEXT operand overlap](docs/bext.md) for the explanation and a Python implementation.                                                                                                                                                                                                                                                                                                               |

## Test File Formats and Tools

[MOO](https://github.com/dbalsom/moo) provides Rust, C/C++ and Python readers and associated tools. This repository distributes binary `MOO` files only. If you prefer the traditional SingleStepTest JSON format, a [JSON converter](https://github.com/dbalsom/moo/blob/main/python/moo2json.py) is provided.

Each test has a zero-based index within its file and a SHA-1 identity in its `HASH` chunk. The CSV indexes let you locate a test by disassembly, index or hash.

## Instruction Table

[v30.csv](v30.csv) is a snapshot of the shared NEC V20/V30 native ISA table used by [marty_isadb](https://github.com/dbalsom/marty_dasm/tree/main/crates/marty_isadb). It describes opcode extensions, prefixes, operand-form restrictions, undocumented encodings and flag behavior.

Flag strings use **ODISZAPC** order: overflow, direction, interrupt, sign, zero, auxiliary carry, parity and carry. `f_tested`, `f_mod`, `f_def` and `f_undef` describe tested, modified, defined and undefined flags. In `f_values`, uppercase denotes a flag set to one and lowercase a flag cleared to zero. The `f_source` column records the table's NEC manual references.

Use each test's `RMSK` for comparisons, including count-dependent cases. The external metadata below is provided as an opcode reference; it is not required to interpret a test's FLAGS mask.

## Legacy Opcode Metadata

Older test suites required use of external metadata for undefined instruction identification and undefined flag masking. These external metadata files are no longer required, but are provided in case they are still useful.

[metadata.json](metadata.json) and [metadata.toml](metadata.toml) contain equivalent V30 instruction metadata.

- `status` describes the encoding, such as `normal`, `prefix`, `extension`, `fpu`, `undocumented`, or `undefined`.
- `arch` identifies the instruction-set generation: `86`, `186`, or `v30`.
- `flags` uses lowercase **odiszapc** letters to identify undefined flags, matching the CSV's `f_undef` column. A dot means that flag is not excluded.
- `flags-mask` is the 16-bit comparison mask: `0xFFFF` with the undefined flag bits cleared. An omitted mask means `0xFFFF`.
- `reg` describes ModR/M opcode extensions. These entries describe encodings, not the list of distributed files: C6/C7 combine their extensions in one file each, and some undefined forms are omitted from the corpus.

The CSV's `f_values` column separately describes fixed set/cleared results; the legacy metadata's `flags` field does not encode those values. Static metadata also cannot describe every count-dependent flag result, so each test's provided `RMSK` remains authoritative.

## Related x86 Test Suites

- [NEC V20](https://github.com/SingleStepTests/v20)
- [Intel 8088](https://github.com/SingleStepTests/8088)
- [Intel 8086](https://github.com/SingleStepTests/8086)

## Minimal regression suite

[v1/minimal](v1/minimal/) contains **47,507 tests** selected from the full V1, BCD and supplemental suites. It hits all 1,600 defined flag outputs in the NEC ISA table along with the documented behavioral edge cases, and every test comes directly from a full-suite file. See its README for counts, reports and replay details.

## License

These tests and documentation are distributed under the [MIT license](LICENSE).

