# General Assembler Syntax
* Each line pertains to at most one instruction or label
* Whitespace is generally ignored except for the minimal amount required to seperate parts of an instruction.
* Any characters after and including a semicolon `;` on any given line are consider to be comments

## Numeric Values
Anytime a numeric values is to be expressed, whether it be a immediate value or a memory address, it can be written in decimal, hex, or binary form  as shown here:
| Type | Syntax |
|:--|--:|
| Decimal | 124 |
| Hex | $7C |
| Hex | 0x7C |
| Binary | b01111100 |

## Instructions
In instruction a converted into byte code. I composes of a specific instruction mnemonic and an option list of arguments according to this format:
```
MNEMONIC [ARG1[,ARG2[...]]]
```

* Instruction arguments are seperated by a comma
* Instruction arguments may be either a label, a constant, or a numeric value

## Label
A label represents a specific address in the byte sequence being assembled. A label does not generate byte code on its own, but can be used as an instruction argument to specify a specific address value. A label's address value is implied by its relative location among the lines to be assembled.

A label is represented by any alphanumeric character string the immediately precedes a colon `:`. There will be only one label allowed per line.

All labels must be distinct.

## Constant
A constant is a special label that has an explicitly assigned numeric value. Constants can be placed anywhere in the assembly code, as it's value is only set by the assigned value. Assignment uses the following syntax based on the `=` sign:

```
constant_var = 10204
```

## Data
A data directive allows for explicitly set byte code. Like an instruction, its relative position in the assembly code defines its memory address, but unlike the instruction the byte code edited is directly defined in the assembly code. When paired with a label, a data directive can be used to define variables and other memory blocks.

The data directives have several forms, each indicating how much data is being defined:

| Directive | Data Size |
|:--|:-:|
|`.byte`| 1 byte |

The syntax of usage is simply the directive followed by a data value to be written. This example includes a label to be used to make the data's address usable else where in the assembly code:
```
some_variable:
    .byte $DE
    .byte $AD
    .byte $BE
    .byte $EF
```