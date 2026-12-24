# General Assembler Syntax
The general syntax for a line of assembly code is one of the following forms:

```asm
{label:} instruction {operands} {; comment}

constant_assignment {; comment}

directive {; comment}

{directive} label: {; comment}

{label:} data_directive {data_value} {; comment}

; {comment}
```

Items in curly braces `{..}` are optional.

Additional notes:

* Comments are prefixed with a semicolon `;`. Any characters after and including the first semicolon on a line are considered comments.
* Each line may contain multiple instructions, labels, or directives, with these limitations:
    * Only one line comment is recognized per line.
    * Instructions can only be followed by other instructions or a line comment.
    * Preprocessor directives cannot share a line with any instruction, label, or other directive.

> [!TIP]
> While multiple instructions per line are syntactically allowed, this is generally discouraged — it makes code harder to debug and produces less precise error messages.
* Instruction mnemonics may include configured [decorators](#decorators) as part of the mnemonic itself. Decorated mnemonic forms must remain adjacent to the root mnemonic with no whitespace, for example `m+`, `m-`, or `++inc`.
* Whitespace is generally ignored except where needed to separate parts of a line. Indentation can be used for readability with no impact on assembled code.
* There is no explicit limit on line length.
* File extensions are not interpreted by the compiler, but are used for syntax highlighting if supported by your editor. See [Installing Language Extensions](https://github.com/michaelkamprath/bespokeasm/wiki/Installation-and-Usage#installing-language-extensions) for more information.


## Numeric Literals
Numeric literals, whether immediate values or memory addresses, can be written in decimal, hexadecimal, octal, binary, or as single character ordinal values:

| Type | Syntax |
|:--|--:|
| Decimal | `124` |
| Hex | `$7C` |
| Hex | `0x7C` |
| Hex | `7CH` |
| Octal | `0o174` |
| Octal | `174Q` or `174O` |
| Binary | `b01111100` |
| Binary | `%01111100` |
| Binary | `01111100B` |
| Character Ordinal | `'\|'` |

By default, unprefixed numeric literals are interpreted as decimal. An instruction set can override this with [`general.default_numeric_base`](./Instruction-Set-Configuration-File#general), which changes only bare, unprefixed numeric tokens in that ISA's source language:

* `hex` / `hexadecimal` / `base16` allows literals like `f`, `1F`, or `face`
* `octal` / `base8` allows literals like `17`
* `binary` / `base2` allows literals like `1010`

Prefixed and otherwise explicit forms keep their meaning regardless of this setting, including `$7C`, `0x7C`, `7CH`, `0o174`, `174Q`, `b01111100`, `%01111100`, and character ordinals like `'A'`. The exception is the `B` suffix: `B` is a hex digit, so in hex mode `1010B` is the hex number `$1010B`.

When a bare token could be read either as a symbol or as a literal in the configured base, a defined label or constant wins. For example, in hex mode `face` resolves to the symbol `face` if it exists; only otherwise is it interpreted as `0xFACE`.

To keep operand parsing readable, ISA configurations that opt into a non-decimal default base may not define ISA-level source identifiers that would also be valid bare literals in that base. This includes register names, predefined constant names, predefined data labels, and predefined preprocessor symbols. For example, hex mode cannot use a register named `b` or a predefined constant named `face`.

### Numeric Expressions

Numeric expressions that can be resolved at compile time are supported. A numeric expression can include numeric literals, address labels, constant labels, or numeric operators. Supported operators:

| Operator | Description | Comment |
|:-:|:--|:--|
| `+` | Addition | |
| `-` | Subtraction | If there is no value to the left of the operator, it negates the single term to its right: `-1+2` is `1`. |
| `~` | Bit-wise complement | Applies to the single term to its right. The result is negative (`~$0F` is `-16`), so mask it for an unsigned value: `~$0F & $FF` is `$F0`. |
| `*` | Multiply | Where a value is expected, `*` may instead be the [current address](#current-address). |
| `/` | Divide | |
| `%` | Modulo | Should be surrounded by whitespace to avoid confusion with binary numbers. |
| `&` | Bit-wise AND | |
| `\|` | Bit-wise OR | |
| `^` | Bit-wise XOR | |
| `>>` | Right shift | Shifts the bits of the value left of the operator right the number of times given by the value right of the operator. |
| `<<` | Left shift | Shifts the bits of the value left of the operator left the number of times given by the value right of the operator. |
| `BYTEx(..)` | Byte value | Returns the value of the `x`-th byte of the expression contained in parenthesis. The `x` can only be a single digit, so `BYTE0(..)` through `BYTE9(..)` are allowed. Uses 0-based indexing where 0 is least significant byte regardless of endian setting. |
| `LSB(..)` | LSB | Equivalent to `BYTE0(..)` |
| `<` and `>` | Low and high word | The low word of a value and the word above it; with 8-bit words, the same as `BYTE0(..)` and `BYTE1(..)`. See [Low and High Operators](#low-and-high-operators). |
| `COUNTER(name)` | Flow-counter value | When the ISA enables flow counters and `name` is actively tracked, returns its current scalar value before the effect of the instruction containing the expression. It is allowed in fixed-width instruction operands, fixed-size data values, and flow directives such as `#assert`, `#set`, and `#resume`. |
| `COORDINATE(name, offset)` | Flow-counter coordinate | Identifies the physical position addressed as `name + offset` at the declaration point. It is valid only as the complete right-hand side of a `:=` counter-coordinate declaration. |
| `coordinate` (bare reference) | Current coordinate offset | A bare reference to a symbol previously declared with `:= COORDINATE(...)` returns its current offset from the active scalar counter. A name not declared with `:=` stays an ordinary label or constant. |
| `(..)` | Grouping | Parentheses must be paired. |

Note that numeric expressions are not the same thing as an offset for a register indirect [addressing mode](#addressing-modes), though the offset value can be expressed as a numeric expression.

### Low and High Operators
If the instruction set enables [`low_high_operators`](./Instruction-Set-Configuration-File#general), `<` gives the low word of a value and `>` gives the word above it. With 8-bit words they are the low and high byte, the same as `BYTE0(..)` and `BYTE1(..)`: `<$1234` is `$34` and `>$1234` is `$12`. With 16-bit words, `<$12345678` is `$5678` and `>$12345678` is `$1234`.

How much of an expression `<` and `>` apply to depends on how the instruction set configures `low_high_operators`. Some instruction sets apply them to the single term that follows, like `~`, and allow them before any term. Others apply them to everything after the operator, up to the end of the expression or its enclosing parenthesis, and allow them only at the start of an expression or a parenthesis, optionally after `~` or `-`.

Example:

```asm
.byte <table+1
```

Some instruction sets read this as `(<table)+1`, and others as `<(table+1)`. The two give different values only when adding to the low byte carries, as when `table` is `$12FF`. Writing the parentheses, as in `<(table+1)` or `(<table)+1`, gives the same value under both readings.

### Current Address
If the instruction set enables [`current_address`](./Instruction-Set-Configuration-File#general), `*` is the current address where a value is expected, and multiplication elsewhere, so `* * 2` is twice the current address.

* In a data value, `*` is the address of the value being written, so `.2byte *, *` writes two different addresses.
* In an instruction operand, `*` is either the address of the instruction's first word or the address of the operand's own words, depending on how the instruction set configures `current_address`.
* `*` is an error in constants, directives such as `.org`, and preprocessor conditions. Use a label there.

Example:

```asm
loop:   jmp *           ; jump to the current address
table:  .2byte *, *+2   ; two addresses
```

Whether `jmp *` jumps to `loop` depends on the instruction set definition. Some instruction sets use the instruction's first word, so the jump target is `loop`, while others use the address of the operand, so the target is `loop+1` on an instruction set with a one-word opcode.

### Single Character Ordinals
The ASCII value of a single character may be used as an integer anywhere a numeric expression is allowed. Indicate a character ordinal by bounding the character with single quotes `'`. This does not work for multiple characters, nor with double quotes `"`.

## Labels
A label is a symbol resolved at compile time to a specific numeric value. BespokeASM uses one canonical ASCII symbol-name grammar for address labels, constants, operand labels, and flow-counter coordinates:

* A global name begins with a letter and continues with letters, digits, or underscores, such as `loop`, `value_2`, or `A`.
* A file-scoped name begins with exactly one underscore and has at least one following letter, digit, or underscore, such as `_helper` or `_2`.
* A local name begins with a period and has at least one following letter, digit, or underscore, such as `.loop` or `.1`.

A bare `_` or `.`, a name beginning with two underscores, a global name beginning with a number, punctuation other than the scope prefix, and non-ASCII letters are invalid. Symbol names are case-sensitive. Directive names are not reserved, because a directive is always written with its `.` or `#`: `entry:`, `error:` and `org:` are labels. Expression functions such as `LSB`, `BYTE0` and `COUNTER` are functions only when written as a call, `NAME(..)`, so a symbol may have the same name: with a constant `LSB`, `LSB(table)` is still the function and `lda LSB` is the constant. Address labels, constants, and operand labels cannot share a name with a register label.

### Label Types
#### Address Label
An address label represents a specific address in the byte sequence being assembled. It does not generate byte code on its own, but can be used as an instruction argument. The address is implied by its position in the code.

An address-label definition is a valid symbol name immediately followed by a colon `:`. Only one label is allowed per line, but a label can be followed by a directive or instruction on the same line. For example:
```asm
a_label: .byte $22        ; directive on same line as label
```

#### Constant Label
A constant is a special label with an explicitly assigned numeric value. Constants can be placed anywhere in the code. Assignment uses `=` or `EQU`:

```asm
constant_var = 10204
constant_var EQU 10204
```

Constants may be assigned either numeric literals or any numeric expression resolvable at compile time (including other labels). Constants use the same global, file, local, and named-scope rules as address labels.

#### Register Labels
A register label is defined in the [instruction set configuration file](./Instruction-Set-Configuration-File). It represents hardware registers in instruction operands. Address and constant labels cannot use a string declared as a register label.

#### Operand Labels
An operand label defines a label on the emitted argument bytes of an instruction operand. The operand label syntax is `@name:` and it must be attached to the operand expression. This label is useful for self-modifying code, enabling code elsewhere to be able to modefy the operand value and a given instruction operates on.

Supported operand types for operand labels are:
* `numeric`
* `indirect_numeric`
* `deferred_numeric`
* `address`
* `relative_address`

Operand label placement must match the operand syntax:
```asm
; numeric / address / relative_address (bare form)
MNEMONIC @label: expr

; indirect_numeric
MNEMONIC [@label: expr]

; deferred_numeric
MNEMONIC [[@label: expr]]

; relative_address (enclosed form when configured, as with braces)
MNEMONIC {@label: expr}
```

For the `:` separator, both `@lbl:expr` and `@lbl: expr` are accepted. Whitespace is optional between the colon `:` and the operand value, but not allowed between the operand-label name and the colon (for example, `@lbl : expr` is invalid).

Operand-label semantics:
* The operand label points to the first emitted word/byte position of that operand's encoded argument bytes.
* For `indirect_numeric` and `deferred_numeric`, the label points to the encoded pointer value bytes (not runtime dereferenced data).
* For `relative_address`, the label points to encoded relative offset bytes (not an absolute target address).
* Operand labels follow the same scope rules as other labels, including prefix behavior for local (`.`), file (`_`), and named-scope prefixes.
* Duplicate labels follow the same duplicate-label error behavior as other labels.

Rules and constraints:
* Exactly one operand label is allowed per operand.
* Multiple operand labels are allowed in one instruction only when each label is on a different operand.
* Operand label annotation and operand expression must be on the same physical source line.
* Operand labels are invalid on operand types other than `numeric`, `indirect_numeric`, `deferred_numeric`, `indirect_indexed_numeric`, `address`, and `relative_address`.
* Operand labels are not supported in instruction macros, either in macro definitions or in macro invocations.
* Operand labels are invalid on operands that emit no argument bytes.
* Operand labels are invalid when the annotated argument bytes are not word-aligned or are not word-full.
* Operand values are still required; operand labels annotate emitted argument bytes and do not infer values.
* Label addresses follow final emitted argument order, including `reverse_argument_order` behavior.

Examples:
```asm
; Wrapped operand example (indirect_numeric)
LDA [@ptr_arg: table_base + 2]

; Multi-operand example (one label per operand)
MOV @dst_arg: target_addr, [@src_ptr: source_addr]
```

### Label Scope
Both address labels and constant labels can be defined to be applicable only in a given scope. A scope defines to what extent a label is visible and usable by other lines of code. The allowed scopes are:

* **Global** - Visible everywhere. These labels are not prefixed with a `.` or `_`.
* **Named** - User-defined scopes with custom prefixes that can be shared across files. See [Named Label Scopes](#named-label-scopes).
* **File** - Visible only in the same file. Use a leading `_` to indicate file scope.
* **Local** - Visible only between two non-local labels in the same file, or between a non-local label and an `.org` directive, or between a non-local label and the end of file. Use a leading `.` to indicate local scope.
  * Local labels cannot be defined before the first non-local label or between a `.org` and a non-local label.


**Scope Precedence:** When resolving symbols, BespokeASM follows this precedence order:
1. Local scope (`.` prefix)
2. Named scopes in reverse activation order (uses named scope's defined prefix)
3. File scope (`_` prefix)
4. Global scope (no prefix)

#### Named Label Scopes
Named label scopes allow you to create custom symbol namespaces with user-defined prefixes. This is useful for organizing symbols in libraries and larger projects, making them accessible across multiple files.

##### Creating a Named Scope
The syntax for creating a new named label scope is:
```asm
#create-scope "scope-name" prefix="prefix_"
```
Where:
* `scope-name`: The name of the scope being created. This name may not contain white space. Using the same `scope-name` across multiple `#create-scope` statements in the same compilation is considered to be an error.
* `prefix`: The string that symbols need to be prefixed with to be included in the namespace. The `prefix=...` parameter is optional. If not included, the prefix value defaults to the underscore character (`_`). Named scopes with `_` prefix take precedence over built-in file scope. Scope prefixes cannot start with `.` to avoid confusion with local scope.

When this directive is encountered in compilation, the named scope is also activated as if the `#use-scope` directive was used.

> [!IMPORTANT]
> Labels and constants can only be **created into** a named scope in the same file where that named scope was created. This restriction allows libraries to control their namespace. If a different file activates the named scope and defines a label with that scope's prefix, the label will fall back to the normal scope hierarchy (global, file, or local scope) instead of being added to the named scope. Labels already in the named scope can still be **referenced** from any file that activates that scope.

##### Using a Named Scope
In order to activate a named label scope to be used in the current compilation file, the following syntax is used:
```asm
#use-scope "scope-name"
```
When `#use-scope` is encountered in compilation, then labels in the identified named label space are resolved on subsequent code lines until the named label space is deactivated or the end of the file. Name label space activation is valid only in the current file and does not project into any files loaded using `#include`.

**Forward References:** Named scopes can be activated with `#use-scope` **before** they are created with `#create-scope`. This is intentional and enables flexible library workflows where a main file can declare its dependencies at the top, then include library files that define those scopes later. The assembler will validate that all used scopes are eventually defined during compilation.

##### Deactivating a Named Scope
```asm
#deactivate-scope "scope-name"
```


##### Examples

**Basic Usage:**
```asm
; Define a graphics scope
#create-scope "graphics" prefix="gfx_"
#use-scope "graphics"

gfx_screen_width: .2byte 320    ; Goes to graphics named scope
global_config: .byte 100        ; Goes to global scope (no matching prefix)
_file_local: .byte 0            ; Goes to file scope (no matching prefix)

; Named scopes can be shared across files via #include
```

**File Restriction Example:**
```asm
; === library.asm ===
#create-scope "mylib" prefix="lib_"

lib_init: .byte 1               ; Creates label in mylib named scope
lib_version: .byte 2            ; Creates label in mylib named scope

; === main.asm ===
#use-scope "mylib"              ; Activate the scope for resolution
#include "library.asm"

; Can reference library labels
jmp lib_init                    ; Works! Resolves to label in mylib scope

; But cannot create labels into the library's scope
lib_custom: .byte 3             ; Does NOT go to mylib scope!
                                ; Falls back to global scope instead
```

**Underscore Prefix for Exporting Internal Symbols:**
```asm
; === mathlib.asm ===
; Use underscore prefix to "export" what would normally be file-local symbols
#create-scope "mathlib" prefix="_"

_multiply: .byte 100            ; Goes to mathlib named scope (not file scope!)
_divide: .byte 200              ; Goes to mathlib named scope (not file scope!)
_internal_flag: .byte 0         ; Also goes to mathlib named scope

; === main.asm ===
#use-scope "mathlib"            ; Activate mathlib scope
#include "mathlib.asm"

; Can now reference these "exported" symbols
call _multiply                  ; Works! Resolves from mathlib named scope
call _divide                    ; Works! Resolves from mathlib named scope

; Note: Named scope with _ prefix takes precedence over built-in file scope
```

**Forward Reference Pattern:**
```asm
; === main.asm ===
; Declare dependencies before they're defined
#use-scope "graphics"
#use-scope "audio"

gfx_buffer: .2byte 640          ; Tries to use graphics scope (not created yet)
                                ; Falls back to global since scope not created here

#include "graphics_lib.asm"     ; This file creates the "graphics" scope
#include "audio_lib.asm"        ; This file creates the "audio" scope

; Now can reference labels from those scopes
jmp gfx_init                    ; Resolves from graphics named scope
call snd_play                   ; Resolves from audio named scope
```



## Memory Zones
A named memory zone is a contiguous address range in the ISA's address space, identified by an alphanumeric string. Additional conditions:

* A named memory zone must be completely contained by the allowed memory space of the configured ISA.
* Multiple named memory zones may overlap with each other
* When byte code is assembled, multiple byte codes assigned to the same absolute memory address is a fatal error. Muted code (`#mute`) puts no byte code in the image, so it may share addresses with other code.
* Named memory zones are a compile time construct, and are intended to only be a means to manage memory ranges and byte code memory locations in assembly code.
* Memory zones have a start and end absolute memory address. Byte code assigned to that memory zone with an absolute address outside of the memory zone's range will be an error.
* A memory zone's name cannot be also used for any label.

### Global Memory Zone
By default, a memory zone named `GLOBAL` is defined to be the full range of memory addresses allowed by the instruction set configuration file. For example, if the ISA defines a 16-bit address type, then the `GLOBAL` memory zone will be addresses `0x0000` though `0xFFFF`. 

The `GLOBAL` memory zone can be redefined in the ISA configuration to be a subset of what is permitted by the memory address bit size.

## Instructions
Instruction are converted into byte code. It is composed of a specific instruction mnemonic and an option list of operands according to this format:
```
MNEMONIC [OPERAND1[, OPERAND2[...]]]
```

* Instructions mnemonics may compose of any alphabetic character or the following special characters: `.`. The first character of an mnemonic must be a alphabetic character.
* Instruction operands are separated by a comma
* Instruction operands supported types are configured in the [Instruction Set Configuration File](./Instruction-Set-Configuration-File#instructions).
* Instruction matching is not case sensitive.


### Addressing Modes
BespokeASM supports several addressing mode notations for instruction operands, though the precise meaning of each is defined by the instruction set configuration file and the hardware that the instruction set will run on.  Explained here is the nominal application of each addressing mode notation.

| Mode | Notation | Description | Decorator Placement | Hardware Expectations |
|:-:|:-:|:--|:-:|:--|
| Immediate |`numeric_expression` or `#numeric_expression` | A constant value to be used as an operand. The constant value is indicated by a numeric expression. If the instruction set gives the operand a [`prefix`](./Instruction-Set-Configuration-File#operand-configuration-dictionary), the value is written after a `#`, as in `lda #$10`; there `lda $10` is a different addressing mode. A space after the `#` is allowed. | - | Values embedded I program byte code should be generally readable. |
| Indirect | `[numeric_expression]`, `(numeric_expression)` or `{numeric_expression}` | A value that resides at a memory address indicated by a constant value. The constant value memory address is indicated by a numeric expression. If the instruction set gives the operand an [`enclosure`](./Instruction-Set-Configuration-File#operand-configuration-dictionary) of parentheses or braces, it is written `(numeric_expression)` or `{numeric_expression}`. See [Parentheses Around an Operand](#parentheses-around-an-operand). | - | Ability to set a memory address register or similar. |
| Indirect Indexed Numeric | `[numeric_expression, index_operand]` or `[numeric_expression + index_operand]`, or the same in `( )` or `{ }` | Like **Indirect**, with an index after the numeric expression inside the enclosure, as in `($40,x)` or `[$1234 + [a+6]]`. The instruction set chooses the separator and which operands can be the index, such as a [register label](#register-labels) or an indirect register with an offset, and defines how the index combines with the value. | - | Ability to combine a register value with a constant before or after the memory access. |
|Deferred | `[[numeric_expression]]`, `((numeric_expression))` or `{{numeric_expression}}` | The numeric constant value indicated by a numeric expression represents an address at which is the value of another address  where the value of interest resides. Basically, this is a doubly dereferenced memory address. Note the use of double square brackets in the notation, or double parentheses or braces if the instruction set gives the operand an [`enclosure`](./Instruction-Set-Configuration-File#operand-configuration-dictionary) of parentheses or braces. | - | Ability to follow a doubly dereferenced memory address. |
| Register | `register_label` | The value in a specified register. The register is indicated by a [register label](#register-labels). | Adjacent to register label.</br>_e.g.:_ `a++` | Hardware registers that are generally accessible. |
| Indexed Register | `register_label + offset_operand ` | Indicates a value that is the combination of the register value and the offset operand value. The combination is nominally a sum (`+` operator). | - | Ability to combine a register value with any configured offset operand source. |
| Indirect Register | `[register_label + offset]`, `(register_label + offset)` or `{register_label + offset}` | The specified register contains a memory address where the value is. An offset can be provided which should be added to the value in the register get the memory address where the desired value is. The register is indicated by a [register label](#register-labels), and the offset is provided as a numeric expression and follows the register label with a `+` or `-` sign in between it and and the register label. The parentheses and braces forms are used where the instruction set gives the operand an [`enclosure`](./Instruction-Set-Configuration-File#operand-configuration-dictionary) of parentheses or braces. | Adjacent to square brackets.</br>_e.g.:_ `[sc+5]++` | Hardware registers that can set the memory address used to access memory devices. In order to support offsets, there should be the ability to produce a memory address by adding a value to the register value without necessarily changing the register value. |
| Indirect Indexed Register | `[register_label + offset_operand]`, `(register_label + offset_operand)` or `{register_label + offset_operand}` | Similar to **Indirect Register**, except that the offset can be set by any other addressing mode operand. When the configure offset operand is a numeric type, this behaves the same as **Indirect Register** except that the offset can only be `+` to the register, and there are no bounds checking on the value. The true value of this addressing mode is when the offset operand is configured to be **Register**, **Indirect Register** or **Indirect** value. | Adjacent to square brackets.</br>_e.g.:_ `[sc+i]++` | Similar hardware needs as **Indirect Register**, with the general ability to set the offset value from any configured offset operand source. |
| Relative Address | `numeric_expression`, `{numeric_expression}`, `(numeric_expression)` or `[numeric_expression]` | Generates a relative address offset: the difference between the expression value of this operand and an address in the current instruction. The instruction set chooses that address with [`offset_base`](./Instruction-Set-Configuration-File#operand-configuration-dictionary): the instruction's first word, its last word, or the word after it. In an instruction macro, it is the address of the instruction that has the operand, not of the macro. Useful for relative jumps or data moves. The notation is bare unless the instruction set gives the operand an [`enclosure`](./Instruction-Set-Configuration-File#operand-configuration-dictionary). |- | Should be able to do offsets against the program counter value. |

#### Parentheses Around an Operand
Brackets and braces around an operand always mean the form the instruction set gives them. Parentheses also group expressions. If the instruction set writes some of an instruction's operands in parentheses, an operand of that instruction that is wrapped wholly in parentheses is such an operand, and one wrapped in two pairs is the deferred operand where the instruction has one. Parentheses that are only part of an operand are grouping:

```asm
jmp (vector)        ; indirect
lda ($10,x)         ; indirect indexed, with the register inside
lda ($10),y         ; indirect, then register y
lda ($10+1)*2       ; a numeric expression
lda #($10)          ; an immediate value
```

Where an instruction has no operand written in parentheses, parentheses around an operand are grouping. Some instruction sets therefore treat `ldx ($10)` as `ldx $10`, while others report an error for `lda ($10)` because `lda` has indirect forms but not that one.

#### Sliced Address Operands
Some operands use the same `numeric_expression` source syntax as an immediate value, but may encode only the low bits of the resolved address. This uses the normal address operand syntax; there is no separate source-level notation for this behavior.

Depending on how the instruction set is defined, BespokeASM may also validate that the omitted high bits of the target address match the page expected by that instruction form. In practice, this is used for page-local or other "fast" address forms.

The exact rules for how sliced address operands are encoded and validated are defined by the instruction set configuration. See [Operand Configuration Dictionary](./Instruction-Set-Configuration-File#operand-configuration-dictionary).

Example:

```asm
; Suppose the opcode is emitted at $26FF and the sliced address operand byte is emitted at $2700
feq $27AA
```

Whether the example above is valid depends on the instruction set definition. Some instruction sets treat this as a valid page-local target because the operand byte is fetched from page `$27xx`, while others compare against the instruction's starting page `$26xx` and reject it.

In an instruction set with the [low and high operators](#low-and-high-operators), an operand written as a low part, `<expr`, is that value as given, and its page is not checked. Self-modifying code uses this for a target that is written at run time:

```asm
jump:   feq <0          ; the target's low byte is stored at jump+1 before this runs
```

#### Forms Chosen by an Address's Value
Some instruction sets have two forms of an instruction written the same way, such as a shorter form for addresses in a zero page and a longer form for any address. When the instruction set marks the shorter form with [`select_by_value`](./Instruction-Set-Configuration-File#operand-configuration-dictionary), BespokeASM uses it whenever the operand's value is in that form's memory zone, and the longer form otherwise:

```asm
lda $10         ; the short form: $10 is in the zone
lda $1234       ; the long form
lda counter     ; the short form if counter is in the zone, even if it is defined later in the source
```

BespokeASM first sizes each such instruction with its longer form, then switches an instruction to the shorter form once its value is known to be in the zone, and repeats until no instruction changes size. An instruction never switches back, so a value that moves out of the zone as code shrinks, as `$1FF - label` can, is an error. An instruction whose only form is the shorter one always uses it, and its value is checked.

#### Decorators
Addressing mode notation that supports decorators are indicted in the table above. A decorator can be used to modify an operand or even the instruction's action on the operand. The precise meaning depends on how the instruction set is configured. A prefix decorator typically indicates that the modification should occur before the instruction is executed, while a postfix decorator indicate the modification occurs after the instruction occurs. **BespokeASM** will recognize an operand with a decorator as a whole different operand than if the decorator wasn't present.

Decorators can also be attached directly to configured instruction mnemonics. In that case the decorator is part of the mnemonic token itself, not an operand. For example, if an ISA config declares a postfix `plus` mnemonic decorator for root mnemonic `m`, then `m+` is a valid mnemonic and any operand still begins only after the following whitespace:

```asm
m+
m+ 3
++inc
```

For example, consider the following two instructions:
```asm
mov [a],b
mov [a]+,b
```
A instruction set could be configured such that the first instruction means to move the value in register `b` into memory at the address indicated by register `a` (Indirect Register addressing mode), while the second instruction with the decorate could mean to move the value in register `b` into memory at the address indicated by register `a` and then increment the value in register `a` after the value copy has occurred.

Here are the decorators that **BespokeASM** supports. There specific mean is configured in the instruction set configuration.

| Decorator | Typical Meaning | Prefix | Postfix |
|:--|:--|:-:|:-:|
|`+`| Increment | ✓ |  ✓ |
|`-`| Decrement | ✓ |  ✓ |
|`++`| Increment | ✓ |  ✓ |
|`--`| Decrement | ✓ |  ✓ |
|`!`| Custom | ✓ |  ✓ |
|`@`| Custom | ✓ |  ✓ |

## Directives
Directives tell the assembler to do specific things when creating the byte code. Directives start with a period `.` or a hash `#`. 

### Bytecode Addressing
#### Memory Zone Scope
By default, code in any given source file is assembled into the `GLOBAL` memory zone. To set the current memory zone scope to something different, the following directive is used:

```asm
.memzone <memory zone name>
```

Note that the `GLOBAL` memory zone name can be used this directive. Subsequent assembly code lines will be compiled into the indicated memory zone scope until the end of the current assembly file or another directive that changes the memory zone scope. Addresses assigned to the byte code will be per the code ordering. 

Non-contiguous uses of a given memory zone scope will be compiled as if the assembly code in each use instance was concatenated together in the order processed by the assembler.

If a source file that is currently using a non-`GLOBAL` memory zone includes another source file, that included source file will be compiled into the `GLOBAL` memory zone scope per normal file processing as described above. When compilation returns to the original source file that included the additional source file, compilation will continue using the same memory zone scope that was active when the `#include` directive was processed. This means that source files must always declare any non-`GLOBAL` memory zone scope they wish to use, and such declarations only persist for the scope of that source file.

#### Relative Origin within a Memory Zone
A relative origin within a memory zone can be set with the `.org` directive:

```asm
.org <address offset value> "<memory zone name>"
```

Where `<address offset value>` is the positive offset from the start of the specific memory zone, and `<memory zone name>` is the optional name of a memory zone. The `<memory zone name>` value is denoted by quotes so as to offset it from the `<address offset value>`, especially if that was set with an expression.

As an example, if a memory zone named "variables" is defined to be the range of `0x2000` through `0x2FFF`, then:

```asm
.org 0x0100 "variables"
```

Would be the same as setting the current origin to and absolute value of `0x2100`. 

When using `GLOBAL` as the `<memory zone name>` then `<address offset value>` will be interpreted as an offset form the start of the `GLOBAL` memory zone as it would with any other named memory zone. If the `GLOBAL` memory zone has not be redefined, the net effect is the same as using `.org` with an absolute address. However, if the start address of the `GLOBAL` memory zone has been redefined in the ISA configuration file, then `<address offset value>` will be applied as an offset from the redefined start of `GLOBAL`.

The effective absolute address represented in this form of the `.org` directive is validated against the overall valid address range defined by the `GLOBAL` memory zone. If the absolute address is outside this range, then **BespokeASM** will emit an error.

#### Absolute Origin
Using the `org` direction without specifying a `<memory zone name>` will cause the `<address offset value>` to be interpreted as an absolute address.

For example:

```asm
.org $3400
```

Will set the current address to $3400. This is an absolute address value and not an offset to the `GLOBAL` memory zone.

The address represented in this form of the `.org` directive is validated against the overall valid address range defined by the `GLOBAL` memory zone. If the address is outside this range, then **BespokeASM** will emit an error.

#### Page Align
The address used for the next emitted byte code can be set to the next arbitrarily-defined page boundary, which would be an address value that is a multiple of a given number. This is done using the `.align` directive with this format:

```asm
.align <page size>
```

Where `<page size>` is an optional expression indicating the size of the page the next byte code address should align to. If the `<page size>` expression is not provided, then the page size define in the instruction set configuration will be used. An address already on a page boundary is kept.

#### Phase
Code that is copied to another address before it runs, such as a program stored in a ROM image and loaded into RAM, is assembled for the address it runs at while its bytes stay where they are in the image. The `.phase` directive does this:

```asm
.phase <address>
```

From this directive, labels and `*` see addresses starting at `<address>`, while the byte code continues at the current place in the image. `.dephase` ends the phase, and addresses continue from the current place in the image. `.org` also ends it. Like `.org`, either directive may be followed by a label on the same line: `.phase $C000 program:`.

```asm
.org $0400
image:      .2byte program, program_end-program     ; where the loader copies the program, and its size
.phase $C000
program:    jmp program                             ; assembled for $C000, stored at $0404
program_end:
.dephase
after:      .2byte *                                ; $0407
```

A `.phase` inside a phase starts a new one from the current place in the image, so several programs can be stored one after another, each assembled for the same address. A phase belongs to its memory zone, the way the zone's current address does: switching to another zone and back continues the phase. The binary image, Intel HEX and other byte outputs place the bytes in the image; listings show the address the code is assembled for.

### Bytecode
There are a few byte code generation directives supported:

| Directive | Description |
|:--|:--|
| `.fill N, Y` | Fills the next `N` words with the byte value `Y`. `Y` may be omitted, which fills with `0`. |
| `.zero N` | Shorthand for `.fill N, 0` |
| `.zerountil X` | Fills the next words up to and including address `X` with the value of `0`. Will emit nothing if address `X` is less than the address location of this directive. |

### Data Directives
A data directive allows for explicitly set byte code. Like an instruction, its relative position in the assembly code defines its memory address, but unlike the instruction the byte code edited is directly defined in the assembly code. When paired with a label, a data directive can be used to define variables and other memory blocks.

The data directives have several forms, each indicating how much data is being defined:

| Directive | Data Value Size | Data Length | Multi-Word Endianness |
|:--|:-:|:--|:--|
| `.byte` | 1 byte | Variable | N/A |
| `.2byte` | 2 bytes | Variable | Default |
| `.4byte` | 4 bytes | Variable | Default |
| `.8byte` | 8 bytes | Variable | Default |
| `.16byte` | 16 bytes | Variable | Default |
| `.cstr` | 1 byte | Variable | N/A |
| `.asciiz` | 1 byte | Variable | N/A |

The syntax of usage is simply the directive followed the a data values to be written. More than one value can be provided by a comma separated list of values or labels/constants. For `.byte`, list items may be a mix of numeric expressions and quoted strings on the same line. The value assembled into the byte code will be masked by the data value size of the directive.

The `.byte`, `.cstr`, and `.asciiz` directives can be used to define character strings delineated by a `"` or `'`. Quotes and apostrophes within the quoted string should be escaped. The data values generated will be the ASCII values for each character in the string. Python-style character escapes (e.g., `\t`, `\n`, `\x21`) can be used. Only `.byte` supports using quoted strings in a mixed comma-separated list with numeric expressions; for multi-byte directives like `.2byte`, `.4byte`, `.8byte`, and `.16byte`, each list item must be a numeric expression. The `.cstr` and `.asciiz` directives can be used only with strings and will appends a configurable byte value to the end of the string. This terminating byte value defaults to zero (`0`), but [can be configured to be a different value](https://github.com/michaelkamprath/bespokeasm/wiki/Instruction-Set-Configuration-File#general).

Adjacent quoted strings, separated only by spaces, are one string: `.cstr "ab" "cd"` is the same as `.cstr "abcd"`, with one terminator. Escapes apply within each string.

A data directive that ends in `\` continues on the next line, so a long string or list can be split over several lines:

```asm
greeting:
    .cstr "Hello, " \
          "world!"          ; one string, "Hello, world!"
table:
    .byte 1, 2, 3, \
          4, 5, 6
```

* The `\` must be the line's last character, outside quotes. A line with a `;` comment does not continue, so only the last line can have a comment.
* A blank line or the end of the file after the `\` is an error, reported at the directive's first line.
* The lines are one directive for conditional compilation. `-t listing` shows each line as written, with the bytes on the first.

For multi-byte types (`.2byte`, `.4byte`, etc), the multi-word endianness representation of each individual value uses the configured default multi-word endianness specified in the instruction set configuration file.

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
mixed_byte_list:
    .byte 'if', 0, '...........', 'I', 0xFF
str_with_no_terminating_null:
    .byte "It\'s a test string"
str_with_terminating_null:
    .cstr "It\'s a test string"

int16_value:
	.2byte $dead, $beef

int32_value:
	.4byte $deadbeef
```

### Directive Aliases
If the instruction set defines [`directive_aliases`](./Instruction-Set-Configuration-File#general), data and fill directives can also be written with other names. For example, an instruction set might make `.word` the same as `.2byte` and `.res` the same as `.fill`:

```asm
vectors:    .word reset, irq    ; the same as .2byte reset, irq
buffer:     .res 16             ; the same as .fill 16
```

An alias works exactly as the directive it stands for. Listings and error messages show the alias as written, and the instruction set's generated documentation lists its aliases. Like directives, aliases ignore case.

### Data and Word Size
Since **BespokeASM** is designed to be used with a variety of different CPUs, it can [support differing word sizes](./Instruction-Set-Configuration-File#data-words-and-endianness). The data directives describe data in specific 8-bit byte sizes. If the CPU's word size is larger than the individual data value, then each individual data value will be placed into the least signficant bits of a distinct word by default. For example, the following `.byte` declaration:

```asm
.byte $01, $02, $03, $04
```

Would be represented in 16-bit words as follows:

```
address 0: 0x0001
address 1: 0x0002
address 2: 0x0003
address 3: 0x0004
```

If the word size is smaller than the individual data value, then the data value will be subdivided into the least number of words needed to represent the data size, and then laid out according to the multi-word endianness. For example, if the word size is 16-bits and the multi-word endianness is `big`, then the following `.4byte` declaration:

```asm
.4byte $01020304
```

Would be represented in 16-bit words as follows:

```
address 0: 0x0102
address 1: 0x0304
```

#### String Data and Byte Packing
By default, strings in `.byte`, `.cstr`, and `.asciiz` directives are expanded so that each character (and the terminator for `.cstr`/`.asciiz`) is placed in its own word, regardless of the word size. For example, the following `.cstr` declaration:

```asm
.cstr "Hello, World!"
```

Would be represented in 16-bit words as follows:

```
address  0: 0x0048
address  1: 0x0065
address  2: 0x006c
address  3: 0x006c
address  4: 0x006f
address  5: 0x0020
address  6: 0x0057
address  7: 0x006f
address  8: 0x0072
address  9: 0x006c
address 10: 0x0064
address 11: 0x0021
address 12: 0x0000
```

Note that the last word is a terminating null byte.

_Note: The default behavior can be changed by enabling the [`string_byte_packing`](./Instruction-Set-Configuration-File#string-byte-packing-for-data-directives) option in the configuration file. When enabled, quoted strings in `.byte` and `.cstr` will be packed tightly into words, and the padding behavior is controlled by the [`string_byte_packing_fill`](./Instruction-Set-Configuration-File#string-byte-packing-for-data-directives) option. See the [Instruction Set Configuration File documentation](./Instruction-Set-Configuration-File#string-byte-packing-for-data-directives) for details and examples._

#### Embedded Strings
If the features [is enabled for the instruction set](https://github.com/michaelkamprath/bespokeasm/wiki/Instruction-Set-Configuration-File#general), a quoted string using double quotes `"` may be placed anywhere in the assembly code and byte code will be generated based on the UTF8 values of the string's characters follow with the string termination character configured for the ISA.  This effectively allows the creation of a `.cstr` without the `.cstr` directive. Note that single quotes `'` cannot be used for creating embedded strings. As in data directives, adjacent embedded strings are one string, and a line that ends in `\` continues on the next.

### Preprocessor
#### Compile-Time Assertions

The general-purpose `#assert` directive stops assembly when a compile-time condition is false. For ordinary preprocessor values, it uses the same condition grammar and symbol-resolution rules as `#if`:

```asm
#assert <expression>
#assert <expression> <comparison> <expression-or-string>
#assert <condition> "error message"
#assert <condition> <color> "error message"
```

The one-expression form implies `!= 0`. Comparisons may use `==`, `!=`, `<`, `<=`, `>`, or `>=`, and operands may contain `#define`/command-line macros or built-in preprocessor symbols. A passing assertion is silent. Without a custom message, a failed assertion reports the condition that failed.

`#if` and `#elif` retain their existing conditional-compilation role. They cannot use flow-counter values or any other static-analysis result: static analysis occurs after conditional compilation has selected the source, and analysis must never control source inclusion, instruction selection, layout, or emitted size. `#assert` validates the selected program without selecting it.

The optional color names are the same as for [`#print`](#compile-time-printing): `black`, `red`, `green`, `yellow`, `blue`, `magenta`, `cyan`, and `white`.

```asm
#define BUFFER_SIZE 32
#assert BUFFER_SIZE >= 16
#assert BUFFER_SIZE <= 64 red "BUFFER_SIZE exceeds the supported range"
#assert __LANGUAGE_VERSION_MAJOR__ >= 1 "language version is too old"
```

`#assert` is related to, but not a replacement for, [`#require`](#require-language-version). `#require` is restricted to language/BespokeASM compatibility: its symbol form requires built-in version symbols, its legacy quoted form names the required ISA language and optionally constrains its semantic version, and its diagnostics describe compatibility failures. `#assert` accepts arbitrary preprocessor invariants, offers a custom message/color, and can also validate flow values. The directives intentionally overlap for simple built-in version comparisons, but `#require` communicates an external compatibility contract while `#assert` checks an internal source invariant.

#### Flow Counters

An ISA may define scalar flow counters for assembly-time checks and compile-time values such as stack-depth balance, stack-slot offsets, or fixed instruction costs. Flow counters are optional: the ISA configuration must contain a [`flow_counters`](./Instruction-Set-Configuration-File#flow-counters) section before this syntax can be used. The flow directives `#track`, `#endtrack`, `#entry`, `#set`, `#suspend`, and `#resume` are written with their `#`, so, like every directive name, their names are not reserved: `track`, `entry` and the rest may be symbols or configured mnemonics in any ISA. `COUNTER` and `COORDINATE` are not reserved either: like the other [expression functions](#numeric-expressions), they are functions only when written as a call. `__FLOW_COUNTERS_AVAILABLE__` is the built-in capability probe used to determine whether the gated syntax is available.

The `#track` directive begins a lexical tracking region and `#endtrack` closes it:

```asm
#track stack
push
load_depth COUNTER(stack)
pop
#endtrack stack
```

Neither directive emits bytecode or consumes an address. `COUNTER(stack)` is evaluated before the effect of the instruction containing it, so the example reads the depth established by `push`. The emitted value is byte-identical to writing the resolved numeric literal by hand.

The available forms are:

```asm
#track <counter-class>
#track <counter-class> as=<counter-name> mode=<entry-mode> init=<expression> exit=<expression> min=<expression> max=<expression>

#endtrack <counter-name>
#endtrack <counter-name> exit=<expression>

#entry <counter-name>
#entry <counter-name> value=<expression>
```

For example:

```asm
#track stack init=1 exit=0
; ...
#endtrack stack

#track stack
; ...
#endtrack stack exit=0
```

`as=` gives the instance a distinct name; without it, the class name is used. This permits multiple instances of the same class to overlap. `mode=` selects a named convention from the class's configured `entry_modes`. Explicit `init=` and `exit=` values override values supplied by that mode. Without a mode or explicit initial value, `default_init` is used. Without an explicit or mode-provided exit, `exit_policy: balanced` requires the final value to equal the resolved initial value, while `exit_policy: none` performs no equality check.

`min=` and `max=` declare **instance bounds** on the counter, enforced everywhere the class's `min_value`/`max_value` bounds are — every instruction effect, `#set`, `#resume`, `#entry` root value, and the resolved initial value — and independently per instance. They exist for machines whose real limit is a property of the *program's* memory map rather than the hardware: on a RAM-stack machine the ISA author cannot know how deep a particular program may push, but the program does. The bound values are ordinary compile-time expressions and accept every compile-time constant kind, including address labels, so the bound can derive from the program's own memory-map symbols and stay correct as the layout changes — for example `#track stack max=STACK_TOP - heap_end`. Instance bounds may only *tighten* class bounds: the effective bound is the more restrictive of the two, and declaring an instance bound looser than a declared class bound is an error on the `#track` line.

`init` is an analysis baseline, not the numeric value stored in a hardware stack pointer. For a subroutine stack tracker, `init=0` normally means “no routine-owned stack movement has occurred yet.” Instruction effects then describe relative movement from that entry state.

Flow-counter analysis follows direct conditional and unconditional branches, verifies every return path independently, and requires the same scalar value whenever paths rejoin. A loop is therefore accepted when its body has a net-zero effect and rejected at its header when each iteration changes the counter. Every instruction updates each live, non-suspended instance independently using that instance's configured class. Every selected instruction on a reachable tracked path must declare `flow_transfer`; ordinary instructions use `none`, direct branches use `conditional` or `unconditional`, calls use `call`, and an unconditional return uses `return`. No control-flow edge may enter a region after its `#track`, leave it before a terminal or `#endtrack`, or jump across its `#endtrack`; those are region-boundary errors. Indirect transfers inside a region are rejected because their target set is unknown. Bounds are checked at entry and after every applied instruction effect. `COUNTER()` and counter-coordinate references are accepted in fixed-width operands, fixed-size data values, and the manual-control directives below, but rejected from layout and instruction-selection contexts such as `.org`, `.align`, `.fill` counts, preprocessor conditions, and ordinary constant assignments.

`#entry` declares that the next compilable address label is also an execution root within the current lexical region. Blank and comment-only lines may intervene. Use an explicit value for a label that is otherwise unreachable:

```asm
#track stack
jmp main

#entry stack value=0
interrupt_entry:
    ; analyzed independently with stack=0
    return_from_subroutine

main:
    return_from_subroutine
#endtrack stack
```

Without `value=`, the label must already have one unique incoming state; the declaration makes that state an explicit root and suppresses the potential-external-entry warning. Consecutive `#entry` directives attach to the same label so all concurrently tracked counters can be declared together. Repeating a counter in one group, inserting another compilable construct before the label, omitting the label, or omitting `value=` for an unreachable/conflicting entry is an error. A global, file-scoped, or named-scope label inside a region warns when it exposes a non-entry or unreachable state; local labels beginning with `.` are control-flow details and do not warn.

A tail call closes the current routine's region before its unconditional jump. This verifies that routine-owned state is balanced while leaving caller-owned return state for the destination routine:

```asm
#track stack mode=called
process_fast:
    ; balanced body
#endtrack stack exit=0
    jmp process_common
```

Keeping the region open across the jump is a region-boundary error. Likewise, a direct call into another tracked region must target that region's initial entry or a label declared with `#entry`; it cannot enter the middle of the region.

An `.org` or memory-zone change automatically closes every active flow region at that physical-layout boundary. Each live path receives its exit check and a flow warning is emitted; warnings-as-errors can make that warning fatal. A branch cannot use relocation to cross the closed region boundary.

Named counter instances can create overlapping measurement windows:

```asm
#track cycles as=outer init=0
nop
#track cycles as=inner init=0
nop
#endtrack inner exit=1
nop
#endtrack outer exit=3
```

Each `nop` contributes to every cycle counter active at that line. Closing `inner` does not change `outer`.

Manual control uses the effective counter instance name:

```asm
#assert <counter-name> <comparison> <expression>
#assert COUNTER(<counter-name>) <comparison> <expression>
#assert COUNTER(<counter-name>) <comparison> <expression> "message"
#assert COUNTER(<counter-name>) <comparison> <expression> <color> "message"
#set <counter-name> = <expression>
#suspend <counter-name>
#resume <counter-name> = <expression>
```

The general [`#assert`](#compile-time-assertions) directive also accepts `COUNTER()` and counter-coordinate operands in a flow-enabled ISA. The bare-counter form remains shorthand for `COUNTER(<counter-name>)` when the otherwise-undefined left name is an active scalar counter; a bare coordinate name instead compares the coordinate's current offset. Prefer the explicit `COUNTER()` form where a name could be confused with a preprocessor macro. A false comparison reports a flow error, using the optional plain or colored message when supplied; a true comparison leaves the counter unchanged. Flow-dependent assertions are suppressed under `--no-flow-checks`, while general assertions remain active.

`#set` re-anchors only the named scalar counter to a programmer-supplied value. Re-anchoring permanently invalidates coordinates previously declared for that instance, and the asserted value is checked against the class's `min_value`/`max_value` bounds.

Flow constructs distinguish two operand kinds, uniformly in every context — directives, instruction operands, data values, and `:=` declarations. *Name operands* are literal identifiers naming flow entities and are never preprocessor-substituted: the counter or class name of every directive, the `as=` and `mode=` parameter values, the argument of `COUNTER()` and the first (counter) argument of `COORDINATE()`. (A bare counter-coordinate reference lives in the ordinary symbol namespace and is macro-resolvable like any label reference.) *Value operands* — `init=`/`exit=` values, the right-hand sides of `#set` and `#resume`, both `#assert` operands, and the second (offset) argument of `COORDINATE()` — are ordinary compile-time expressions and accept every compile-time constant kind: assembler `=`/`EQU` constants, address labels, `#define` preprocessor macros, and ISA-configuration predefined constants, plus the permitted flow forms (`COUNTER()` of an active counter; for `#resume`, a counter-coordinate symbol). Flow operator calls must be written whole: a macro value may *be* a complete flow expression such as `COUNTER(stack)`, but a call may not be assembled from separate expansion fragments (`#define FLOW_FN COUNTER` used as `FLOW_FN(stack)`) — that form is rejected at its point of use. A flow keyword used as a plain value outside call position remains an ordinary identifier, as on ISAs that do not enable flow counters. A source-level macro invocation observes flow values as one instruction: a `COUNTER()` value or counter-coordinate reference passed in a macro operand resolves against the state at the invocation, for every expanded constituent — a macro that moves the counter internally (for example a stack-copy macro that pushes between its reads) emits the same bytes whether its argument is a constant or a coordinate.

`#suspend` marks one counter indeterminate across a span, including branchy run-time-length loops. Instruction effects, bounds checks, and coordinate-liveness updates are paused for that instance while other active counters continue normally. `COUNTER()`, coordinate references, new coordinate declarations, and terminal reconciliation for that counter are errors until it is resumed or explicitly closed. `#resume` restores a programmer-supplied scalar value; a coordinate from the same instance may be named directly to restore its saved scalar anchor, as in `#resume stack = .before_variable_span`. Because analysis cannot prove that run-time slots survived the indeterminate span, resumption permanently invalidates coordinates previously declared for that instance.

An ISA may also declare memory-mapped state addresses that invalidate a counter when written. For example, directly storing a new value in the address that holds a stack pointer bypasses the ordinary push/pop effects, so an active stack counter becomes indeterminate after that store. The listing shows the transition to `?`, existing coordinates are invalidated immediately, and the same restrictions as `#suspend` apply until an explicit `#resume` supplies the new scalar value. A run-time write target is treated conservatively as a possible match. This behavior also works through macros because the analyzer uses the concrete instructions in each macro expansion.

An instruction can also be configured to invalidate a counter directly when it replaces the physical anchor without a memory write. For example, an instruction that loads a new value into a stack-pointer register makes the stack counter indeterminate after that instruction. It produces the same transition to `?`, coordinate invalidation, and `#resume` requirement as the watched-address form. This behavior also propagates through instruction macros. In both invalidation forms, diagnostics issued while the counter is indeterminate identify the invalidating write or instruction and its source line, so the site that requires the `#resume` re-anchor is easy to find.

#### Counter-Coordinate Symbols

A counter-coordinate declaration gives a stable name to a physical position relative to the active scalar counter. The core use case is naming caller-owned stack parameters so that their source expressions remain unchanged when a subroutine pushes or pops local values.

For a descending stack using a calling convention with a two-byte stack-saved return address, assume that address occupies `sp+1` and `sp+2`, a caller-provided candidate begins at `sp+3`, and its result slot begins at `sp+7`:

```asm
is_prime32:
#track stack mode=called
.candidate := COORDINATE(stack, 3)
.return_value := COORDINATE(stack, 7)

push4
lds .candidate               ; emits the same operand value as `lds 7`
sts .return_value            ; emits the same operand value as `sts 11`
addsp 4                      ; configured effect -ARG(0): stack 4 -> 0
return_from_subroutine       ; checks 0 before consuming the saved return address
#endtrack stack              ; lexical-only delimiter after the terminal
```

At entry, both declarations describe the positions exactly as the programmer sees them: `sp+3` and `sp+7`. The `called` mode's initial value of zero does not turn `COORDINATE(stack, 3)` into an absolute `0+3` stack-pointer value. Zero is only the baseline for movement owned by the routine. If `push4` has a stack effect of `+4`, the active counter becomes 4 and the coordinate references automatically produce 7 and 11. Remove the local allocation and teardown, and the same `LDS` and `STS` source expressions produce 3 and 7.

For a declaration made when the counter is `Cdecl` with declared offset `D`, the saved coordinate is `Cdecl - D`. A later use computes:

```text
reference value = Cnow - (Cdecl - D)
                   = D + (Cnow - Cdecl)
```

That is why a positive stack effect increases the emitted `sp+N` operand while leaving the source-level coordinate name unchanged.

The `:=` declaration is immutable, emits no bytecode, and consumes no address space. Coordinate names use the same symbol scopes as labels and constants: global (`name`), file (`_name`), local (`.name`), and active named scopes. Coordinates retain their own type: a bare reference such as `.candidate` yields the current offset, not a fixed number, and ordinary labels or constants sharing a spelling take precedence over a coordinate. A local coordinate cannot appear before its owning non-local label or after `.org` before a new non-local label.

The right side must be exactly `COORDINATE(counter, offset)`. The offset is an ordinary compile-time scalar expression and directly describes how the location is addressed at the declaration point:

```asm
.slot := COORDINATE(stack, 0) ; current top of stack
.arg := COORDINATE(stack, 3) ; location currently addressed as sp+3
```

The counter class controls which address directions are physically meaningful through `coordinate_offsets`: `positive` permits positive offsets, `negative` permits negative offsets, and `both` permits either nonzero sign. The independent `allow_zero_offset` boolean controls zero and defaults to `true`. For example, a descending stack whose live values are addressed as `sp+N` can use `positive` with `allow_zero_offset: false`, because addresses such as `sp-5` and `sp+0` are outside its valid stack region.

The offset expression may use ordinary compile-time constants, but not flow functions or another counter coordinate. Forms such as `.x := 4`, `.x := COUNTER(stack)`, `.x := 2 * COUNTER(stack)`, and `.x := COORDINATE(stack, COUNTER(other))` are errors. Counter coordinates are distinct from ordinary `=` / `EQU` constants; only a symbol declared with `:=` carries offset semantics when referenced.

Coordinates model the identity of a run-time slot, not just its numeric position. For positive declaration offsets, lowering the counter across the saved coordinate permanently invalidates it; for negative offsets, the direction is reversed. When `allow_zero_offset` is false, reaching zero invalidates the coordinate, while an enabled zero remains live until the counter crosses beyond it. Moving back to the same value does not resurrect a crossed slot, and a later reference to it is an error.

Coordinates belong to the particular `#track` instance in which they were declared. Closing and reopening a counter with the same name does not make an earlier coordinate reusable.

An instruction that returns control to its caller by restoring an execution address saved on the stack normally uses `flow_terminal.stack: before_effect`. It checks that routine-owned movement has returned to the mode's exit value—zero above—then closes that execution path without applying the instruction's consumption of the stack-saved return address inside the routine-owned counter. `#endtrack` after the terminal remains useful as a lexical delimiter and does not repeat the exit check. A terminal-closed region may instead end at EOF.

Flow checks are enabled by default and can be selected explicitly with `--flow-checks` / `-a`. With `--no-flow-checks` / `-A`, optional bounds, exit-balance, flow-assertion, and warning checks are suppressed, and the pretty listing omits its flow column. Emitted operands and fixed-size data values that use `COUNTER()` or a counter-coordinate reference still trigger the analysis needed to resolve those values. Structural errors that make a requested value unsafe or ambiguous remain errors, as do malformed directives and flow syntax used with an ISA that has no `flow_counters` section.

When pretty-printing in `listing` format, analyzed source includes a `flow` column showing input-to-output changes such as `stack=0 → 1`. Opening and closing use the symmetric forms `stack=entry → 0` and `stack=0 → exit`; suspending, watched-address invalidation, and resuming a counter are shown as transitions too, with `?` representing an indeterminate value. Rows that do not change any flow counter leave the column blank. This makes instruction effects directly inspectable without changing emitted bytecode.

#### Annotations
The `#annotate` directive attaches validated metadata to the label or constant defined on the next line. The instruction set configuration declares which annotations exist; output formats and the listing read them. Every instruction set has the `listing` namespace, which shapes `-t listing` output:

```asm
#annotate listing heading="Lookup tables" collapse
sine_table:
    .byte 0, 3, 6, 9, 12, 16, 19, 22, 25, 28, 31, 34, 37, 40, 43, 46
```

`#annotate` must be directly above the definition, and emits no bytes. See [Annotations](Annotations) for the syntax, the rules, and how a configuration declares annotations.

#### Include Other Files
Additional assembly files other than the target file indicated in the command invocation can be included in the compilation. This is done with the `#include` preprocessor directive. The specific format is:
```asm
#include "filename.asm"
```
Where `filename.asm` is the name of the file desired to be included. BespokeASM will search the include directories to find a file with the indicated filename. The include directory list includes the directory that contains the target file identified on command invocation, and any additional include directories identified by arguments to the command invocation.

Include paths may include relative directories (e.g. `common/serial.asm`) and the POSIX path segments `.` and `..`. Resolution is performed relative to the file containing the `#include` first; if the file is not found there, the configured include directories are searched.

When an assembly file is included by this directive, it is functionally equivalent to the the contents of the included file be present where the `#include` directive is. If `.org` directives are used in the included file, care should be taken such that the address of instructions do not collide between source files. BespokeASM will error if it detects that two or more instructions occupy the same address.

The `#include` directive is affected by [conditional compilation](#compilation-control). If the `#include` directive appears inside an inactive conditional block (e.g., within `#if 0` ... `#endif`), the file will not be included.

The inclusion of assembly files can be nested. However, BespokeASM will error if any given file ends up being included more than once.

#### Require Language Version
An assembly source file can require a version check of the assembly language version as identified `identifier` key of [the General section](./Instruction-Set-Configuration-File#general) of the assembly language configuration file being used for compilation. This is done using a `#require` preprocessor directive. Failing to meet the version requirement will cause the assembly process to exit with an error.

The `#require` directive supports two syntax formats:

**Legacy String Format:**
```asm
#require "language-id comparator version-string"
```
where:
* `language-id` is the language `name` value in the `identifier` block of the general configuration section.
* `comparator` is a comparison operator, such as `>=`, `>`, `==`, etc. The most common comparison operator will be `>=`.
* `version-string` is a semantic version string, e.g. `1.2.3`

Examples:
```asm
#require "test-lang >= 0.5.0"
#require "test-lang < 1.0.0"
```

**Symbol-Based Format:**
```asm
#require built-in-version-symbol
#require built-in-version-symbol comparator built-in-version-symbol-or-literal
```
This compatibility-specific form is restricted to the built-in [language version symbols](#language-version-symbols) and a single comparison with another built-in version symbol or literal. It does not accept user-defined preprocessor macros or general arithmetic; use [`#assert`](#compile-time-assertions) for those invariants. Comparisons involving `__LANGUAGE_VERSION__` or `__BESPOKEASM_VERSION__` use semantic-version ordering, so `1.0.10` is newer than `1.0.2`.

The version check is done at the moment the line with the `#require` preprocessor directive is processed. This means any given code file can have multiple `#require` checks. This is useful if you want to enforce a version range.

Examples:
```asm
#require __LANGUAGE_NAME__ == test-lang
#require __LANGUAGE_VERSION__ >= 2.0.1
#require __BESPOKEASM_VERSION__ >= 0.7.2
```

#### Creating Memory Zones
A memory zone can be defined with the following directive

```asm
#create_memzone <memory zone name> <start address> <end address>
```

Where `<memory zone name>` is an alphanumeric string with no spaces which will serve as the memory zone name, `<start address>` is the absolute address of the start of the memory zone, and `<end address>` is the absolute address of the end of the memory zone. Both `<start address>` and `<end address>` must be defined with integer literals.

Any defined memory zone must be fully contained in the `GLOBAL` memory zone. Defining multiple memory zones with the same name is an error.

#### Macros
C-like preprocessor macros can be defined with the `#define` directive. The syntax is:
```asm
#define <symbol> <value>
```
Where `<symbol>` is the symbol for the macro that can be used elsewhere in the code, and `<value>` is the replacement value for wherever that symbol is used. The `<value>` can be left empty, which is equivalent to assigning an empty string to be the replacement value for the `<symbol>`. If the replacement value is intend to be interpreted as a string, it should be quoted with either single or double quotes.

Later, when a defined `<symbol>` is used in code, **BespokeASM** will immediately replace the `<symbol>`'s text with the defined `<value>` for that `<symbol>`. If the `<symbol>` is not defined when that line of code is read, then no replacement occurs. Symbol replacement is done recursively, so if one preprocessor macro symbol's replacement value is a string that contains another preprocessor mark symbol, that second preprocessor macro symbol is then replaced. This continues until nor symbol replacement occurs. An error will be generated if a symbol replacement loop is detected (e.g., symbol A is replaced by symbol B, which itself is replaced by symbol A).

Note that parametric preprocessor macro symbols (e.g., `FOO(x)`) are not allowed. While this feature can be used to create simple code macros in code, complex and even parametric macros should be created with [Instructions Macros feature](https://github.com/michaelkamprath/bespokeasm/wiki/Instruction-Set-Configuration-File#instruction-macros). Similarly, these preprocessor macros can be used to define constants in code, but the [constant label feature](#constant-label) is a better way to do that. The primary use case for preprocessor macros is to define symbols that can be used in [compilation control](#compilation-control).

#### Language Version Symbols
BespokeASM provides built-in preprocessor symbols that expose information about the language defined in the ISA configuration file and the BespokeASM tool version used for compilation. These symbols are automatically available for use in [compilation control](#compilation-control) directives and the symbol-based format of the [`#require` directive](#require-language-version).

The following built-in symbols are available:

| Symbol | Description | Example Value |
|:--|:--|:--|
| `__LANGUAGE_NAME__` | The language name from the ISA configuration | `sap1-lang` |
| `__LANGUAGE_VERSION__` | The complete semantic version string | `1.2.3` |
| `__LANGUAGE_VERSION_MAJOR__` | The major version number | `1` |
| `__LANGUAGE_VERSION_MINOR__` | The minor version number | `2` |
| `__LANGUAGE_VERSION_PATCH__` | The patch version number | `3` |
| `__BESPOKEASM_VERSION__` | The running BespokeASM version string | `0.7.2` |

These symbols can be used in expressions within `#if`, `#elif`, `#assert`, and `#require` directives to create conditional compilation or enforce compile-time requirements based on language and tool version. When used in comparisons, language name comparisons are typically done as string comparisons, while version number comparisons are done as numeric/semantic version comparisons.

**Examples:**
```asm
#if __LANGUAGE_NAME__ == sap1-lang
    ; SAP-1 specific code
#endif

#if __LANGUAGE_VERSION_MAJOR__ >= 2
    ; Use newer features available in v2+
#elif __LANGUAGE_VERSION_MAJOR__ == 1
    #if __LANGUAGE_VERSION_MINOR__ >= 5
        ; Use features available in v1.5+
    #else
        ; Fallback for v1.0-1.4
    #endif
#else
    ; Fallback for older versions
#endif

#require __LANGUAGE_VERSION_MAJOR__ >= 1
#require __LANGUAGE_VERSION_MAJOR__ < 3
#require __BESPOKEASM_VERSION__ >= 0.7.2
```

> [!IMPORTANT]
> Mixed expressions that combine language version symbols with complex operators (`&&`, `||`, parentheses for grouping) are not supported.

For example:
```asm
; ❌ NOT SUPPORTED - will generate an error
#if __LANGUAGE_VERSION_MAJOR__ >= 1 && OTHER_SYMBOL == 2
#if (SYMBOL == 4) && (__LANGUAGE_VERSION_MAJOR__ >= 0)

; ✅ SUPPORTED - use separate blocks instead
#if __LANGUAGE_VERSION_MAJOR__ >= 1
#if OTHER_SYMBOL == 2
    ; Both conditions are true
#endif
#endif
```

#### Flow-Counter Availability Symbol

The always-defined numeric preprocessor symbol `__FLOW_COUNTERS_AVAILABLE__` reports whether the selected ISA configuration declares a `flow_counters` section. Its value is `1` for a flow-capable ISA and `0` otherwise:

```asm
#if __FLOW_COUNTERS_AVAILABLE__
#track stack mode=called
#endif

routine:
    ; routine body

#if __FLOW_COUNTERS_AVAILABLE__
#endtrack stack
#endif
```

Use `#if`, not `#ifdef`: the symbol is defined in both capability states. It reports ISA capability rather than whether flow checks are enabled, so a flow-capable ISA still reports `1` under `--no-flow-checks`. This keeps the verification switch from changing conditional compilation or emitted bytecode. Static-analysis results such as `COUNTER()` and counter coordinates remain invalid in `#if` and `#elif`.

#### Output Format Symbol

`__OUTPUT_FORMAT__` names the [output format](Output-Formats) selected with `-p -t` (`listing` with `-p` alone), or is `0` without `-p`. Use it with `#if` to choose source for one format, such as a memory zone that only that format defines:

```asm
#if __OUTPUT_FORMAT__ == loader
.memzone LOADER_CODE
#else
.org $8000
#endif
```

It compares as text with `==` or `!=`. Comparing it with a name that is neither a built-in format nor one the configuration defines is a warning.

#### Compilation Control
Control over which lines of assembly get compiled can be done with the C-like `#if`, `#elif`, `#else`, `#ifdef`, `#ifndef`, and `#endif` preprocessor directives. Individual lines of assembly are braced by compilation controls preprocessor directives, which control whether those lines of assembly will be compiled or not. Each can be used as follows:

* `#if <symbol-expression> <comparison> <symbol-expression>` - Initiates a compilation control block by performing a comparison between two symbol expressions.
* `#if <symbol-expression>` - Initiates a compilation control block by comparing a symbol expression to the implied comparison of `!= 0`
* `#elif <symbol-expression> <comparison> <symbol-expression>` - Optional. Must follow and `#if` or `#elif` compilation control directive in sequence. Creates a subordinate condition block by performing a comparison between two symbol expressions.
* `#elif <symbol-expression>` - Optional. Must follow and `#if` or `#elif` compilation control directive in sequence. Creates a subordinate condition block by comparing a symbol expression to the implied comparison of `!= 0`.
* `#ifdef <symbol>` - Initiate a compilation control block by determining if a preprocessor macro symbol is defined
* `#ifndef <symbol>` - Initiate a compilation control block by determining if a preprocessor macro symbol is not defined
* `#else` - Option. Creates a subordinate condition block that evaluates true only if all previous subordinate condition blocks in the overall compilation control block are false. Must follow a `#if`, `#elif`, `#else`, `#ifdef`, or `#ifndef`.
* `#endif` - Terminates a compilation control block. Must come at the a compilation control block.

A `<symbol-expression>` is an [expression](#numeric-expressions) that uses preprocessor macros, [built-in preprocessor symbols](#language-version-symbols), numeric values, and mathematical operators, but not code labels (address labels, constants, etc). Symbol expressions used in compilation control processor directives must resolve to numeric or string values. Quoted text, whether written in the condition or given by a `#define` such as `#define NAME "my text"`, is a string and is compared as text, so `#if NAME == "my text"` is true. A single character in single quotes, such as `'A'`, is a character ordinal, the number 65.

Compilation-control expressions cannot use `COUNTER()`, counter-coordinate symbols, or any other static-analysis result. Static analysis runs after conditional compilation and therefore cannot decide which source is compiled.

Compilation control blocks can be nested. A block inside an inactive block is inactive, whatever its own condition says. Each condition is evaluated once, where it appears, and only if it is reached: a condition inside an inactive block, or an `#elif` after a branch that was taken, is not evaluated at all. Defining a symbol inside a block therefore doesn't change which of that block's lines are compiled, so an include guard keeps its contents:

```asm
#ifndef UTILS_INCLUDED
#define UTILS_INCLUDED
; ... the file's contents ...
#endif
```

> [!IMPORTANT]
> BespokeASM does not support complex boolean operators (`&&`, `||`) or parentheses for grouping within individual `#if` or `#elif` directives. Each directive can only contain a single comparison. To achieve complex conditional logic, use nested `#if` blocks, as in the nested example below.

**Examples with user-defined symbols:**
```asm
#define SYMBOL1 "test-string"
#define SYMBOL2 57

#if SYMBOL1 == "my string"
    mov a,1
#elif SYMBOL2 > 50
    mov a,2
#else
    mov a,3
#endif
```
In this example, only the `mov a,2` line will get compiled.

Nested blocks require both conditions:
```asm
#if SYMBOL2 > 50
#if SYMBOL2 < 60
    mov a,4     ; compiled only when both conditions are true
#endif
#endif
```
With the definitions above, `mov a,4` is compiled.

**Examples with language version symbols:**
```asm
#if __LANGUAGE_NAME__ == sap1-lang
    ; Include SAP-1 specific optimizations
    ldi zero
    out
#elif __LANGUAGE_NAME__ == z80-lang
    ; Include Z80 specific code
    ld a, 0
    out (0), a
#endif

#if __LANGUAGE_VERSION_MAJOR__ >= 2
    ; Use new instruction available in version 2.0+
    push [stack_ptr]
#else
    ; Use legacy instruction for older versions
    mov [stack_ptr], sp
    push sp
#endif
```

#### Bytecode Emission Control
The `#mute` and `#unmute` preprocessor directives can be used to control whether the byte code derived from code is included in certain outputs, notably the binary image and pretty printing with theIntel Hex or MinHex formats. This is useful when you have code that defines symbols to be used else where but the byte code resulting from the definition of those symbols should not be part of the final byte code results.

To suppress the emission of byte code from the subsequent code lines in a file, use the `#mute` preprocessor directive. To restore the emission of byte code from subsequent code lines, use the `#unmute` or `#emit` preprocessor directives. The mute and unmute actions stack within the scope of a code file. That is, if for example two `#mute` preprocessor directives have ben included in code, two subsequent `#unmute` or `#emit` preprocessor director are needed to restore byte code emission. The `#mute` directive has no impact on byte code resulting from code loaded subsequently from an `#include` directive. [Conditional compilation](#compilation-control) will control whether a `#mute` or `#unmute` preprocessor directive is applied.

#### Output Format Options
Some [output formats](Output-Formats) have options that source can set for its lines:

```asm
#output-format <format> <option>=<value> ...
#output-format <format> <option> ...
```

An option written with `=value` takes that value from the next line to the end of the file; one written without returns to the format's default. A line may set several options. An included file starts from the defaults. Which options a format offers, their values and the instruction set's defaults are listed in the instruction set's generated documentation; any other option, or a value it does not allow, is an error.

For example, the `listing` format's `overflow` and `width` options say how the listing shows a line wider than the width: `wrap` continues it on the rows below, `truncate` cuts it short, and `none` widens the column to fit:

```asm
#output-format listing overflow=wrap width=72
charset:    .byte $00, $00, $00, $00, $00, ...      ; a long table, wrapped at 72 characters
#output-format listing overflow
```

Options change only how output is written: the assembled bytes are the same.

#### Compile-time Printing
During compilation you can emit informational messages using the `#print` preprocessor directive. This is useful for surfacing configuration state, feature flags, or progress while assembling.

Syntax:
```asm
#print "message"
#print <min-verbosity> "message"
#print <min-verbosity> <color> "message"
#print <color> "message"
```

Behavior:
- Prints the quoted string to standard output.
- If `<color>` is provided, the message is colorized in the terminal output.
- Respects [conditional compilation](#compilation-control): messages are emitted only when the current condition block is active.
- Respects [bytecode emission control](#bytecode-emission-control): messages are suppressed while muted (`#mute`/`#unmute`).
- If `<min-verbosity>` is provided, the message is printed only when the assembler's log verbosity is greater than or equal to that integer as set by the `-v` command line option. If omitted, the message is always eligible to print (subject to the two controls above).
 - Allowed `<color>` values are: `black`, `red`, `green`, `yellow`, `blue`, `magenta`, `cyan`, `white`.

Examples:
```asm
#print "building utilities"
#print 2 "detailed build step"
#print yellow "warning-style message"
#print 2 cyan "detailed info"

#if FEATURE_ENABLED
  #print "feature enabled"
#endif

#mute
#print "this will not print"
#unmute
#print "mute lifted"
```

#### Compile-time Errors
The `#error` preprocessor directive emits an error message and immediately stops compilation.

Syntax:
```asm
#error
#error "message"
```

Behavior:
- Always emits an error message (no verbosity gating).
- The message is prefixed with `ERROR: <line info> -`.
- Respects [conditional compilation](#compilation-control) and [bytecode emission control](#bytecode-emission-control): it only triggers when the current block is active and not muted.
- If no message is provided, a default message of `encountered error directive` is used.

Example:
```asm
#ifndef FEATURE_X
  #error "FEATURE_X must be defined"
#endif
```

# Examples
## Ben Eater SAP-1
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

## Recursion with Subroutines
Here is an example that employs an instruction set that enable subroutines (`call`, `rts`), a stack (`push`, `pop`) and indirect addressing modes. It uses 16-bit addressing and little endian. The example configuration file for this instruction set is here. Also assumes a memory map with `$0000` is the start of ROM and `$8000` is the start of RAM.

```asm

;
; Variables
;

.org $8000           ; variables should be in RAM
n_value:
  .byte 5            ; N value to calculate factorial for

;
; Code
;

.org 0               ; code goes in ROM
start:
  push [n_value]     ; push the value at n_value onto the stack
  call factorial     ; jump to the factorial subroutine
  out                ; factorial results are in A register. display it
  hlt                ; done

; factorial subroutine
;
; Input:
;   stack - function return pointer
;   stack+2 - The input N value to calculate factorial. A single 8-bit value
;
; Output:
;   A register - the results of the factorial calculation. A single 8-bit value
;
; Registers used: A
;
factorial:
  mov [sp+2],a      ; copy the N value to A register
  je .end,1       ; jump to f_stop if A is 1
  sub 1             ; subtract 1 from A to get (N-1)
  push a            ; put the n-1 value on the stack
  call factorial    ; recurse into factorial
  pop               ; remove the (N-1) value from stack
  push [sp+2]       ; push the N value on the stack
  push a            ; push the factorial(n-1) results on stack
  call multiply     ; call multiply subroutine
  pop               ; pop factorial(n-1) from stack
  pop               ; pop N-value from stack
.end:               ; local-scope label indicating the end of the subroutine
  rts               ; return from subroutine. Register A contains factorial(N)

; multiply subroutine
;
; Input:
;   stack - function return pointer
;   stack+2 - A single 8-bit value to multiply
;   stack+3 - A single 8-bit value to multiply
;
; Output:
;   A register - the results of the multiply calculation. A single 8-bit value
;
; Registers use: A, I
;
multiply:
  mov [sp+2],a     ; copy the multiplicand to A
  je .zero,0       ; jump to zero handler if multiplicand is 0
  mov a,b          ; copy multiplicand to B to set up for add loop
  mov [sp+3],i     ; copy multiplier to I
  dec i            ; decrement I for 0-based loop
  jc .zero         ; was multiplier zero? If so, carry was set on the dec so jump to m_zero
.loop:             ; local scope label indicating the start of the summation loop
  jz .end          ; jump to done if multiplier counter is now zero
  add b            ; add b to a
  dec i            ; decrement multiplier counter
  jmp .loop        ; restart addition loop
.zero:             ; local scope label indicating when a 0-multiplicand is handled
  mov a,0          ; set the return value to zero
.end:              ; local-scope label indicating the end of the subroutine
  rts              ; return from subroutine
```
