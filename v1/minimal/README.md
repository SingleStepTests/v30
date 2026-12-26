# NEC V30 V1 minimal regression suite

[Version guide](../README.md) | [Archive manifest](../manifest.csv) | [Revocation list](../revocation_list.txt)

A compact subset of the V1 core, `TIN`, `WAIT`, BCD and supplemental collections. The minimal suite is designed to be small enough to check into an emulator repo or run in CI jobs.

| Profile                                                 | Files |  Tests |    Cycles | Report                                                                                              |
| ------------------------------------------------------- | ----: | -----: | --------: | --------------------------------------------------------------------------------------------------- |
| [core](core/)                                           |   349 | 10,263 |   484,638 | [HTML](core/moo_report.html) / [CSV](core/moo_report.csv)                                           |
| [tin_cycle](tin_cycle/)                                 |   350 | 16,666 | 1,405,605 | [HTML](tin_cycle/moo_report.html) / [CSV](tin_cycle/moo_report.csv)                                 |
| [tin_instruction](tin_instruction/)                     |   349 | 13,899 |   947,696 | [HTML](tin_instruction/moo_report.html) / [CSV](tin_instruction/moo_report.csv)                     |
| [tin_rep_prefix](tin_rep_prefix/)                       |    10 |  4,990 |   386,144 | [HTML](tin_rep_prefix/moo_report.html) / [CSV](tin_rep_prefix/moo_report.csv)                       |
| [wait](wait/)                                           |     1 |     74 |     4,227 | [HTML](wait/moo_report.html) / [CSV](wait/moo_report.csv)                                           |
| [supplemental/large_counts](supplemental/large_counts/) |    33 |    156 |    43,644 | [HTML](supplemental/large_counts/moo_report.html) / [CSV](supplemental/large_counts/moo_report.csv) |
| [supplemental/sequences](supplemental/sequences/)       |    41 |    743 |    14,680 | [HTML](supplemental/sequences/moo_report.html) / [CSV](supplemental/sequences/moo_report.csv)       |
| [supplemental/k_selection](supplemental/k_selection/)   |    24 |    188 |     3,711 | [HTML](supplemental/k_selection/moo_report.html) / [CSV](supplemental/k_selection/moo_report.csv)   |
| [supplemental/ea](supplemental/ea/)                     |     5 |     96 |     2,151 | [HTML](supplemental/ea/moo_report.html) / [CSV](supplemental/ea/moo_report.csv)                     |
| [supplemental/hlt](supplemental/hlt/)                   |     1 |      6 |       393 | [HTML](supplemental/hlt/moo_report.html) / [CSV](supplemental/hlt/moo_report.csv)                   |
| [supplemental/tin](supplemental/tin/)                   |    11 |    422 |    32,476 | [HTML](supplemental/tin/moo_report.html) / [CSV](supplemental/tin/moo_report.csv)                   |
| [supplemental/handler](supplemental/handler/)           |     1 |      4 |       425 | [HTML](supplemental/handler/moo_report.html) / [CSV](supplemental/handler/moo_report.csv)           |

## Coverage

This subset covers all **1,600 defined flag outputs** in the NEC ISA table (both values for variable flags, and the fixed value for constant flags), along with initial flags, transitions, observed undefined values, masks, addressing modes, register aliases, prefixes, queue/alignment combinations, execution and memory wrapping, arithmetic boundaries, divide exceptions, NEC bit/BCD/bit-field instructions, and `TIN` event/return behavior.

Large-count shift/rotate and `ENTER` cases live in `supplemental/large_counts` (`core` covers `ENTER` levels 0–31; `large_counts` adds 31, 32, 63, 64, 127, 128 and 255 in both queue states and alignments). Every minimal test comes from the corresponding directory in `v1/full`.

It also keeps early-`NMI` offsets and return `IP`s, interrupted `WAIT` prefixes and frames, `TF` sources for paired `HLT`, the `REP` prefix / `CX=0/1` / `DF` / input / queue matrix, all 188 `K`-state BCD regressions, and every high byte of `ADD`'s result before `DAS`. `POPF` tests cover both popped `MD` values across all `TF`/`IF` combinations, with native mode remaining set afterward.

Each profile directory includes an index and HTML/CSV report.

## Replay

Follow the [main replay instructions](../../README.md#using-the-tests), including sparse `FINA`, initial queue state and `FLAGS` masks (apply the mask to the stacked `FLAGS` word on exceptions too).

  - `core`, `supplemental/k_selection`, `supplemental/large_counts`, `supplemental/sequences`: no external interrupt inputs or initial `TF`. `K`-selection and `ADD`/`DAS` sequences need to run straight through without resetting internal state between instructions.
  - [`supplemental/ea`](../full/supplemental/ea/README.md): all 96 effective-address timing sequences. Run each with its recorded initial queue and no external events.
  - [`supplemental/hlt`](../full/supplemental/hlt/README.md): all six `HLT` wake-up cases. Start with an empty queue and drive `INTR` per clock through interrupt entry.
  - `tin_cycle`: drive `INTR`/`NMI` on their captured clocks (includes early-`NMI` and paired `HLT` cases; some pairs trap before reaching `HLT`).
  - `tin_instruction`: assert selected inputs before instruction entry.
  - `tin_rep_prefix`: replay the captured interrupt timing and NEC prefix-class restart behavior (`CX=0/1` cases may complete instead of restarting).
  - `wait`: drive `TEST`/`POLL` (bit 6), `INTR` and `NMI` per clock along with initial `TF`, covering both ordinary wait waveforms and interrupt/trap cases.

Because this is a filtered subset, generation frequencies and the original `TIN` counter/index layout are not preserved. `TIN` tests may include padding and nested interrupt entry, so reaching `FINA` can take multiple instructions.
