# General Assembler Syntax
* Each line pertains to at most one instruction or label
* Whitespace is generally ignored except for the minimal amount required to seperate parts of an instruction.
* Any characters after and including a semicolon `;` on any given line are consider to be comments

## Numeric Values
Anytime a numeric values is to be expressed, whether it be a immediate value or a memory address, it can be written in decimal, hex, or binary form  as shown here:
| Type | Syntax |
|:--|--:|
| Decimal | `124` |
| Hex | `$7C` |
| Hex | `0x7C` |
| Binary | `b01111100` |
| Binary | `%01111100` |

## Instructions
In instruction a converted into byte code. I composes of a specific instruction mnemonic and an option list of arguments according to this format:
```
MNEMONIC [ARG1[,ARG2[...]]]
```

* Instruction arguments are seperated by a comma
* Instruction argument supported types are configured in the [Instruction Set Configuration File](https://github.com/michaelkamprath/bespokeasm/wiki/Instruction-Set-Configuration-File#instructions).

## Label
A label represents a specific address in the byte sequence being assembled. A label does not generate byte code on its own, but can be used as an instruction argument to specify a specific address value. A label's address value is implied by its relative location among the lines to be assembled.

A label is represented by any alphanumeric character string the immediately precedes a colon `:`. There will be only one label allowed per line.

All labels must be distinct.

## Constant
A constant is a special label that has an explicitly assigned numeric value. Constants can be placed anywhere in the assembly code, as it's value is only set by the assigned value. Assignment uses the following syntax based on the `=` sign:

```asm
constant_var = 10204
```

## Directives
Directives tell the assembler to do specific things when creating the byte code. Directives start with a period `.`. There are a few directives supported:

| Directive | Description |
|:--|:--|
| `.org X` | Resets the location counter (address) the assembler is using to address `X` |
| `.fill N, Y` | Fills the next `N` bytes with the byte value `Y` |
| `.zero N` | Shorthand for `.fill N, 0` |
| `.zerountil X` | Fills the next bytes up to and including address `X` with the value of `0`. Will emit nothing if address `X` is less than the address location of this directive. |

Also supported are data directives, described below.

### Data
A data directive allows for explicitly set byte code. Like an instruction, its relative position in the assembly code defines its memory address, but unlike the instruction the byte code edited is directly defined in the assembly code. When paired with a label, a data directive can be used to define variables and other memory blocks.

The data directives have several forms, each indicating how much data is being defined:

| Directive | Data Value Size | Data Length |
|:--|:-:|:--|
|`.byte`| 1 byte | Variable |

The syntax of usage is simply the directive followed the a data values to be written. More than one value can be provided by a comma separated list of values or labels/constants. The value assembled into the byte code will be masked by the data value size of the directive.

The `.byte` directive can be used to define character strings delineated by a `"` or `'`. Quotes and apostrophes within the quoted string should be escaped. The data values generated will be the ASCII values for each character in the string, terminated by a zero value (C-style strings). 

This example includes a label to be used to make the data's address usable elsewhere in the assembly code:
```asm
const_value = $BE

single_bytes:
    .byte $DE
    .byte $AD
    .byte const_value
    .byte $EF
byte_list:
    .byte $DE, 0xAD, const_value, $EF
test_str:
    .byte "It\'s a test string"
```

# Example
The following example using the instruction set for [Ben Eater's SAP-1 Breadboard CPU](https://eater.net/8bit). 
```asm
; Count by Loop
;
; For the Ben Eater SAP-1 breadboard CPU
;

zero = 0              ; constant value for 0
one = 1               ; constant value for 1

start:
  ldi zero            ; load value of 0 into A
  out                 ; display

add_loop:
  add increment       ; add current value at 0xF to A
  jc increment_step   ; increment the step if overflow
  out                 ; display
  jmp add_loop        ; loop

increment_step:
  lda increment       ; load current increment value
  add one_value       ; add 1 to increment value
  jc restart_loops    ; if it overflows, just reset everything
  sta increment       ; save updated increment value
  jmp start           ; restart counting

restart_loops:
  ldi one             ; load the value of 1 into register A
  sta increment       ; reset the increment value to 1
  jmp start           ; restart counting

one_value:
  .byte 1             ; 1 value needed for incrementing the increment value

increment:
  .byte 1             ; storage for the current increment value
```