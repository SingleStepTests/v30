# 8080 Emulation on the NEC V30

## Overview

The V30 starts in native x86 mode. [`BRKEM`](#brkem) switches it to 8080 mode and starts executing Intel 8080 code at an address from the interrupt vector table. Both modes [share registers but use separate stacks](#the-native-and-8080-stacks). The 8080 program uses `DS:BP`, leaving the native return address on `SS:SP`.

If the 8080 program [calls a native routine with `CALLN` or takes an interrupt](#calling-native-code-from-the-8080), the native handler uses [`IRET`](#popf-and-iret) to resume 8080 execution. When the 8080 program finishes, it uses [`RETEM`](#retem) to return to the original native caller.

The **mode flag** (`MD`, bit 15 of `FLAGS`) selects the instruction set for the next instruction. A 1 selects x86 and a 0 selects 8080. The [`write-enabled` latch](#the-write-enabled-latch) controls whether native `POPF` and `IRET` can change `MD`.

| Event | Execution continues in | `MD` afterward | `write-enabled` afterward |
| --- | --- | :---: | :---: |
| Reset | Native code at the reset vector | 1 | 0 |
| `BRKEM` | The 8080 program | 0 | 1 |
| `CALLN`, `INTR` or `NMI` in 8080 mode | A native handler | 1 | 1 |
| `INTR` or `NMI` in native mode | A native handler | 1 | Unchanged |
| Native `POPF` or `IRET` with writes disabled | Native code, regardless of saved `MD` | 1 | 0 |
| Native `POPF` or `IRET` with writes enabled | The mode selected by the saved `MD` | Saved bit 15 | 1 |
| `RETEM` restores the original `BRKEM` frame | Native code immediately after `BRKEM` | 1 | 0 |

Most [differences from the Intel 8080](#differences-from-the-intel-8080) on documented instructions involve the auxiliary carry flag. Some [undocumented opcodes](#undocumented-8080-opcodes-and-the-match-decoder) can change how many bytes the CPU consumes or even switch it back to native mode.

## The `write-enabled` Latch

On the 8086, bit 15 of `FLAGS` is reserved and reads as 1. The V30 behaves the same way in native mode after reset. NEC describes the latch that controls writes to this bit as the [write-enabled or write-disabled status of the mode flag](../reference/U11301EJ5V0UMJ1.pdf#page=197).

On reset the V30 disables writes to `MD`, so `POPF` and `IRET` ignore bit 15 of the flags word they pop. [`BRKEM` enables writes and `RETEM` disables them again](../reference/U11301EJ5V0UMJ1.pdf#page=200). While writes are enabled, `POPF` and `IRET` load `MD` from bit 15 without changing the latch.

An interrupt saves `FLAGS` before setting `MD` to 1 and leaves the latch alone. If it interrupted 8080 code, the saved `MD` is 0 and writes remain enabled. That's how the native handler's `IRET` can switch the CPU back to 8080 mode.

If you're writing an emulator, save both values in your CPU state. A native `PUSHF` saves the current value of `MD`. The V30 keeps `write-enabled` in an internal latch outside `FLAGS`.

## BRKEM

[`BRKEM imm8`](../reference/U11301EJ5V0UMJ1.pdf#page=55) is a three-byte native instruction, `0F FF nn`. The last byte is an interrupt vector number. For example, `BRKEM 40h` gets its new `IP` from physical address `00100h` and its new `CS` from `00102h`. `BRKEM` therefore operates essentially like a special software interrupt whose handler executes in 8080 emulation mode.

The V30 saves `FLAGS`, `CS` and the address of the instruction following `BRKEM` on the native stack, in that order. **The saved copy of `FLAGS` has `MD = 1`.** The V30 clears the live `MD` flag, enables writes to it and begins executing 8080 code at the address specified by the vector.

The stack frame should look familiar. After the three pushes, the words on the stack are as follows.

| Native stack address | Contents                                   |
| -------------------- | ------------------------------------------ |
| `SS:SP`              | Return `IP`                                |
| `SS:SP+2`            | Return `CS`                                |
| `SS:SP+4`            | Saved `FLAGS`, including the caller's `MD` |

If you implement `BRKEM` by calling your emulator's `INT` routine, keep in mind that [`BRKEM` leaves `IF` and `TF` alone](../reference/NEC_uPD70116.pdf#page=31). If interrupts were enabled before `BRKEM`, they're still enabled when you get to the 8080 program.

## The native and 8080 stacks

The V30 uses its native registers for the 8080 as well. The [V20/V30 User's Manual, Section 8](../reference/V20_V30_Users_Manual_Oct86.pdf#page=32) shows how they correspond.

| 8080             | V30                                             |
| ---------------- | ----------------------------------------------- |
| `A`              | `AL`                                            |
| `BC`, `DE`, `HL` | `CX`, `DX`, `BX`                                |
| Condition flags  | Low byte of `FLAGS`                             |
| Program counter  | `IP`, with instruction fetches relative to `CS` |
| Stack pointer    | `BP`, with stack accesses relative to `DS`      |

An 8080 `PUSH`, `CALL` or `RST` uses `DS:BP`. The native return frame we just set up is sitting at `SS:SP`. The 8080 program can change its stack pointer as often as it likes without changing the native `SP`.

There's a small trap in NEC's terminology here. NEC calls the native `FLAGS` register the *program status word*, so their mnemonic for `POPF` is `POP PSW`. The [8080 `POP PSW` (`F1h`)](https://github.com/dbalsom/x86_microcode/blob/1ced423082b10611452aac6c81d9b75ebe0486a6/v20/v30_disassembly.txt#L1003-L1010) pops the low flags byte and the accumulator from `DS:BP`. Bit 15 of that word goes into bit 7 of `AL`. It never gets anywhere near `MD`.

In fact, if you try to execute the bytes for `POPF` (`9Dh`) and `IRET` (`CFh`) while `MD = 0`, you'll execute [`SBB L` and `RST 1`](../reference/8080-8085%20Programmers%20Manual.pdf#page=193), respectively. The `POPF` and `IRET` we're interested in execute in **native code between `BRKEM` and `RETEM`**.

## Calling native code from the 8080

Let's look at two ways we might find ourselves in a native interrupt handler with `MD` writable.

- An 8080 program can execute [`CALLN imm8`](../reference/U11301EJ5V0UMJ1.pdf#page=62), encoded as `ED ED nn`. This lets it call a native routine through the interrupt vector table.
- The V30 can [accept an `INTR` or `NMI`](../reference/V20_V30_Users_Manual_Oct86.pdf#page=35) while executing 8080 instructions.

In either case the V30 builds a second frame on **`SS:SP`**. It saves the 8080 return address and a copy of `FLAGS` with **`MD = 0`**, then runs the handler with **`MD = 1`**. The mode flag is still writable. The original `BRKEM` frame is still on the native stack, just above this one.

There's an important difference between these two entries. [`CALLN` preserves `IF` and `TF`](../reference/NEC_uPD70116.pdf#page=32), just as `BRKEM` does. Ordinary interrupt entry clears both flags after saving them. You can see the two paths in the V30 microcode. Compare [`EM_INT` at `090h`](https://github.com/dbalsom/x86_microcode/blob/1ced423082b10611452aac6c81d9b75ebe0486a6/v20/v30_disassembly.txt#L147-L150) with [`INT` at `1F0h`](https://github.com/dbalsom/x86_microcode/blob/1ced423082b10611452aac6c81d9b75ebe0486a6/v20/v30_disassembly.txt#L499-L507). Both copy `FLAGS` before setting the native mode flag.

## POPF and IRET

In [`9D.MOO.gz`](../v1/full/supplemental/sequences/9D.MOO.gz), test 4, we start out in native mode with `FLAGS = F002h` and execute `POPF` with `0202h` on the stack. We end up with `FLAGS = F202h`. We've set the interrupt enable flag, but `MD` is still set. [`CF.MOO.gz`](../v1/full/supplemental/sequences/CF.MOO.gz), test 4 gives us the same result with `IRET`.

Now suppose we push `0202h` and execute `POPF` inside a native handler that interrupted an 8080 program. This time `POPF` **will** clear `MD`. The V30 decodes the instruction immediately following `POPF` as an 8080 instruction. The return address from the interrupt is still on the stack.

[`IRET`](../reference/U11301EJ5V0UMJ1.pdf#page=143), which NEC calls `RETI`, pops `IP`, `CS` and `FLAGS`. With the frame left by `CALLN` or an interrupt from 8080 mode, this restores both the address of the 8080 program and the mode in which to execute it.

You can use the same rule for bit 15 in [`POPF`](../reference/U11301EJ5V0UMJ1.pdf#page=129) and `IRET`. Here's the part of the flags load that deals with `MD`.

```python
def restore_md(md, write_enabled, popped_flags):
    if write_enabled:
        return (popped_flags >> 15) & 1
    return md
```

Restore the other writable flags in the usual way. Leave `write-enabled` alone in both instructions, **even when the popped value of `MD` is 1**. For example, a `PUSHF` and `POPF` pair in the handler saves and reloads a 1. The handler's eventual `IRET` must still be able to load a 0.

## Nested interrupts

Let's start at `1000:0100` with `SP = 8000h`, `IF = 1` and `TF = 0`. We'll execute `BRKEM 40h` to enter an 8080 program in segment `3000h`. Partway through that program we'll take a maskable interrupt. While the native handler is running with `IF` clear, we'll take an `NMI`.

For this example we'll assume the handlers balance their own pushes and pops and leave the interrupt frames alone. All stack offsets below are hexadecimal and refer to the native stack.

| Event                           | Native `SP` afterward | Return address saved or restored | `MD` in that frame | Live `MD` afterward | `write-enabled` |
| ------------------------------- | --------------------: | -------------------------------- | :----------------: | :-----------------: | :-------------: |
| `BRKEM 40h`                     |                `7FFA` | Save `1000:0103`                 |         1          |          0          |        1        |
| `INTR` during 8080 execution    |                `7FF4` | Save `3000:0210`                 |         0          |          1          |        1        |
| `NMI` during the native handler |                `7FEE` | Save `4000:0101`                 |         1          |          1          |        1        |
| `IRET` from the NMI handler     |                `7FF4` | Restore `4000:0101`              |         1          |          1          |        1        |
| `IRET` from the first handler   |                `7FFA` | Restore `3000:0210`              |         0          |          0          |        1        |
| `RETEM` in the 8080 program     |                `8000` | Restore `1000:0103`              |         1          |          1          |        0        |

The interesting part is the two `IRET` instructions. The first one pops a native return address and resumes the interrupted handler with `IF = 0`. The second one pops an 8080 return address and resumes the 8080 program with `IF = 1`. The V30 can tell which instruction set to use just by looking at bit 15 of each saved flags word. There's no need for an interrupt nesting counter to make this decision.

## RETEM

When the 8080 program is finished, it executes [`RETEM` (`ED FD`)](../reference/U11301EJ5V0UMJ1.pdf#page=142). The V30 pops the original `IP`, `CS` and `FLAGS` saved by `BRKEM` from `SS:SP`. The saved `MD` is 1, so we're back in native mode at the instruction following `BRKEM`. **`RETEM` also disables writes to `MD`.** Popping `0202h` into `FLAGS` will once again leave bit 15 set.

If you're following along in the [microcode for `RETEM`](https://github.com/dbalsom/x86_microcode/blob/1ced423082b10611452aac6c81d9b75ebe0486a6/v20/v30_disassembly.txt#L1019-L1021), you'll notice that it calls the [same return routine as `IRET`](https://github.com/dbalsom/x86_microcode/blob/1ced423082b10611452aac6c81d9b75ebe0486a6/v20/v30_disassembly.txt#L483-L490). There's an additional control at `3F9h` before the call. The disassembly labels it `IC={0}`. NEC documents the effect of `RETEM` on write permission, but the [microcode field notes](https://github.com/dbalsom/x86_microcode/blob/1ced423082b10611452aac6c81d9b75ebe0486a6/v20/README.md#L565-L582) leave the function of that individual control unidentified.

Keep this distinction in mind if you're tempted to execute another `BRKEM` inside a native handler. Interrupt frames save `MD`, but they have no place to save its write permission. Under NEC's documented rules an inner `RETEM` would disable writes, leaving the outer `IRET` unable to restore `MD = 0`.

## What the tests cover

The V1 [supplemental `POPF`](../v1/full/supplemental/sequences/9D.MOO.gz) and [`IRET`](../v1/full/supplemental/sequences/CF.MOO.gz) captures start in native mode after reset. You can compare the same test numbers in both files.

| Test | Word popped into `FLAGS` | Observed `FLAGS` |
| ---: | -----------------------: | ---------------: |
|    0 |                  `0000h` |          `F002h` |
|    4 |                  `0202h` |          `F202h` |
|    8 |                  `7EFFh` |          `FED7h` |

The [timed `POPF`](../v1/full/supplemental/tin/9D.MOO.gz) and [`IRET`](../v1/full/supplemental/tin/CF.MOO.gz) tests pop `7FFFh`, setting `TF`. Look at the flags word pushed by the [resulting trap](interrupts.md#trap-execution-inhibition). It's `FFD7h`, with `MD` still set.

These captures exercise the write-disabled case. The V1 suite contains no 8080-mode captures. The mode transitions and the nested interrupt example above follow NEC's documentation.

## Differences from the Intel 8080

The NEC V20 and V30 share the same 8080-emulation microcode, ALU, and decimal-adjust (`ADJD`) hardware. They differ in external bus width, prefetch queue length and bus timing.

Running the [SingleStepTests/8080 full suite](https://github.com/SingleStepTests/8080/tree/main/v1/full/core) against a cycle-level NEC V20/V30 microcode model produces **1,220,000 tests across 244 documented opcodes** (reported separately from the [60,000 tests for the twelve undocumented opcodes](#undocumented-8080-opcodes-and-the-match-decoder)). For hardware measurements of the ALU and decimal adjustment in native mode, see [Undefined Flags on the V30](undefined_flags.md).

In the [published V30 disassembly](https://github.com/dbalsom/x86_microcode/blob/1ced423082b10611452aac6c81d9b75ebe0486a6/v20/v30_disassembly.txt), the 8080 routines sit four words earlier than in the combined V20/V30 ROM layout because the listing omits the other model's interrupt-acknowledge column.

### Documented 8080 opcodes

- 1,011,356 of 1,220,000 documented tests matched on every compared register, flag, halt state, and interrupt-enable bit.
- 199 of 244 documented opcodes matched on every test; 45 differed.
- Almost every mismatch is the auxiliary carry flag (`AF`/`AC`). The only register difference is `A` on `DAA` (`27h`) for 6 inputs (`9Ah`–`9Fh` with `AC = 1` and `CY = 0`).

| Instruction family | Opcodes | Tests | Mismatches | What differed |
| --- | --- | ---: | ---: | --- |
| `DCR` | `05`, `0D`, `15`, `1D`, `25`, `2D`, `35`, `3D` | 40,000 | 40,000 | `AF`/`AC` inverted |
| `SUB`, `SUI` | `90`–`97`, `D6` | 45,000 | 45,000 | `AF`/`AC` inverted |
| `SBB`, `SBI` | `98`–`9F`, `DE` | 45,000 | 45,000 | `AF`/`AC` inverted |
| `CMP`, `CPI` | `B8`–`BF`, `FE` | 45,000 | 45,000 | `AF`/`AC` inverted |
| `ANA`, `ANI` | `A0`–`A7`, `E6` | 45,000 | 32,107 | `AF` cleared vs. `AC = bit3(A \| op)` |
| `DAA` | `27` | 5,000 | 1,537 | 1,519 `AF`-only; 18 `A`/`SF`/`CF` (3 also `ZF`) |
| Other 199 documented opcodes | *(all remaining)* | 995,000 | 0 | None |

All 244 documented opcodes retired cleanly with no timeouts, unexpected reads, or exceptions. Running with a prefilled instruction queue produced the exact same per-test differences.

### Subtraction, comparison, and decrement (`AF` vs. `AC`)

On the Intel 8080, subtraction is performed by adding the two's complement and saving the raw carry out of bit 3 into `AC`. That means `AC` is inverted relative to x86:

- **Intel 8080**: `AC = 1` when there is **no** borrow out of the low nibble (`(A & 0x0F) >= (op & 0x0F) + CY`, and for `DCR`, `(val & 0x0F) != 0`).
- **NEC V30**: 8080-mode `DCR` (ROM `388h`–`38Bh`), `SUB`/`SBB`/`CMP` (`394h`–`396h`), and `SUI`/`SBI`/`CPI` (`398h`–`399h`) reuse the native x86 ALU (`DEC`, `SUB`, `SBB`, `CMP`), which sets `AF = 1` on a **borrow** from bit 4 (`((A ^ op ^ result) & 0x10) != 0`).

As a result, `AF` is the exact complement of the 8080's `AC` bit on all **175,000** `DCR`, `SUB`, `SUI`, `SBB`, `SBI`, `CMP`, and `CPI` tests.

Examples from `SingleStepTests/8080` `v1/full/core`:

- `SUB B` (`90.json.gz`, idx `33`, hash `48bd931403e0ac10d6adf5f24edcc0fdc5affaf6`): `00h - 01h = FFh`. Flags are `87h` on the 8080 (`AC = 0`, borrow) and `97h` on the V30 (`AF = 1`, borrow).
- `DCR B` (`05.json.gz`, idx `0`, hash `85d656edd14ad44716d9235471ec5734db19bee8`): `FFh - 1 = FEh`. Flags are `92h` on the 8080 (`AC = 1`, no borrow) and `82h` on the V30 (`AF = 0`, no borrow).

### Logical AND (`ANA`, `ANI`)

The Intel 8080 sets `AC` on `ANA` and `ANI` to bit 3 of `A | operand`.

The V30 routes 8080 `ANA` and `ANI` through the same x86 `AND` ALU path that unconditionally clears `AF` to `0` (matching native V30 behavior in [undefined_flags.md](undefined_flags.md#or-and-xor-test)). Whenever bit 3 is clear in both operands (roughly 25% of random pairs, and 50% for `ANA A`), both chips produce `0` and agree. Everywhere else they differ: **32,107 of 45,000** tests mismatched (`2,511 of 5,000` on `ANA A`, `A7h`).

Example from `SingleStepTests/8080` `v1/full/core`:

- `ANA B` (`A0.json.gz`, idx `0`, hash `93deedeee552c1d4c1b0bf5141a166d234c22943`): `00h AND FFh = 00h`. Flags are `56h` on the 8080 (`AC = 1`) and `46h` on the V30 (`AF = 0`).

`ORA`/`ORI` and `XRA`/`XRI` clear `AC`/`AF` on both architectures and match on every test.

### Decimal adjust (`DAA`, `27h`)

In the microcode, 8080-mode `DAA` (ROM `3A0h`–`3A2h`: `A -> tmpA / ALU ADJD`, `K -> tmpB / ALU ADD`, `SIGMA -> AL`) uses the **exact same `ADJD` constant generator** as native x86 `DAA` (ROM `010h`–`012h`). That causes two subtle differences from the Intel 8080:

#### 1. Low-nibble `AF`/`AC` writeback

Both CPUs apply `+06h` under the same condition (`AC || (A & 0x0F) > 9`), but they compute the resulting `AC`/`AF` differently:

- **Intel 8080**: writes the actual carry out of bit 3 of `A + 06h`. If incoming `AC = 1` and the low nibble is `0`–`9`, adding `6` produces `6`–`F` with no carry out of bit 3, so `AC` clears to `0`.
- **NEC V30**: sets `AF` to whether the low correction was triggered (`old_AF || (A & 0x0F) > 9`). If incoming `AF = 1` and the low nibble is `0`–`9`, `AF` stays `1`.

Across the exhaustive 1,024 `(A, AC, CY)` grid (the first 1,024 entries of `27.json.gz`), this accounts for all **320** `AF`-only differences (`16` high nibbles × `10` low nibbles `0`–`9` × `2` values of `CY`).

Example from `SingleStepTests/8080` ([v1/full/core/27.json.gz](https://github.com/SingleStepTests/8080/blob/main/v1/full/core/27.json.gz), idx `2`): `A = 00h`, `flags = 16h` with `AC = 1`. Both produce `A = 06h`; flags are `06h` on the 8080 (`AC = 0`) and `16h` on the V30 (`AF = 1`).

#### 2. High-nibble correction threshold when `AF = 1`

When deciding whether to add `+60h` and set carry:

- **Intel 8080**: adds `60h` if `A > 99h || CY` (equivalently, checking the upper nibble after the low-nibble `+06h` adjustment).
- **NEC V30**: uses the x86 `DAA` threshold: **`9Fh` when `AF = 1`**, and `99h` when `AF = 0`:

```plaintext
adjust_aux   = old_AF or ((A & 0x0F) > 9)
adjust_carry = old_CF or (A > (old_AF ? 0x9F : 0x99))
A            = (A + (adjust_aux ? 0x06 : 0) + (adjust_carry ? 0x60 : 0)) & 0xFF
AF           = adjust_aux
CF           = adjust_carry
```

Because of the `9Fh` threshold, there are **6 inputs** (`A = 9Ah`–`9Fh` with `AC = 1` and `CY = 0`) where the V30 skips `+60h` and leaves `CF` clear, while the 8080 adds `66h` and sets `CY`:

| Input `A` (`AC=1, CY=0`) | 8080 `A` | 8080 `S` / `Z` / `CY` | V30 `A` | V30 `S` / `Z` / `CF` |
| :---: | :---: | :---: | :---: | :---: |
| `9Ah` | `00h` | `0` / `1` / `1` | `A0h` | `1` / `0` / `0` |
| `9Bh` | `01h` | `0` / `0` / `1` | `A1h` | `1` / `0` / `0` |
| `9Ch` | `02h` | `0` / `0` / `1` | `A2h` | `1` / `0` / `0` |
| `9Dh` | `03h` | `0` / `0` / `1` | `A3h` | `1` / `0` / `0` |
| `9Eh` | `04h` | `0` / `0` / `1` | `A4h` | `1` / `0` / `0` |
| `9Fh` | `05h` | `0` / `0` / `1` | `A5h` | `1` / `0` / `0` |

Parity and `AC`/`AF` (`1`) agree on all 6 inputs. Zero differs only for `9Ah` (`00h` vs. `A0h`). Across `v1/full/core/27.json.gz`, those 6 inputs appear 18 times.

Example from `SingleStepTests/8080` ([v1/full/core/27.json.gz](https://github.com/SingleStepTests/8080/blob/main/v1/full/core/27.json.gz), idx `618`, hash `f6f8e7f477f5fa110d1872efed2713b2c9fd8f68`). Starting from `A = 9Ah`, `flags = 92h`, the 8080 produces `A = 00h`, `flags = 57h`, while the V30 produces `A = A0h`, `flags = 96h`.

#### Does this break normal BCD arithmetic?

For valid packed-BCD addition, no. Mapping all **20,000** possible sums of two valid packed-BCD bytes (`00`–`99` + `00`–`99` + `0`/`1`) through the exhaustive `DAA` table produces `1,600` `AF`-only differences and **zero accumulator differences**. Whenever adding two valid BCD low digits generates a binary half-carry (`AC = 1`), the resulting low nibble is `0`–`3`, never `A`–`F`, so `9Ah`–`9Fh` with `AC = 1` cannot come from adding two valid BCD numbers.

The catch is **BCD subtraction** or code that explicitly tests `AC`/`AF`. The 8080 has no `DAS` instruction, so software that runs `SUB`/`SBB`/`DCR` and feeds the resulting `AC` directly into `DAA` (or inspects `AC` after subtraction) will hit the inverted `AF` rule described above.

### Undocumented 8080 opcodes and the match decoder

The [8080 suite](https://github.com/SingleStepTests/8080#undefined-opcodes-on-the-8080) treats the twelve undocumented bytes as aliases of `NOP`, `JMP`, `RET` or `CALL`. Eleven of them start at an address where no microcode column matches; the twelfth, `ED`, is an instruction prefix. The behavior below comes from the V20 and V30 microcode models (there are no 8080-mode hardware captures yet).

#### What happens when no column matches?

For an ordinary 8080 opcode `op`, the microprogram counter starts at `0x6000 | (op << 4)`. The [match decoder (activation PLA)](https://github.com/dbalsom/x86_microcode/blob/1ced423082b10611452aac6c81d9b75ebe0486a6/v20/v20_activation_pla.txt) uses the upper 13 bits of that 15-bit address to select a ROM column. The low two bits select one of its four words. If no column matches, the model increments the entire counter without executing a microinstruction. For example, native `0F 80` advances from `4800h` to `4FF0h`, the entry for [`0F FF` (`BRKEM`)](https://github.com/dbalsom/x86_microcode/blob/1ced423082b10611452aac6c81d9b75ebe0486a6/v20/v30_disassembly.txt#L839-L840), after 2,032 unmatched steps. The step count measures the distance between microaddresses. External bus timing also depends on prefetch and operand transfers.

For all eleven bytes below, **16 unmatched steps** take the counter to the next opcode's entry point. The counter carries into the next opcode field without fetching a new opcode. The original byte stays in the opcode latch. The [group decoder](https://github.com/dbalsom/x86_microcode/blob/1ced423082b10611452aac6c81d9b75ebe0486a6/v20/v20_pla3.txt#L38-L53) still outputs `0000h`, and the original byte still selects the operands and branch condition. Replacing the opcode with its neighbor in an emulator would lose that distinction.

| Byte | 8080 alias | Entry → first match | Routine reached | Bytes consumed | Result in the NEC core |
| --- | --- | --- | --- | ---: | --- |
| `08` | `NOP` | `6080 → 6090` | `09 DAD B` | 1 | `HL ← HL + C` |
| `10` | `NOP` | `6100 → 6110` | `11 LXI D` | 3 | `D ← lo`. `E` is unchanged. |
| `18` | `NOP` | `6180 → 6190` | `19 DAD D` | 1 | `HL ← HL + E` |
| `20` | `NOP` | `6200 → 6210` | `21 LXI H` | 3 | `H ← lo`. `L` is unchanged. |
| `28` | `NOP` | `6280 → 6290` | `29 DAD H` | 1 | `HL ← HL + L` |
| `30` | `NOP` | `6300 → 6310` | `31 LXI SP` | 3 | The word goes to the internal operand latch (`OPR`). `SP` and memory are unchanged. |
| `38` | `NOP` | `6380 → 6390` | `39 DAD SP` | 1 | `HL ← HL + A` |
| `CB` | `JMP` | `6CB0 → 6CC0` | `CC CZ` | 3 | If `Z = 1`, push `PC + 3` on the emulated stack and call the target. Otherwise continue at `PC + 3`. |
| `D9` | `RET` | `6D90 → 6DA0` | `DA JC` | 3 | If `CY = 1`, jump to the target. Otherwise continue at `PC + 3`. Neither path pops the stack. |
| `DD` | `CALL` | `6DD0 → 6DE0` | `DE SBI` | 2 | `A ← imm8`, update flags and continue at `PC + 2`. |
| `FD` | `CALL` | `6FD0 → 6FE0` | `FE CPI` | 2 | Same result as `DD`. |

Addresses in the table are hexadecimal microaddresses. `PC` is the address of the original opcode. Three-byte instructions read a little-endian word, with `lo` immediately after the opcode. All rows except `DD` and `FD` preserve all five 8080 flags.

For example, `08` reaches the [`DAD` routine](https://github.com/dbalsom/x86_microcode/blob/1ced423082b10611452aac6c81d9b75ebe0486a6/v20/v30_disassembly.txt#L923-L924) with a byte source and the `DAD` carry update disabled. With `HL = FFE3h`, `BC = 1245h` and `CY = 0`, the core adds the zero-extended `45h`, wraps to `HL = 0028h` and leaves `CY = 0`. Executing `09` with the same inputs gives `HL = 1228h` and `CY = 1`.

The [`LXI` routine](https://github.com/dbalsom/x86_microcode/blob/1ced423082b10611452aac6c81d9b75ebe0486a6/v20/v30_disassembly.txt#L855-L857) reads two bytes before writing to the selected destination. For example, `10 34 12` advances `PC` by three and loads `34h` into `D`, leaving `E` alone. For `CB` and `D9`, bits 5–3 happen to agree with the neighboring opcode, so the [conditional call](https://github.com/dbalsom/x86_microcode/blob/1ced423082b10611452aac6c81d9b75ebe0486a6/v20/v30_disassembly.txt#L963-L966) and [conditional jump](https://github.com/dbalsom/x86_microcode/blob/1ced423082b10611452aac6c81d9b75ebe0486a6/v20/v30_disassembly.txt#L943-L946) test the usual conditions.

The [immediate ALU routine](https://github.com/dbalsom/x86_microcode/blob/1ced423082b10611452aac6c81d9b75ebe0486a6/v20/v30_disassembly.txt#L919-L920) uses `XI` to select an operation from the opcode. For `DD` and `FD`, the microcode model falls back to a word-wide pass operation: `Z` reflects a zero immediate, `P` reflects even parity, and `S`, `AC` and `CY` clear. Even `DD 80` gives `A = 80h` with `S = 0` because the temporary is `0080h`. The PLA tells us which routine is reached; byte routing, carry control and `XI` fallback behavior depend on how the core models the datapath.

#### The ED prefix

The group decoder emits `0801h` for `ED`. The loader consumes a second byte `x` and dispatches to `0x5000 | (x << 4)`. Only the two documented instructions [`ED ED nn` (`CALLN`)](#calling-native-code-from-the-8080) and [`ED FD` (`RETEM`)](#retem) match directly on this page. The same counter increment explains every other second byte, including the two that cross into the ordinary 8080 page.

| Second byte `x` (inclusive) | First match | Unmatched steps | Result in the NEC core | Saved cases |
| --- | --- | ---: | --- | ---: |
| `00–ED` | [`5ED0`](https://github.com/dbalsom/x86_microcode/blob/1ced423082b10611452aac6c81d9b75ebe0486a6/v20/v30_disassembly.txt#L1023-L1024) | `16 × (0xED − x)` | `CALLN` uses the third byte as the native interrupt vector. | 4,497 |
| `EE–FD` | [`5FD0`](https://github.com/dbalsom/x86_microcode/blob/1ced423082b10611452aac6c81d9b75ebe0486a6/v20/v30_disassembly.txt#L1019-L1021) | `16 × (0xFD − x)` | `RETEM` restores `IP`, `CS` and `FLAGS` from the native stack (`SS:SP`). | 260 |
| `FE–FF` | [`6000`](https://github.com/dbalsom/x86_microcode/blob/1ced423082b10611452aac6c81d9b75ebe0486a6/v20/v30_disassembly.txt#L843) | 32 or 16 | Two-byte `NOP`. Execution continues in 8080 mode at `PC + 2`. | 243 |

For example, `ED 00` crosses 3,792 unmatched addresses before reaching `CALLN`. With the original 512-clock limit, 3,990 of the 5,000 `ED` cases timed out on the V30 model. The remaining 1,010 failed a check that expected the original opcode to remain latched and the CPU to stay in emulation mode. Even `ED FF` leaves `FF` in the opcode latch. With an 8,192-clock limit and a check for the second byte, all 5,000 cases retired.

#### Verification

Resolving the PLA masks directly against the match decoder matched the first ROM word and unmatched step count on all 60,000 tests for both the V20 and V30 models.

- **Eleven non-prefix opcodes.** Of 55,000 cases, 53,986 differed from the 8080 in at least one register (including `PC` and `SP`). Of those, 9,683 also differed in flags, all on `DD` or `FD`. The remaining 1,014 matched the 8080 (for example, adding a zero byte to `HL` leaves the same state as `NOP`). Empty and prefilled queues gave identical results.
- **`ED`.** The 8080 `CALL` tests don't set up a native interrupt vector table or return frame, so those 5,000 cases check dispatch only. Separate probes initialized both structures to verify the resulting mode, `PC` and data transfers.
- **Directed probes.** Another 6,144 cases per model cover all 256 values of the byte after each opcode with both empty and prefilled queues. This matters for `10`, `20` and `30` because the 8080 `NOP` tests always place `00h` right after the opcode.

### Differences beyond registers and flags

The documented-opcode comparison covers architectural registers, the low `FLAGS` byte, the halt state after `HLT` and the interrupt-enable latch. Other differences affect memory access, timing and interrupts.

- For **`IN` and `OUT`**, the 8080 duplicates the 8-bit port number onto both halves of the 16-bit address bus (`0xPPPP`). V30 microcode (ROM `3F4h`–`3FAh`) zero-extends it to `0000h`–`00FFh`.
- The [register mapping](#the-native-and-8080-stacks) keeps the 8080 stack at `DS:BP` separate from the native stack at `SS:SP`. In 8080 mode, ALU instructions leave **`OF` and the upper native flags** alone, and `DAD` writes only `CF`.
- For **`XTHL`**, the 8080 reads the low byte first and writes the high byte first. NEC microcode (`374h`–`377h`) issues a 16-bit read followed by a 16-bit write at `DS:BP`. The V30 transfers a word at a time on even addresses. The V20 splits each transfer into two bytes, low then high.
- **Cycle timing and bus operations** differ from the Intel 8080's documented T-states. The native prefetcher continues fetching ahead along `CS:IP` in 8080 mode, with a 6-byte queue on the V30 and a 4-byte queue on the V20.
- When acknowledging an **interrupt**, the Intel 8080 can fetch an `RST` opcode from the bus. The V30 [saves `MD = 0` on the native stack and enters a native handler](#calling-native-code-from-the-8080) through the x86 interrupt vector table. `EI` (`FBh`) and `DI` (`F3h`) share the native `STI`/`CLI` control group.
