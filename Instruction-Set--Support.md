## Supported Instructions
Basm is currently a 64 bit only assembler and therefore can only assemble instructions that are valid in 64 bit mode. 

Basm currently supports almost all 64-bit instructions documented in the July 2026 Instruction Set A–Z manual, with the exception of AVX-512, AVX10, and APX instructions. Approximately 50 other instructions documented in the manual are not yet implemented.

> [!NOTE]  
> I have plans to add both AVX512 and APX instructions at some point. Since all AVX512 and some APX instructions rely on the EVEX instruction prefix, these instructions take a lot of extra work in both the front end and back end to get working properly. This combined with the fact that very few cpus support them is the reason for their lack of support.

## Unsupported Instructions
Besides instructions encoded using the EVEX prefix and general APX instructions, there are roughly 50 instructions that Basm currently cannot assemble.

For most of these instructions, the reason for their lack of support is that their operand requirements have not yet been fully determined. Many of these instructions use unusual or highly specialized operand forms and are rarely encountered in typical assembly programs. As a result, implementing support for them has not yet been a priority.

> [!WARNING]  
> Since instructions are automatically extracted from the Intel Instruction Set Reference, there may be instances where extraction silently failed for an instruction and is therefore not documented. It also means that Basm doesn't support instructions not found in the Intel Reference (i.e AMD specific instructions).

### MIB Operand
`BNDLDX` and `BNDSTX` both require a special operand that requires the memory operand to contain an SIB address. Several extra checks would have had to be done here to ensure its a proper SIB address and if its not make it into one if possible. I didn't think this was worth it considering the BND instructions were deprecated shortly after being introduced because they were so inefficient.

### Far Pointers
Some instructions accept memory operands containing far pointers, represented by m16:16, m16:32, and m16:64. These operands consist of a 16-bit segment selector followed by an offset of the specified size.

Basm does not currently provide syntax for explicitly specifying a far pointer memory operand. Supporting these operands would likely require introducing a far operand modifier, such as far [mem], and adding the corresponding handling to the operand parser.

This is currently a low-priority feature because far pointers and far control transfers are rarely used in 64-bit code.

This affects some variants of `JMP`, `CALL`, `LSS`, `LFS`, and `LGS` instructions.

### VSIB Addressing
The only non-EVEX instructions that use VSIB addressing are the VGATHER instructions.

Basm does not currently implement VSIB addressing as a separate addressing mode because it would only be required for these 16 instructions. Since VSIB addressing will also be required when EVEX instructions are implemented, support for these instructions will be added alongside EVEX support rather than introducing a separate addressing mode for them now.

### Some Tile Instructions
`TILELOAD`, `TILELOADDT1`, `TILESTORED`, and `TILEZERO`. Somewhat similar to the bounds instruction above, some of these instructions require sib encoding or even special modrm encoding that is not supported yet.

### Other
- `LGDT`
- `LIDT`
- `MOVDIR64B`
- `UMONITOR`
- `HRESET`