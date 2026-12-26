# Undefined Flags on the V30

## The V30 FLAGS Register

As a quick reference, here is the layout of the V30's `FLAGS` register in native mode.

| Bit  | 15  | 14  | 13  | 12  | 11  | 10  |  9  |  8  |  7  |  6  |  5  |  4  |  3  |  2  |  1  |  0  |
| ---- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| Flag | MD  |  1  |  1  |  1  | OF  | DF  | IF  | TF  | SF  | ZF  |  0  | AF  |  0  | PF  |  1  | CF  |

| Flag | Meaning          |
| ---- | ---------------- |
| MD   | Mode             |
| OF   | Overflow         |
| DF   | Direction        |
| IF   | Interrupt enable |
| TF   | Trap             |
| SF   | Sign             |
| ZF   | Zero             |
| AF   | Auxiliary carry  |
| PF   | Parity           |
| CF   | Carry            |

NEC calls this register the *Program Status Word*, or `PSW`. I'll use the familiar Intel names for the flags we have in common with the 8086.

Bit 15 deserves some mention. The V30 has an [8080 emulation mode](../reference/V20_V30_Users_Manual_Oct86.pdf#page=32), so this bit actually has a job to do. `MD` is set in native mode and clear in emulation mode. All the tests here start in native mode. You can't get into emulation mode by simply popping a word with bit 15 clear into `FLAGS`.

As a shorthand, we can pack the flags other than `MD` and `TF` into an ASCII string, `odiszapc`. A period takes the place of a flag that isn't set. For example, if only the carry flag is set among these eight flags, we can write `.......c`.

## What does 'undefined' mean?

Several instructions in the V30 instruction set are described as leaving certain flags in an *undefined* state after completion. If you're writing an emulator, it would be convenient if this meant you could just leave those flags alone.

Sometimes you can. As we'll see, this works quite well for `MUL` on the V30. Try it with `IMUL` and you'll get quite a few tests wrong.

An undefined flag can have a perfectly repeatable value on a particular CPU. You just have no guarantee that another CPU will produce the same value. In fact, quite a few of the rules in the [8086 undefined flags guide](https://github.com/SingleStepTests/8086/blob/main/8086_UNDEFINED_FLAGS.md) will give you the wrong answer on the V30.

## Undefined Flag Table

In the following table a letter indicates that the corresponding flag is *undefined*. For example, `.....a..` means that `AF` is undefined. It tells you nothing about whether `AF` will be set or clear.

For shifts and rotates with two entries, use the **Flags** column for a count of 1 and the **count > 1** column for larger counts. The count can be an immediate byte (`C0`, `C1`) or the contents of `CL` (`D2`, `D3`). A count of 0 preserves all flags.

| Opcode  | Mnemonic | Flags      | `count > 1` |
| ------- | -------- | ---------- | ----------- |
| `08`    | OR       | `.....a..` |             |
| `09`    | OR       | `.....a..` |             |
| `0A`    | OR       | `.....a..` |             |
| `0B`    | OR       | `.....a..` |             |
| `0C`    | OR       | `.....a..` |             |
| `0D`    | OR       | `.....a..` |             |
| `0F 10` | TEST1    | `...s.ap.` |             |
| `0F 11` | TEST1    | `...s.ap.` |             |
| `0F 18` | TEST1    | `...s..p.` |             |
| `0F 19` | TEST1    | `...s..p.` |             |
| `0F 20` | ADD4S    | `o..s.ap.` |             |
| `0F 22` | SUB4S    | `o..s.ap.` |             |
| `0F 26` | CMP4S    | `o..s.ap.` |             |
| `0F 31` | BINS     | `o..szapc` |             |
| `0F 33` | BEXT     | `o..szapc` |             |
| `0F 39` | BINS     | `o..szapc` |             |
| `0F 3B` | BEXT     | `o..szapc` |             |
| `0F FF` | BRKEM    | `o..szapc` |             |
| `20`    | AND      | `.....a..` |             |
| `21`    | AND      | `.....a..` |             |
| `22`    | AND      | `.....a..` |             |
| `23`    | AND      | `.....a..` |             |
| `24`    | AND      | `.....a..` |             |
| `25`    | AND      | `.....a..` |             |
| `27`    | DAA      | `o.......` |             |
| `2F`    | DAS      | `o.......` |             |
| `30`    | XOR      | `.....a..` |             |
| `31`    | XOR      | `.....a..` |             |
| `32`    | XOR      | `.....a..` |             |
| `33`    | XOR      | `.....a..` |             |
| `34`    | XOR      | `.....a..` |             |
| `35`    | XOR      | `.....a..` |             |
| `37`    | AAA      | `o..sz.p.` |             |
| `3F`    | AAS      | `o..sz.p.` |             |
| `69`    | IMUL     | `...szap.` |             |
| `6B`    | IMUL     | `...szap.` |             |
| `80 /1` | OR       | `.....a..` |             |
| `80 /4` | AND      | `.....a..` |             |
| `80 /6` | XOR      | `.....a..` |             |
| `81 /1` | OR       | `.....a..` |             |
| `81 /4` | AND      | `.....a..` |             |
| `81 /6` | XOR      | `.....a..` |             |
| `82 /1` | OR       | `.....a..` |             |
| `82 /4` | AND      | `.....a..` |             |
| `82 /6` | XOR      | `.....a..` |             |
| `83 /1` | OR       | `.....a..` |             |
| `83 /4` | AND      | `.....a..` |             |
| `83 /6` | XOR      | `.....a..` |             |
| `84`    | TEST     | `.....a..` |             |
| `85`    | TEST     | `.....a..` |             |
| `A8`    | TEST     | `.....a..` |             |
| `A9`    | TEST     | `.....a..` |             |
| `C0 /0` | ROL      | `........` | `o.......`  |
| `C0 /1` | ROR      | `........` | `o.......`  |
| `C0 /2` | RCL      | `........` | `o.......`  |
| `C0 /3` | RCR      | `........` | `o.......`  |
| `C0 /4` | SHL      | `.....a..` | `o....a..`  |
| `C0 /5` | SHR      | `.....a..` | `o....a..`  |
| `C0 /6` | SHL      | `.....a..` | `o....a..`  |
| `C0 /7` | SAR      | `.....a..` | `o....a..`  |
| `C1 /0` | ROL      | `........` | `o.......`  |
| `C1 /1` | ROR      | `........` | `o.......`  |
| `C1 /2` | RCL      | `........` | `o.......`  |
| `C1 /3` | RCR      | `........` | `o.......`  |
| `C1 /4` | SHL      | `.....a..` | `o....a..`  |
| `C1 /5` | SHR      | `.....a..` | `o....a..`  |
| `C1 /6` | SHL      | `.....a..` | `o....a..`  |
| `C1 /7` | SAR      | `.....a..` | `o....a..`  |
| `D0 /4` | SHL      | `.....a..` |             |
| `D0 /5` | SHR      | `.....a..` |             |
| `D0 /6` | SHL      | `.....a..` |             |
| `D0 /7` | SAR      | `.....a..` |             |
| `D1 /4` | SHL      | `.....a..` |             |
| `D1 /5` | SHR      | `.....a..` |             |
| `D1 /6` | SHL      | `.....a..` |             |
| `D1 /7` | SAR      | `.....a..` |             |
| `D2 /0` | ROL      | `........` | `o.......`  |
| `D2 /1` | ROR      | `........` | `o.......`  |
| `D2 /2` | RCL      | `........` | `o.......`  |
| `D2 /3` | RCR      | `........` | `o.......`  |
| `D2 /4` | SHL      | `.....a..` | `o....a..`  |
| `D2 /5` | SHR      | `.....a..` | `o....a..`  |
| `D2 /6` | SHL      | `.....a..` | `o....a..`  |
| `D2 /7` | SAR      | `.....a..` | `o....a..`  |
| `D3 /0` | ROL      | `........` | `o.......`  |
| `D3 /1` | ROR      | `........` | `o.......`  |
| `D3 /2` | RCL      | `........` | `o.......`  |
| `D3 /3` | RCR      | `........` | `o.......`  |
| `D3 /4` | SHL      | `.....a..` | `o....a..`  |
| `D3 /5` | SHR      | `.....a..` | `o....a..`  |
| `D3 /6` | SHL      | `.....a..` | `o....a..`  |
| `D3 /7` | SAR      | `.....a..` | `o....a..`  |
| `D4`    | AAM      | `o....a.c` |             |
| `D5`    | AAD      | `o....a.c` |             |
| `F6 /0` | TEST     | `.....a..` |             |
| `F6 /1` | TEST     | `.....a..` |             |
| `F6 /4` | MUL      | `...szap.` |             |
| `F6 /5` | IMUL     | `...szap.` |             |
| `F6 /6` | DIV      | `o..szapc` |             |
| `F6 /7` | IDIV     | `o..szapc` |             |
| `F7 /0` | TEST     | `.....a..` |             |
| `F7 /1` | TEST     | `.....a..` |             |
| `F7 /4` | MUL      | `...szap.` |             |
| `F7 /5` | IMUL     | `...szap.` |             |
| `F7 /6` | DIV      | `o..szapc` |             |
| `F7 /7` | IDIV     | `o..szapc` |             |

The table follows [v30.csv](../v30.csv). I've included `BRKEM` for completeness. The native-mode suite doesn't exercise it.

If you don't wish to emulate undefined flags, each test supplies a 16-bit comparison mask in the `RMSK` chunk of `FINA`. A zero bit in this mask tells you to ignore that flag. For example, the mask for `OR` is `FFEFh`.

```plaintext
(actual_flags & mask) == (expected_flags & mask)
```

Use the mask in the test, particularly for variable counts and sequences of several instructions. The tests retain the actual values of all the flags. If you're interested in reproducing them, read on. The test numbers below are zero-based, just as they appear in the [core index](../v1/full/core/index.csv.gz).

## OR, AND, XOR, TEST

These four boolean operations leave the `AF` flag undefined.

On the V30, `OR`, `AND`, `XOR` and `TEST` all clear the `AF` flag.

## DAA

The `DAA` instruction leaves `OF` undefined.

The overflow flag is set as for binary addition. It is set if the sign bit of `AL` changes from 0 to 1. In the following examples, `AL` is the original value and `RESULT` is the adjusted byte.

```plaintext
OF = (~AL & RESULT & 0x80) != 0
```

## DAS

The `DAS` instruction leaves `OF` undefined.

The overflow flag is set as for binary subtraction. It is set if the sign bit of `AL` changes from 1 to 0.

```plaintext
OF = (AL & ~RESULT & 0x80) != 0
```

## AAA

The `AAA` instruction leaves `OF`, `SF`, `ZF` and `PF` undefined.

The trick here is to calculate the flags **before** masking `AL` with `0Fh`. Add 6 to the original `AL` if the low nibble is greater than 9 or the incoming `AF` is set. Otherwise add 0. Calculate the four flags as for an 8-bit addition.

```plaintext
ADJUST = (AL & 0x0F) > 9 or AF
RESULT = AL
if ADJUST:
    RESULT = (AL + 6) & 0xFF
    AH = (AH + 1) & 0xFF

OF = (~AL & RESULT & 0x80) != 0
SF = (RESULT & 0x80) != 0
ZF = (RESULT == 0)
PF = EVEN_PARITY(RESULT)
AF = CF = ADJUST
AL = RESULT & 0x0F
```

Notice that we increment `AH` just once, even if adding 6 to `AL` produces a carry.

For example, in [`37.MOO.gz`](../v1/full/core/37.MOO.gz), test 1630, `AX` starts out at `997Ah` and ends up at `9A00h`. You might reasonably expect `ZF` to be set, since `AL` is zero. But the byte addition produced `80h`. Both `OF` and `SF` are set, and `ZF` and `PF` are clear.

## AAS

The `AAS` instruction leaves `OF`, `SF`, `ZF` and `PF` undefined.

Use the same adjustment condition as for `AAA`, this time subtracting 6 or 0 from the original `AL`. Again, calculate the flags from the byte result before masking it with `0Fh`.

```plaintext
ADJUST = (AL & 0x0F) > 9 or AF
RESULT = AL
if ADJUST:
    RESULT = (AL - 6) & 0xFF
    AH = (AH - 1) & 0xFF

OF = (AL & ~RESULT & 0x80) != 0
SF = (RESULT & 0x80) != 0
ZF = (RESULT == 0)
PF = EVEN_PARITY(RESULT)
AF = CF = ADJUST
AL = RESULT & 0x0F
```

We decrement `AH` just once, even if subtracting 6 from `AL` requires a borrow.

In [`3F.MOO.gz`](../v1/full/core/3F.MOO.gz), test 451, `AL` starts out at `80h` with `AF` set. Subtracting 6 gives us `7Ah`, setting `OF`. The final value of `AL` is `0Ah`.

## SHR

Shift instructions leave `AF` undefined for nonzero counts. The V30 clears it.

For a shift of 1, `SHR` sets `OF` to the original MSB of the operand. For multiple shifts, `OF` is undefined. The V30 calculates it on each shift, so by the last shift the MSB has already been cleared and `OF` is clear.

## SAR

The V30 clears both `AF` and `OF` for any nonzero count. As with `SHR`, `OF` is defined for a shift of 1 and undefined for larger counts.

## SHL

If you've already emulated the 8086, here's an easy one to miss. On the 8086 a left shift can carry out of the bottom nibble into `AF`. The V30 clears `AF` for every nonzero shift count.

The V30 also executes `SHL` for the undocumented `/6` forms of `C0`, `C1` and `D0` through `D3`. Do not implement `SETMO` and `SETMOC` on the V30.

For a shift of 1, `OF` is set if the MSB changes. For multiple shifts, `OF` is undefined and reflects the last shift performed. Since the last bit shifted out is in `CF`, we can calculate `OF` from the final result.

```plaintext
OF = MSB(RESULT) ^ CF
```

Use bit 7 for a byte operand and bit 15 for a word operand. The V30 uses the [full eight-bit count](../README.md#shifts-and-rotates). In particular, shifting by 32 is quite different from shifting by 0. The tests check `CF` even when the shift count is greater than the operand size.

## ROL, RCL

Rotate instructions leave `AF` unchanged. For a count greater than 1, they leave `OF` undefined.

As with `SHL`, the V30 calculates `OF` on each step. For any nonzero count, use the result and carry from the final rotation.

```plaintext
OF = MSB(RESULT) ^ CF
```

## ROR, RCR

For a right rotation, take the exclusive OR of the two most significant bits of the result.

```plaintext
OF = MSB(RESULT) ^ SECOND_MSB(RESULT)
```

There's a small trap here if you reduce the rotate count modulo the operand size. Rotating a byte by 8 with `ROR` leaves the byte just as you found it, but the V30 still updates `CF` and `OF`. Only a count of 0 leaves all the flags alone.

## AAM

The `AAM` instruction leaves `OF`, `AF` and `CF` undefined. The V30 clears all three.

What happens if the base is 0? In [`D4.MOO.gz`](../v1/full/core/D4.MOO.gz), test 20, `AAM 0` takes `AX` from `E2CFh` to `FFCFh`. There is no divide exception. `AH` is set to `FFh`, `AL` retains its original value, and `SF`, `ZF` and `PF` reflect `AL` as usual.

## AAD

The `AAD` instruction also leaves `OF`, `AF` and `CF` undefined.

All three flags are set as for the final byte addition. The curious thing about [the V30's implementation of `AAD`](https://github.com/dbalsom/x86_microcode/blob/1ced423082b10611452aac6c81d9b75ebe0486a6/v20/v30_disassembly.txt#L295-L302) is that it reads the immediate byte and then proceeds to multiply by 10 regardless of what it read. Go figure.

```plaintext
T = (AH * 10) & 0xFF
RESULT = (AL + T) & 0xFF
```

Calculate the flags as for `ADD AL,T`, using the original `AL`. For example, [`D5.MOO.gz`](../v1/full/core/D5.MOO.gz), test 28 also starts with `AX = E2CFh`. Executing `AAD 0` adds `D4h` to `CFh`, giving `A3h` with both `AF` and `CF` set.

## MUL / IMUL

`MUL` and `IMUL` leave `SF`, `ZF`, `AF` and `PF` undefined.

`MUL` is easy. The V30 leaves all four flags alone. You need only set or clear `CF` and `OF` according to whether the high half of the product is nonzero.

`IMUL` is a little more interesting. Take the low half of the product and add it to itself, using the operand size of the multiply. This gives you the four undefined flags.

| Operand size | LOW                              | MASK     |
| ------------ | -------------------------------- | -------- |
| Byte         | `AL`                             | `0xFF`   |
| Word         | `AX` or the destination register | `0xFFFF` |

```plaintext
T  = (LOW + LOW) & MASK
SF = MSB(T)
ZF = (T == 0)
AF = (LOW & 0x08) != 0
PF = EVEN_PARITY(T & 0xFF)
```

Why double the result? Have a look at the [multiply microcode](https://github.com/dbalsom/x86_microcode/blob/1ced423082b10611452aac6c81d9b75ebe0486a6/v20/v30_disassembly.txt#L515-L522). Doubling the low half gets its sign bit into the carry. The following `ADC` adds that carry to the high half to see if the product fits in the low half. The first addition writes the arithmetic flags. The second supplies the zero test used to set or clear `CF` and `OF`.

This gives us the rather odd situation where multiplying two nonzero numbers can set the zero flag. Compare [`F6.5.MOO.gz`](../v1/full/core/F6.5.MOO.gz), test 5002 and [`F6.5.MOO.gz`](../v1/full/core/F6.5.MOO.gz), test 5003.

| Test | Operation   | Product | Doubled AL | ZF  | CF and OF |
| ---: | ----------- | ------- | ---------- | --- | --------- |
| 5002 | −128 × 1    | `FF80h` | `00h`      | 1   | 0         |
| 5003 | −128 × (−1) | `0080h` | `00h`      | 1   | 1         |

The same rule works for the immediate forms of `IMUL`, opcodes `69` and `6B`. In this case you already have `LOW` in the destination register.

A `REP` prefix has no effect on the result of `MUL` or `IMUL` on the V30.

## DIV / IDIV

`DIV` and `IDIV` leave `OF`, `SF`, `ZF`, `AF`, `PF` and `CF` undefined.

If you've been through the exercise of reproducing the 8086's undefined flags for division, I have some good news for you. On the V30 you can use your host's division instruction. There's no need to reproduce the division loop to get the flags right.

Unlike the 8086, a `REP` prefix has no effect on the result of `DIV` or `IDIV` on the V30.

### DIV

Before doing the division, the V30 [compares the high half of the dividend with the divisor](https://github.com/dbalsom/x86_microcode/blob/1ced423082b10611452aac6c81d9b75ebe0486a6/v20/v30_disassembly.txt#L395-L409). For a byte division this amounts to `CMP AH,r/m8`. For a word division it's `CMP DX,r/m16`.

If the high half is greater than or equal to the divisor, the quotient won't fit and the V30 takes interrupt 0. This conveniently catches division by zero as well.

That one comparison gives you all six arithmetic flags, **even when the division succeeds**. So a successful `DIV` always sets `CF`. A divide error clears it.

For example, [`F6.6.MOO.gz`](../v1/full/core/F6.6.MOO.gz), test 5001 divides `00FFh` by 1. The quotient is `FFh` and the remainder is zero. The flags are those of `00h - 01h`. In the very next test the dividend is `0100h`. The comparison is now `01h - 01h`, so `ZF` and `PF` are set in the `FLAGS` word pushed by interrupt 0.

### IDIV

For signed division there are [two opportunities to take interrupt 0](https://github.com/dbalsom/x86_microcode/blob/1ced423082b10611452aac6c81d9b75ebe0486a6/v20/v30_disassembly.txt#L411-L442).

First take the absolute values of the dividend and divisor. Compare the high half of the **absolute value of the dividend** with the absolute value of the divisor. You'll want to take the absolute value of the entire dividend before splitting it into halves. If this comparison fails, the flags pushed on the stack are the flags from the comparison, just as for `DIV`.

If the comparison succeeds, divide the two magnitudes. The V30 sets `SF`, `ZF` and `PF` from the unsigned quotient and clears `OF`, `AF` and `CF`. It then checks the sign bit of the quotient. If set, the V30 takes interrupt 0 with these new flags.

This second check rules out a quotient of −128 for byte division or −32768 for word division, even though both numbers are perfectly representable. You can see this in [`F6.7.MOO.gz`](../v1/full/core/F6.7.MOO.gz), test 5003 and [`F7.7.MOO.gz`](../v1/full/core/F7.7.MOO.gz), test 5003. The byte test pushes `F282h` and the word test pushes `F286h`. The difference is parity. The low byte of `80h` has odd parity and the low byte of `8000h` has even parity.

On successful division the V30 applies the signs to the quotient and remainder without updating the flags again. So a successful `IDIV` always clears `SF`, even if the quotient is negative. Remember to calculate parity from the low byte of the quotient **before** negating it.

### Reference Implementation in Python

This example reproduces the arithmetic results and all six arithmetic flags in the 20,078 `DIV` and `IDIV` tests in [v1/full/core](../v1/full/core/), including the flags pushed on all 11,019 divide errors.

- Use `width=8` with the dividend in `AX`, or `width=16` with the dividend in `DX:AX`.
- Pass the dividend and the original `r/m` divisor as unsigned integers.
- Set `signed=False` for `DIV` and `signed=True` for `IDIV`.

The function returns `(outcome, quotient, remainder, flags)`. On success, `outcome` is `"ok"`. The quotient and remainder are register bit patterns, ready to write to `AL` and `AH` for byte division or `AX` and `DX` for word division.

On a divide error, both results are `None`. Leave the operand registers alone. `"initial INT0"` indicates that the first comparison failed. `"quotient INT0"` indicates that the unsigned quotient failed the sign-bit check.

For all three outcomes, merge the six arithmetic bits into `FLAGS` with `(old_flags & ~STATUS) | flags`. On an exception, do this **before** pushing `FLAGS`. The `EXCP` chunk gives you the physical address of the saved word. If you're masking undefined flags, remember to apply the test's mask to that word when comparing memory, too.

```python
CF, PF, AF, ZF, SF, OF = 0x001, 0x004, 0x010, 0x040, 0x080, 0x800
STATUS = CF | PF | AF | ZF | SF | OF

def szp_flags(value, width):
    """SF and ZF use the whole operand. PF uses just the low byte."""
    flags = SF if value & (1 << (width - 1)) else 0
    if value == 0:
        flags |= ZF
    if (value & 0xff).bit_count() % 2 == 0:
        flags |= PF
    return flags

def sub_flags(a, b, width):
    """The six arithmetic flags from a width-bit SUB a,b."""
    sign = 1 << (width - 1)
    result = (a - b) & (2 * sign - 1)
    flags = szp_flags(result, width)
    if a < b:
        flags |= CF
    if (a ^ b ^ result) & 0x10:
        flags |= AF
    if (a ^ b) & (a ^ result) & sign:
        flags |= OF
    return flags

def div_v30(width, dividend, divisor, *, signed):
    """Return (outcome, quotient, remainder, flags) from register bit patterns."""
    if width not in (8, 16):
        raise ValueError("expected an 8- or 16-bit divisor")
    radix = 1 << width
    sign = radix >> 1
    if not 0 <= dividend < radix * radix or not 0 <= divisor < radix:
        raise ValueError("expected a double-width dividend and a single-width divisor")

    if signed:
        dividend_negative = bool(dividend & (sign << width))
        divisor_negative = bool(divisor & sign)
        if dividend_negative:
            dividend = radix * radix - dividend
        if divisor_negative:
            divisor = radix - divisor

    high = dividend >> width
    flags = sub_flags(high, divisor, width)
    if high >= divisor:  # Includes division by zero.
        return "initial INT0", None, None, flags

    quotient, remainder = divmod(dividend, divisor)
    if signed:
        flags = szp_flags(quotient, width)
        if quotient >= sign:
            return "quotient INT0", None, None, flags
        if dividend_negative != divisor_negative:
            quotient = (-quotient) & (radix - 1)
        if dividend_negative:
            remainder = (-remainder) & (radix - 1)

    return "ok", quotient, remainder, flags
```

## TEST1

The V30 gives us a few more instructions to worry about. Let's start with the simplest one.

`TEST1` tests a single bit of a byte or word operand. You can get all the flags right by treating it as a `TEST` with a single bit set in the mask.

```plaintext
BIT = INDEX & (WIDTH - 1)
T   = OPERAND & (1 << BIT)
```

`WIDTH` is 8 or 16 and `INDEX` is either `CL` or the immediate byte. Calculate `SF`, `ZF` and `PF` from `T` as usual. Clear `OF`, `AF` and `CF`.

It might seem that `PF` should always agree with `ZF`. For a byte operand it does. Now consider [`0F19.MOO.gz`](../v1/full/core/0F19.MOO.gz), test 15, `TEST1 AX,0EBh`, with `AX = 2AF2h`. We're testing bit 11, which is set. The result of the `AND` is `0800h`. `ZF` is clear, but the low byte is zero, so `PF` is set.

There's a small difference in the test masks here. The `CL` forms leave `SF`, `AF` and `PF` undefined. The immediate forms mask only `SF` and `PF`. `TEST1` always clears `AF`.

The other single-bit instructions, `CLR1`, `SET1` and `NOT1`, leave the flags alone.

## ADD4S, SUB4S, CMP4S

These instructions leave `OF`, `SF`, `AF` and `PF` undefined.

After going to all the trouble of adding or subtracting two strings of packed BCD digits, you might wonder which byte of the result you should use to calculate parity. As it turns out, you don't need any of them.

Once you've calculated the final carry or borrow and the zero flag for the entire string, the remaining flags are quite simple.

```plaintext
OF = 0
SF = CF
AF = CF
PF = ZF
```

In fact, we see only three combinations of the six arithmetic flags in all 15,036 core tests.

| CF  | ZF  | OF  | SF  | AF  | PF  | Tests |
| --- | --- | --- | --- | --- | --- | ----: |
| 0   | 0   | 0   | 0   | 0   | 0   | 4,751 |
| 0   | 1   | 0   | 0   | 0   | 1   | 1,082 |
| 1   | 0   | 0   | 1   | 1   | 0   | 9,203 |

The [last few words of the decimal string routine](https://github.com/dbalsom/x86_microcode/blob/1ced423082b10611452aac6c81d9b75ebe0486a6/v20/v30_disassembly.txt#L727-L738) are worth a look. There's one more write to the flags at `2DBh`, after the last byte has been adjusted.

## BINS, BEXT

NEC calls these instructions `INS` and `EXT`. I'll use the names `BINS` and `BEXT` used in the test index, which saves us some confusion with the port input string instructions. NEC just liked renaming stuff, probably trying to avoid getting sued by Intel, but they got sued anyway, so it's annoying for no benefit.

All six arithmetic flags are undefined. Here again, a single comparison will give us all six flags.

Let `P` be the starting bit position and `L` the value of the length operand. Both are in the range 0 through 15 in these tests. Remember that a length operand of 0 specifies a field **one bit long**.

| Instruction | Calculate flags as for | ZF is set when   |
| ----------- | ---------------------- | ---------------- |
| `BINS`      | `15 - (P + L + 1)`     | `P + L + 1 = 15` |
| `BEXT`      | `15 - (P + L)`         | `P + L + 1 = 16` |

Use the unmasked sum in the subtraction. You can use the `sub_flags` function above with a width of 16. The resulting `OF` and `AF` are always clear for these inputs.

That difference of one is intentional. Suppose we have a one-bit field starting at bit 15. For `BINS` the subtraction is `15 - 16`, setting `CF` and `SF`. For `BEXT` it's `15 - 15`, setting `ZF`. Both results have even parity.

There's one last wrinkle. [`BEXT` uses `AX` as a temporary](bext.md). Read the length operand first. The V30 writes `15 - L` to `AX` **before** reading the position operand. If the position register is `AL`, use `P = 15 - L`. If it's `AH`, use `P = 0`. This applies to both the register and immediate length forms.
