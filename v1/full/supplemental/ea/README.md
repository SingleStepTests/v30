# NEC V30 effective address timing

These **96 hardware captures** test when the V30 starts a memory transfer as the instruction queue refills. Each sequence ends with a memory form of `MOV` or `ADD`. Run the setup instructions and the memory operation together. Resetting the CPU between them loses the timing under test.

The five MOO 1.2 files contain 2,151 recorded clocks. All 96 sequences passed a separate replay on the same physical V30 using ArduinoX86. The full and minimal collections contain identical copies.

[File guide](INDEX.md) | [Case index](index.csv) | [Bus timings](timings.csv) | [File hashes](index.json) | [HTML report](moo_report.html) | [CSV report](moo_report.csv)

## Reading a capture

Case numbers and clocks start at zero within each file and test, respectively. In [timings.csv](timings.csv), `modrm_qs` is the clock where the queue status pins report the ModR/M byte. The transfer columns record T1, when ALE identifies a new bus address. For example, `R@30200h(16)` means a read at physical address 30200h starting on clock 16.

The file name and META opcode identify the final instruction. BYTS contains the entire sequence. The setup instructions vary the phase of the preceding fetch. The 18 initial setups each run at even and odd IP with an empty and a prefetched queue. Twelve further setups run at both IP alignments with an empty queue to isolate back-to-back fetches and signed byte displacements.

## Three comparisons in [8B.MOO.gz](8B.MOO.gz)

All six cases below load AX from the same word at DS:BX. BX is 0200h and the physical address is 30200h.

| Case | Initial queue | IP | Bytes | ModR/M clock | Code fetch T1s before read | Read T1 | Clocks |
| ---: | --- | --- | --- | ---: | --- | ---: | ---: |
| 27 | Prefetched | 0101h | `F8 F8 90 F8 8B 07` | 10 | 2, 6 | 14 | 20 |
| 31 | Prefetched | 0101h | `F8 90 F8 F8 8B 07` | 10 | 2, 9 | 15 | 21 |
| 12 | Empty | 0100h | `90 90 8B 07` | 12 | 0, 4, 8, 12 | 16 | 22 |
| 13 | Empty | 0101h | `90 90 8B 07` | 13 | 0, 4, 8, 12 | 18 | 24 |
| 62 | Empty | 0100h | `90 90 8B 47 00` | 12 | 0, 4, 8, 12 | 18 | 24 |
| 63 | Empty | 0101h | `90 90 8B 47 00` | 13 | 0, 4, 8, 12, 16 | 20 | 26 |

**Cases 27 and 31 isolate a one-clock shift.** Moving the NOP among the CLC instructions keeps the ModR/M clock fixed at 10. In case 27 the preceding code fetch ends at 9. In case 31 a fetch starts at 9. The operand read starts one clock earlier in case 27.

**Cases 12 and 13 show the effect of a back-to-back fetch.** Both execute `NOP`, `NOP`, `MOV AX,[BX]`. The code fetch at clock 12 ends at 15 in both runs. In case 12 the ModR/M byte coincides with the start of that fetch, and the read follows it immediately. In case 13 the ModR/M byte arrives one clock later and the bus stays idle for clocks 16 and 17.

**Cases 62 and 63 add an explicit zero displacement.** The effective address stays the same. Case 62 leaves clocks 16 and 17 idle before the read. Case 63 uses clocks 16 through 19 for another code fetch. The same split appears for nonzero displacements in cases 64 and 65 of this file and cases 6 and 7 of [01](01.MOO.gz), [8A](8A.MOO.gz) and [8C](8C.MOO.gz).

This matches one clock of address setup overlapping the end of a completed fetch, even when another fetch starts immediately afterward, and shows how a byte displacement can decide whether the next fetch wins the bus.

## Replay details

- Initialize registers, RAM and the instruction queue from INIT. The prefetched runs have six bytes at even IP and five at odd IP. Empty-queue runs begin on the first code fetch. Prefetched runs begin on the first opcode queue indication.
- Use ordinary sequence termination with no external events. No initial trap, interrupt, wait state or in-range branch handling is required.
- The operand starts as A55Ah in little-endian order. Check both transfers for split words and both the read and write for `ADD`. The BP-based addressing cases use SS by default.
- Apply the FINA flags mask. For sequences beginning with `AAD`, F7EEh excludes undefined OF, AF and CF. A following `CLC` defines CF again, so those sequences use F7EFh.
