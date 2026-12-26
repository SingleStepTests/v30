# V30 interrupted REP prefixes

Directed V30 tests for restarting an interrupted REP string instruction. This subset uses **MOO 1.2** and contains **12,900 tests in 10 files**, with 1,130 interrupted repeats and 160 zero- or one-iteration cases per opcode. All cases were captured on a physical NEC V30 and independently replayed from their serialized INIT states.

The captures contain **1,045,684 cycles** and occupy **1,316,762 compressed MOO bytes** (1.26 MiB). Browse the [HTML report](moo_report.html), [CSV report](moo_report.csv) or [test index](index.csv).

## Restart rule

The V30 counts **prefix classes**, rather than prefix bytes, when calculating the return IP for an interrupted string instruction:

| Class | Prefixes exercised |
| --- | --- |
| LOCK | `F0` |
| Segment override | `26`, `2E`, `36`, `3E` |
| Repeat | `F2`, `F3`, `64` (REPNC), `65` (REPC) |

Each present class contributes one, regardless of how many prefixes of that class occur or whether their byte values differ. Including the string opcode, the rewind is:

```text
return_IP := IP_after_opcode - (1 + number_of_present_prefix_classes)
```

Arithmetic wraps at 16 bits. All tests use ordinary even/odd `IP` addresses (no `IP`-wrap cases).

The result is a byte address into the original instruction, not a reconstructed list of effective prefixes. Depending on the ordering, duplicate prefixes can therefore cause another class to be lost on resumption. Confirmed MOVSB examples:

| Original bytes | Classes | Restart offset from INIT IP | Bytes at the restart address |
| --- | ---: | ---: | --- |
| `F3 F3 F3 F3 A4` | 1 | +3 | `F3 A4` |
| `26 36 F3 A4` | 2 | +1 | `36 F3 A4` |
| `F0 F0 3E 3E F3 F3 A4` | 3 | +3 | `3E F3 F3 A4` |
| `F0 3E F3 F0 3E F3 A4` | 3 | +3 | `F0 3E F3 A4` |

In contrast, the 8086 interrupted-REP path rewinds two bytes, accounting for only one prefix and the opcode. The [V30 microcode](https://github.com/dbalsom/x86_microcode/blob/1ced423082b10611452aac6c81d9b75ebe0486a6/v20/v30_disassembly.txt) reads `PFXCNT` at ROM word `221h`, then adjusts PC and flushes the queue at `222h`-`223h`.

## Interrupted repeats

Files cover MOVSB/MOVSW (`A4`/`A5`), CMPSB/CMPSW (`A6`/`A7`), STOSB/STOSW (`AA`/`AB`), LODSB/LODSW (`AC`/`AD`) and SCASB/SCASW (`AE`/`AF`). Port string instructions are outside this subset.

The 11,300 interrupted repeats use the same **113 prefix sequences** per opcode, covering the following combinations.

- Single repeat prefixes and repeated copies, including four prefixes from one class.
- All ordered pairs of different repeat prefixes, including REPC and REPNC.
- LOCK/repeat and segment/repeat combinations in both orders, with duplicates adjacent or interleaved.
- All six orders of the three classes, doubling each class separately and all three together.
- All ordered pairs of different segment overrides, plus every segment override with LOCK and REP.

Each sequence runs with both DF values and five event/queue settings:

| Event | Initial queue | Cases per opcode |
| --- | --- | ---: |
| Trap (initial TF=1) | Empty | 226 |
| INTR | Empty | 226 |
| INTR | Prefetched | 226 |
| NMI | Empty | 226 |
| NMI | Prefetched | 226 |

`IP` parity alternates across the settings and prefix sequences so every sequence runs at both alignments. Prefetch is disabled for `TF` captures. `INTR` cases start with `IF` set; the rest start with `IF` clear. `INTR` supplies vector `20h`, while trap and `NMI` use vectors 1 and 2.

`INTR`/`NMI` rise on the clock that consumes the string opcode (**after all prefixes have been consumed**) and stay asserted for the rest of the capture. `TF` is set in `INIT`. Each test enables only one event source at a time.

These cases start with CX=8. Registers, flags and operand memory are chosen to keep the effective repeat condition true until interruption. Every capture must stop between iterations (`0 < final CX < 8`), enter the expected interrupt, and push the expected return CS:IP. The EXCP FLAGS address is checked against the actual stack frame.

## Zero or one iteration

Each file ends with 160 additional tests (1130–1289). Half start with CX=0 and skip the string operation. The other half start with CX=1 and complete one iteration. All 1,600 captures save the address immediately after the opcode, so the restart bytes column is empty. See the [MOVSB examples in the interrupt guide](../../../docs/interrupts.md#interrupted-rep-prefixed-string-instructions).

## Using the tests

Use the complete BYTS prefix sequence from the MOO file. The NAME disassembly can collapse redundant prefixes; it is not a substitute for BYTS. [index.csv](index.csv) includes the full bytes, prefix classes, restart offset, restart bytes, interrupt vector and cycle count alongside the usual filename, test number, disassembly and SHA-1.

Initialize registers, RAM and the queue from INIT, and reproduce the recorded input timing from CYCL. These are cycle-timed TIN tests, not the instruction-stepped TIN profile. A consumer must permit interrupt entry between REP iterations.

Captures end at interrupt-handler entry, matching the 8086 REP-prefix collection. **No IRET or resumed string execution is included.** Compare the saved return IP on the stack, remaining CX, string state, memory and final handler state. The restart bytes in the index show which instruction bytes remain at the saved address.

Apply FINA/RMSK to FLAGS, including the stacked FLAGS word identified by EXCP. Absent final register/RAM entries inherit INIT values. For cycle comparison, use the initial queue and meaningful bus observations; idle bus residue is not a stable address/data comparison.

Every test was replayed against its saved hardware capture (interrupt timing, registers, RAM, queue activity and cycle count). Generation tools and logs are kept outside this repository.
