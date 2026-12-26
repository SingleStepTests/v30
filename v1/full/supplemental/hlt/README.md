# NEC V30 HLT wake-up timing

These six [hardware captures](F4.MOO.gz) compare how quickly the V30 resumes
prefetching when INTR arrives during a code fetch. The processor executes a
single `F4` (HLT) from an empty queue with IF set and TF clear. All six cases
were captured on a physical NEC V30 with ArduinoX86 and independently replayed
from the saved MOO 1.2 archive.

[Case index](index.csv) | [Clock data](timings.csv) | [File hash](index.json) | [HTML report](moo_report.html) | [CSV report](moo_report.csv)

## What changes with alignment?

At `1000:0101`, the first fetch supplies just `F4` on the high byte lane.
At `1000:0100`, it supplies `F4 90`. Both runs start a word fetch at physical
address `10102h` on clock 4 and report `F4` on QS on clock 5. That word
supplies two more `90` bytes. Counting the bytes fetched past HLT gives two
at odd IP and three at even IP.

The table gives **zero-based clocks** from the first CODE T1. The CODE column
shows the next fetch at `10104h` before the first INTA. A dash means the bus
did not start that cycle. HALT is the bus status announcement, distinct from
the opcode read on QS.

| Case | IP | INTR clock | HALT T1 | CODE T1 | First INTA T1 | Second INTA T1 | Clocks |
| ---: | --- | --- | ---: | ---: | ---: | ---: | ---: |
| 0 | `0101` | 5 (T2) | — | 10 | 14 | 21 | 65 |
| 3 | `0100` | 5 (T2) | — | — | 12 | 19 | 63 |
| 1 | `0101` | 6 (T3) | — | 10 | 14 | 21 | 65 |
| 4 | `0100` | 6 (T3) | — | 11 | 15 | 22 | 66 |
| 2 | `0101` | 7 (T4) | 9 | 12 | 16 | 23 | 67 |
| 5 | `0100` | 7 (T4) | 9 | 12 | 16 | 23 | 67 |

At **T2**, the odd-`IP` run fits an extra fetch before `INTA`. At **T3**, both
runs fetch, with the odd-`IP` run starting one clock earlier. At **T4**, timing
is identical. This fits a prefetcher that restarts one clock sooner when fewer
than three bytes are buffered and a queue write is pending (though these pairs
alone vary both queue occupancy and first-fetch alignment together).

## Replay

- Load INIT registers and RAM. Start with an empty queue. Initial FLAGS are
  `F202h`. Keep READY high, NMI low and INTR initially low.
- Apply the recorded INTR level after each corresponding clock. The first
  high sample is at 5, 6 or 7. Hold INTR high for the rest of the capture.
  Supply vector `20h` during interrupt acknowledgement.
- Continue through interrupt entry even if the bus announces HALT. The vector
  at physical `00080h` points to `4000:0000`. The saved return address is
  `1000:0102` for odd IP and `1000:0101` for even IP. Check the stack frame,
  the two INTA cycles and the handler fetches. Stop before consuming the
  first handler opcode.

The [paired HLT suite](../../tin_cycle/F4.MOO.gz) covers longer sequences with
a preceding instruction. These six cases isolate the single HLT.
