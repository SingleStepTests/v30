# Handling V30 `BEXT` Operand Overlap

`BEXT` (NEC's `EXT`, opcodes `0F33` and `0F3B`) uses `AX` as temporary storage. Updating the first operand can overwrite that temporary when the operand is `AL` or `AH`. For `BEXT AH,0Eh`, the temporary changes from `0001h` to `0F01h`, producing a **3,841-count internal shift** and roughly 3,900 clocks. 

See the [V30 microcode, words 2F8h–313h](https://github.com/dbalsom/x86_microcode/blob/main/v20/v30_disassembly.txt#L763-L790).

If you're writing an instruction-stepped implementation, you can calculate the result directly. You must preserve the operand access order: read the length **before** calling this function, but read the position **after** its first AX write.

```python
def bext_v30(regs, position_reg, length_code, read16):
    """Update data registers; return the second internal shift count.

    regs: lowercase 16-bit register dictionary.
    position_reg: ModR/M r/m field (AL, CL, DL, BL, AH, CH, DH, BH).
    length_code: original second operand, 0..15 means 1..16 bits.
    read16(offset): read a word using the selected source segment.
    """
    if not 0 <= position_reg <= 7 or not 0 <= length_code <= 15:
        raise ValueError("requires register form and a 0..15 length code")
    
    name = ("ax", "cx", "dx", "bx")[position_reg & 3]
    shift = 8 if position_reg & 4 else 0
    
    if ((regs[name] >> shift) & 255) > 15:
        raise ValueError("initial position must have its high nibble clear")

    regs["ax"] = 15 - length_code
    data = read16(regs["si"])

    position = (regs[name] >> shift) & 255  # Read AFTER the AX write.
    end = position + length_code + 1
    
    if end >= 16:
        regs["si"] = (regs["si"] + 2) & 0xFFFF
    
    if end > 16:
        data |= read16(regs["si"]) << 16

    regs[name] = (regs[name] & ~(255 << shift)) | ((end & 15) << shift)
    count = regs["ax"]  # AH/AL overlap may have changed this temporary.
    alignment = 16 - end
    aligned = (data << alignment if alignment >= 0 else data >> -alignment) & 0xFFFF
    regs["ax"] = 0 if count >= 16 else aligned >> count
    
    return count


# BEXT AH,0Eh: the large shift clears AX; SI does not advance.
r = {"ax": 0x0300, "si": 0x1000}
assert bext_v30(r, 4, 0x0E, lambda offset: 0xBEEF) == 3841
assert r == {"ax": 0, "si": 0x1000}

# BEXT AH,0Fh: the second shift count is zero; read the full word.
r = {"ax": 0x0300, "si": 0x1000}
assert bext_v30(r, 4, 0x0F, lambda offset: 0xBEEF) == 0
assert r == {"ax": 0xBEEF, "si": 0x1002}
```

The caller must supply the decoded register/immediate length value and a `read16` callback bound to `DS` (or the effective segment override). The callback must wrap each byte's offset to 16 bits and its physical address to 20 bits. For register lengths, snapshot the value before this function modifies AX, including when the length register is AL or AH.

This models register/data effects for register encodings with operand high nibbles clear. It leaves `IP` advancement, interrupts and cycle timing to the caller; the returned count is **not a total instruction cycle count**. The six arithmetic flags are undefined and are not modeled here.

The implementation's `AX`, `SI` and byte-register results match all **10,000** tests in `v1/full/core/0F33.MOO.gz` and `0F3B.MOO.gz`, including **1,196 AH** and **1,297 AL** cases. The example is intended for V20/V30. It does not handle behavior when using invalid memory encodings.
