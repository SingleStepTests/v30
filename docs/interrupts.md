# Testing V30 Interrupts, NMI and the Trap Flag

## Background

The V30 has two external hardware pins that can cause normal instruction flow to be interrupted.

 - A maskable **hardware interrupt**, driven by the `INTR` pin and masked by the `IF` flag
 - A **non-maskable interrupt**, driven by the `NMI` pin and triggered by a rising edge

In addition, the V30 has a *single-step* function enabled by setting the **trap flag** (`TF`) in the `FLAGS` register. When set and accepted, this will cause trap exception vector `01` to be executed after each instruction.

NEC calls the `INTR` pin `INT`, the `IF` flag `IE`, and the trap flag `BRK`. I have never cared to use NEC's weird names for things, so we'll use the same terminology here as in the [8086 interrupt tests](https://github.com/SingleStepTests/8086/blob/main/8086_INTERRUPTS.md).

## INTR vs NMI Considerations

The V30 samples the immediate state of the `INTR` pin, whereas a rising `NMI` is *latched*. Therefore we will discuss the `INTR` *signal* but the `NMI` *latch*.

## Microcode Timing Considerations

Cycle-accurate interrupt timings require emulation of the [V30 microcode](https://github.com/dbalsom/x86_microcode/blob/1ced423082b10611452aac6c81d9b75ebe0486a6/v20/v30_disassembly.txt).

The V30 tests the `INTR` signal and `NMI` latch at **instruction boundaries**. A [`REP` string instruction](../v1/full/tin_rep_prefix/) can also be [interrupted between iterations](#interrupted-rep-prefixed-string-instructions). [`WAIT`](../v1/full/wait/) can be interrupted while the V30 is waiting for `BUSY` (NEC's `POLL`) to go low.

On the 8086, Ken calls the cycle on which the next instruction byte is read from the queue *first clock* or `FC`. The V30 uses the `E` bit to request instruction completion, much like `RNI` (**R**un **N**ext **I**nstruction) on the 8086.

For certain instructions like `INC AX`, the `E` bit is set on the [first microcode word, `024h`](https://github.com/dbalsom/x86_microcode/blob/1ced423082b10611452aac6c81d9b75ebe0486a6/v20/v30_disassembly.txt#L39-L40). The result is written to `AX` on the *following* word, `025h`. Thus an interrupt signal asserted on the last cycle of an instruction may have already missed the sampling for that instruction.

## Trap vs Interrupt Considerations

As on the 8086, if `TF` is set when it is sampled, we can think of it as being latched as a *pending trap* for the new instruction.

At retirement of that instruction, the asserted *pending trap* will cause execution of the trap vector.

Given this, there is a subtle but important difference in the behavior of a set trap flag vs an asserted interrupt signal. When sampled at instruction retirement, the trap flag indicates whether the *new* instruction will be trapped, whereas an accepted `INTR` signal or latched `NMI` causes immediate execution of the interrupt vector.

This two-stage trap logic has ramifications concerning the timing of the `POPF` and `IRET` instructions, discussed below.

## SST Cycle Snapshots

The captured cycles are a snapshot of the CPU pins after the falling edge of a CPU cycle. An interrupt signal must be confidently asserted at the rising edge of a CPU cycle to be detected. The test harness sets the `INTR` or `NMI` pins after clocking the CPU via toggling the clock pin twice, thus these pins are set during the low period of the clock cycle. Therefore, the observed edge of the `INTR` and `NMI` pins in the cycles array can first be recognized on the *following* cycle.

```plaintext
CLK
 ._____.     .____
 |     |     |
_|     |_____|
        ^ INTR/NMI assertion
          ^ cycle snapshot taken
             ^ INTR sampled
  |__________|
       ^ snapshot representation
```

For [`tin_instruction`](../v1/full/tin_instruction/) tests, an initially set `INTR` or `NMI` pin does not indicate an edge. The pins should be considered set prior to the start of instruction execution.

## NMI Handling

Unlike the `INTR` pin which is sampled on instruction retirement, the `NMI` pin is latched and the latch itself tested at instruction retirement. The [NEC V30 data sheet](../reference/NEC_uPD70116.pdf#page=8) specifies that `NMI` must be held high for at least **five clock cycles** after a rising edge.

This is a minimum pulse width. It does not mean that the V30 waits five clocks before recognizing an `NMI`. In the [controlled NMI lead sweep](#controlled-nmi-sweep), `NMI` remains high after assertion.

## INTA Bus Cycles

When a hardware interrupt occurs due to assertion of the `INTR` pin, the V30 executes two `INTA` bus cycles. In a V30-based system it is normally the job of an Intel 8259 Programmable Interrupt Controller to respond to the second `INTA` bus cycle with a byte representing the interrupt vector to execute. An IBM PC is typically configured with a vector offset of `8h`, thus an `IRQ0` signal will produce a vector byte of `08`. In the TIN test corpus, `20h` is provided as a fixed value on the data bus for both `INTA` cycles. This is not intended to represent an accurate simulation of 8259 bus behavior. I was just lazy.

On the V30, the [two reads from the interrupt vector table](https://github.com/dbalsom/x86_microcode/blob/1ced423082b10611452aac6c81d9b75ebe0486a6/v20/v30_disassembly.txt#L491-L506) precede the writes of `FLAGS`, `CS` and `IP` to the stack. See, for example, [`tin_instruction/90.MOO.gz`](../v1/full/tin_instruction/90.MOO.gz), test 26.

## Interrupt Handling Priority

If all three interrupt sources are active, the V30 gives `NMI` priority over `INTR`, and `INTR` priority over the trap flag. See Table 6-1 in the [NEC V20/V30 User's Manual](../reference/V20_V30_Users_Manual_Oct86.pdf#page=26).

This does not mean that all three vectors will be executed. In [`tin_instruction/90.MOO.gz`](../v1/full/tin_instruction/90.MOO.gz), test 7, `TF` and `IF` are set and both `INTR` and `NMI` are asserted. The V30 executes vector `02` followed immediately by vector `01`. There are no `INTA` bus cycles. In test 11, with `NMI` absent, the V30 executes vector `20h` followed immediately by vector `01`. The `EXCP` chunk identifies only the last of these two entries.

## Interrupt Inhibition

Certain instructions may be observed to *inhibit* interrupt execution. That is to say an asserted interrupt signal will not result in the normally expected interrupt execution after that instruction's retirement. Instead, interrupt execution will normally occur at retirement of the *next* instruction.

This is sometimes referred to as an *interrupt shadow*.

The TIN test suites will supply `NOP` instructions following the instruction-under-test when an interrupt is inhibited to provide the necessary extra instruction(s).

The `NEC V30` inhibits interrupts during execution of the following instruction forms.

| Instruction       | Opcode(s)        | Trap inhibited | `INTR` inhibited | `NMI` inhibited |
| ----------------- | ---------------- | -------------- | ---------------- | --------------- |
| `POP sreg`        | `07`, `17`, `1F` | Yes            | Yes              | Yes             |
| `MOV sreg, r/m16` | `8E`             | Yes            | Yes              | Yes             |
| `MOV r/m16, sreg` | `8C`             | Yes            | Yes              | Yes             |
| `CLI`             | `FA`             | No             | Yes              | No              |

Note that `0F` is an extended opcode prefix on the V30. There is no single-byte `POP CS`.

The curious thing about the V30 is that `MOV AX,SS` will inhibit interrupts just as `MOV SS,AX` will, despite the fact that `MOV AX,SS` does nothing to `SS`. Both forms of `MOV` execute the [same microcode word, `050h`](https://github.com/dbalsom/x86_microcode/blob/1ced423082b10611452aac6c81d9b75ebe0486a6/v20/v30_disassembly.txt#L83).

You can see this in the [supplemental TIN tests](../v1/full/supplemental/tin/README.md). In the sequence `MOV AX,SS` followed by `MOV BX,CX`, `BX` has already been updated by the time the interrupt or trap occurs.

`CLI` is a non-microcoded instruction that clears `IF`. Even if `IF` was set and `INTR` was asserted prior to execution of `CLI`, the V30 will not execute the interrupt immediately after `CLI`.

### Implicit Interrupt Inhibition

The `NEC V30` has *implicit* inhibition of interrupts for `POPF` and `STI`.

| Instruction | Opcode(s) | Trap inhibited                | `INTR` inhibited              | `NMI` inhibited |
| ----------- | --------- | ----------------------------- | ----------------------------- | --------------- |
| `POPF`      | `9D`      | When `TF` changes from 0 to 1 | When `IF` changes from 0 to 1 | No              |
| `STI`       | `FB`      | No                            | When `IF` changes from 0 to 1 | No              |

If `IF` is already set, an asserted `INTR` signal can result in interrupt execution immediately after `STI`. If `STI` sets `IF` from 0 to 1, the following instruction will execute first. The same holds true for `POPF`.

Notably, `IRET` has no interrupt shadow. If `IRET` sets `IF` from 0 to 1, an asserted `INTR` can be serviced before the first instruction at the return address is executed.

If `IF` was set prior to execution of `POPF` or `IRET`, an interrupt can occur immediately after either instruction even if the value popped into `FLAGS` *clears* `IF`.

Deliberate inhibition of `POP sreg` and both forms of `MOV` involving a segment register will delay trap execution along with `INTR` and `NMI`. The delay in recognizing a newly set `IF` has no effect on a pending trap or `NMI`.

### Trap Execution Inhibition

In the case where `TF` is clear and execution of `POPF` sets `TF`, neither `POPF` nor the following instruction will be trapped. This has been [previously observed on the 8086](https://retrocomputing.stackexchange.com/questions/12693/how-does-single-stepping-on-the-8086-interact-with-internal-and-external-interru/12694#12694).

If `TF` was already set, `POPF` and `IRET` themselves will be trapped, even if they clear `TF`.

A quick analysis of the [microcode for `POPF`](https://github.com/dbalsom/x86_microcode/blob/1ced423082b10611452aac6c81d9b75ebe0486a6/v20/v30_disassembly.txt#L123-L126) may be useful.

```plaintext
078 | SP    -> DP    | --- | EC=MR, SR=SS    | POPF
079 | SP    -> tmpB  | --- | ALU INC2, tmpB  |
07A | OPR   -> FLAGS | F-E |                 |
07B | SIGMA -> SP    | --- |                 |
```

`OPR -> FLAGS` is performed on the same microcode word, `07Ah`, that requests instruction completion. The V30 behaves as if `TF` were sampled before `OPR -> FLAGS` updates `FLAGS`.

The instruction after `POPF` thus executes with the trap execution latch unset. On retirement of that instruction, `TF` is again sampled and the trap execution latch set, which will cause the second instruction after `POPF` to be trapped at retirement.

[`IRET`](https://github.com/dbalsom/x86_microcode/blob/1ced423082b10611452aac6c81d9b75ebe0486a6/v20/v30_disassembly.txt#L487-L490) also performs `OPR -> FLAGS` with `E` set, at `1E6h`, but has already flushed the queue at `1E4h`. If `IRET` sets `TF`, the *first* instruction at the return address will be trapped.

In the [supplemental TIN tests](../v1/full/supplemental/tin/README.md) `POPF` and `IRET` both pop the same word, `7FFFh`, from the stack. Count the `NOP` instructions executed before the trap. You will find two after `POPF` and only one after `IRET`.

## Controlled NMI Sweep

The 912 directed cases in [V30 tin_cycle](../v1/full/tin_cycle/) document NMI timing with four-prefix controls and known assertion lead. Four `DS` prefixes precede each target instruction. Clock `0` is the cycle on which the target opcode is read from the queue. The column headings give the clock on which `NMI` is asserted relative to this cycle. The entries give the number of subsequent `NOP` instructions executed before `NMI` entry.

| Target                     |  -3 |  -2 |  -1 |   0 |  +1 |  +2 |
| -------------------------- | --: | --: | --: | --: | --: | --: |
| `PUSH sreg`                |   0 |   0 |   0 |   0 |   0 |   0 |
| `POP sreg`                 |   1 |   1 |   1 |   1 |   1 |   1 |
| `MOV AX,sreg`              |   1 |   1 |   1 |   1 |   1 |   1 |
| `MOV sreg,AX` (ES, SS, DS) |   1 |   1 |   1 |   1 |   1 |   1 |
| `NOP`                      |   0 |   0 |   0 |   0 |   1 |   1 |
| `INC AX`, `CLI`, `STI`     |   0 |   0 |   0 |   1 |   1 |   1 |
| `POPF`                     |   0 |   0 |   0 |   0 |   0 |   0 |

Note that in these tests an `NMI` asserted on the very clock that `INC AX` is read from the queue is already too late. The extra `NOP` in this case is due to the timing of the assertion. `INC AX` does not inhibit interrupts.

## Interrupted REP-prefixed String Instructions

When the V30 interrupts a `REP MOVSB` between iterations, `SI`, `DI` and `CX` already reflect the bytes transferred. To continue moving bytes after `IRET`, the processor needs to fetch the `REP` prefix again. With a segment override and a `LOCK` prefix as well, how far back should it go?

The [V30 microcode at `21Ch`–`223h`](https://github.com/dbalsom/x86_microcode/blob/1ced423082b10611452aac6c81d9b75ebe0486a6/v20/v30_disassembly.txt#L543-L550) checks for a zero count before testing for an interrupt. On the interrupt path, word `221h` reads `PFXCNT`. The microcode subtracts this value from the program counter, decrements the result once more for the string opcode, then reloads `PC` and flushes the prefetch queue.

The captures show that `PFXCNT` counts **distinct prefix classes**. Each class contributes one, even when the instruction contains several different bytes from that class.

| Class            | Prefix bytes                                             |
| ---------------- | -------------------------------------------------------- |
| Repeat           | `F2` (REPNE), `F3` (REP/REPE), `64` (REPNC), `65` (REPC) |
| Segment override | `26` (ES), `2E` (CS), `36` (SS), `3E` (DS)               |
| Lock             | `F0` (LOCK)                                              |

Starting with the address immediately after the string opcode, the V30 computes the return `IP` using 16-bit arithmetic.

```plaintext
saved_IP = IP_after_opcode - 1 - number_of_prefix_classes_present
```

The V30 writes this `saved_IP` on the stack. On return, fetches the prefixes again. Therefore, if prefixes in any single class occur more than once, the return address can fall in the middle of the prefixes and potentially skip an entire class. This represents a similar sort of bug as found on the 8086, but due to the unlikelihood of repeated prefix classes it is much less serious.

### MOVSB captures

Compare [`tin_rep_prefix/A4.MOO.gz`](../v1/full/tin_rep_prefix/A4.MOO.gz), test 351 and [`tin_rep_prefix/A4.MOO.gz`](../v1/full/tin_rep_prefix/A4.MOO.gz), test 411. Both start at `1000:0100` with two `DS` overrides and one `REP`. Both have two prefix classes, so the V30 backs up three bytes from `0104h` and pushes `0101h`.

- In test 351, the bytes at `0101h` are `3E F3 A4`. The second `DS` override and `REP` are both still present.
- In test 411, the bytes at `0101h` are `3E 3E A4`. The saved address skips the only `REP`, even though `CX=7` at interrupt entry.

The following `INTR` captures all start with `CX=8` and transfer one byte. The offset is relative to the first prefix. Use the `BYTS` chunk or the [test index](../v1/full/tin_rep_prefix/index.csv) to see the complete sequence, since the disassembly can omit redundant prefixes.

| Test | Original bytes         | Classes | Saved IP offset | Bytes at saved IP |
| ---: | ---------------------- | ------: | --------------: | ----------------- |
|   61 | `F3 A4`                |       1 |              +0 | `F3 A4`           |
|   81 | `F3 F3 F3 F3 A4`       |       1 |              +3 | `F3 A4`           |
|  231 | `64 65 A4`             |       1 |              +1 | `65 A4`           |
|  351 | `3E 3E F3 A4`          |       2 |              +1 | `3E F3 A4`        |
|  411 | `F3 3E 3E A4`          |       2 |              +1 | `3E 3E A4`        |
|  441 | `F0 3E F3 A4`          |       3 |              +0 | `F0 3E F3 A4`     |
|  481 | `F0 F0 3E 3E F3 F3 A4` |       3 |              +3 | `3E F3 F3 A4`     |
|  491 | `F0 3E F3 F0 3E F3 A4` |       3 |              +3 | `F0 3E F3 A4`     |
| 1001 | `26 36 F3 A4`          |       2 |              +1 | `36 F3 A4`        |

Tests 481 and 491 show the same effect with all three classes. Both save an offset of `+3`, but only test 491 still has a `LOCK` prefix at the return address. The captures end at handler entry. The last column shows what `IRET` would return to if the code and stack were unchanged.

Only prefixes on the current instruction contribute. In [supplemental `tin/A4.MOO.gz`](../v1/full/supplemental/tin/A4.MOO.gz), test 0 places `REP MOVSB` after `ES LOCK ADD AX,BX` and test 16 places it after an early exit from `ES REPNE SCASB`. The saved addresses are `1000:0104` and `1000:0103` respectively, both pointing to the `F3` of `REP MOVSB`.

The [undocumented `F1 F3 A4` tests](../v1/full/undefined/tin/A4.MOO.gz) also show a three-byte rewind. All 16 captures save the address of `F1`, consistent with two prefix classes.

### When Repetition Ends

Across the ten string opcodes in [`tin_rep_prefix`](../v1/full/tin_rep_prefix/), all 11,300 captures starting with `CX=8` took a trap, `INTR` or `NMI` with `CX=7` and saved the address predicted by the class count. The other 1,600 captures started with `CX=0` or `CX=1` and saved the address past the opcode. For example, tests 1151 and 1157 in `A4.MOO.gz` both saved `0102h` for `F3 A4` at `0100h`. Test 1151 moved no bytes and test 1157 moved one.

A comparison can also end repetition with a nonzero count, described next.

## Interrupted Conditional REP Exit

With a single repeat prefix on `CMPSB`, an interrupt between iterations saves the address of that prefix. What happens if the comparison has just ended repetition while `CX` is still nonzero? In all 80 such cases, the V30 saved a return address **after the instruction**. 

Compare [`tin/A6.MOO.gz`](../v1/full/supplemental/tin/A6.MOO.gz), test 10 and [`tin/A6.MOO.gz`](../v1/full/supplemental/tin/A6.MOO.gz), test 69. Both start at `1000:0100` with `REPE CMPSB`. In both, `INTR` rises at clock 12 and `CX=2` at handler entry.

- In test 10 the bytes differ. The comparison clears `ZF`, ending repetition. The saved return address is `1000:0102`, just past `CMPSB`.
- In test 69 the bytes match. The comparison sets `ZF`, so the next iteration is still due. The saved return address is `1000:0100`, at the `REPE` prefix.

### `REP CMPSB` Fixtures and timing

112 `REP`-prefixed string interrupt cases were captured.

- [`A6.MOO.gz`](../v1/full/supplemental/sequences/A6.MOO.gz) contains 16 controls without an IRQ alongside four existing prefix-leakage tests.
- [`tin/A6.MOO.gz`](../v1/full/supplemental/tin/A6.MOO.gz) contains 96 cases with `INTR`. They cover 50 single-clock sweep points, 30 additional queue and alignment checks, and 16 controls in which repetition continues.

All 112 cases start with `DF=0`, `TF=0`, `IF=1` and `CX=3`. The source starts at `DS:0420h` and the destination at `ES:0820h`. Each pair below gives the source and destination bytes in hexadecimal.

| Instruction   | Opcode  | First comparison ends repetition | Repetition continues  |
| ------------- | ------- | -------------------------------- | --------------------- |
| `REPE CMPSB`  | `F3 A6` | `33:44, 33:33, 33:33`            | `33:33, 33:33, 33:33` |
| `REPNE CMPSB` | `F2 A6` | `33:33, 33:44, 33:44`            | `33:44, 33:44, 33:44` |

For each prefix, the full sweep uses a prefetched queue and an even initial `IP`. The tests assert `INTR` at each capture clock from 2 through 26. The V30 reads `A6` from the queue at clock 2. The destination and source reads begin at clocks 10 and 14 (`T1`), respectively.

The other queue and alignment combinations assert `INTR` 2, 6, 9, 12 or 15 clocks after the first operand-read `T1`. The continuing controls use offsets of 2 and 12 clocks. 
As in the [other TIN tests](#inta-bus-cycles), the harness supplies vector `20h` during both `INTA` cycles.

### Saved return addresses

The offsets below are relative to the initial `IP` in the `INIT` chunk. An offset of `+0` points to the repeat prefix. An offset of `+2` points to the next instruction.

| Prefix | First comparison     | Final CX |  ZF | Saved IP offset | Cases |
| ------ | -------------------- | -------: | --: | --------------: | ----: |
| REPE   | Continues repetition |        1 |   1 |              +0 |     4 |
| REPE   | Continues repetition |        2 |   1 |              +0 |     4 |
| REPE   | Stops repetition     |        2 |   0 |              +2 |    39 |
| REPE   | Stops repetition     |        2 |   0 |              +3 |     1 |
| REPNE  | Continues repetition |        1 |   0 |              +0 |     4 |
| REPNE  | Continues repetition |        2 |   0 |              +0 |     4 |
| REPNE  | Stops repetition     |        2 |   1 |              +2 |    39 |
| REPNE  | Stops repetition     |        2 |   1 |              +3 |     1 |

For both prefixes, asserting `INTR` at clocks 2 through 25 saved `IP+2`. At clock 26, the V30 ran one padding `NOP` before taking the interrupt and saved `IP+3`. Whenever the first comparison ended repetition, `SI` and `DI` each advanced by one byte and `FLAGS` kept the comparison result.

All captures end at handler entry before `IRET`. The [per-case index](../v1/full/supplemental/tin/index.csv) lists the stacked return `CS:IP`, the address of the pushed `FLAGS` word and the input edge. Don't stop short of the padding `NOP` on late edges—executing past `BYTS` is expected there.

The [sequences](../v1/minimal/supplemental/sequences/) and [timed](../v1/minimal/supplemental/tin/) minimal suites include all of these sequences.
