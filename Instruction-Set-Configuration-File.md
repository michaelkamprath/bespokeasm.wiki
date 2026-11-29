# Description
The instruction set configuration file defines the instruction set and assembly language features used by **BespokeASM** to assemble machine code. This file can be written in either JSON or YAML format.

## Machine Code Compilation
The purpose of this configuration file is to control how machine code is generated for a given instruction set. **BespokeASM** uses a fixed method for compiling machine code for any instruction. The standard form of an instruction is:

```
  MNEMONIC [OPERAND1[, OPERAND2[, ...]]]
```

Each instruction must have at least a mnemonic, and can optionally have one or more operands.

The machine code generated for an instruction consists of two parts: the instruction byte code and the argument values.
- **Instruction Byte code**: Indicates which instruction the CPU should execute. It is composed of values specific to the mnemonic and, optionally, each operand. The total size of the packed byte code (mnemonic plus operands) should match the instruction size of the target hardware.
- **Argument values**: These are parameters used by the instruction's microcode, such as immediate values or addresses. If multiple operands provide argument values, they are ordered according to the operand order in the instruction.

Both the instruction mnemonic and its operands can contribute to the byte code, but only operands can generate argument values.

For example, consider this assembly instruction:
```asm
  mov a,[$8000]      ; copy value at address $8000 into register A
```

In this case:
- The instgruction mnemonic `mov`, the operand `a` (the register A), and the operand `[...]` (an indirect value) each contribute to the instruction's overall byte code.
- The numeric value `$8000` is the argument for the `[...]` operand and is placed after the instruction byte code in the final machine code.

The diagram below illustrates this. Here the machine code is for a computer with an 8-bit data word using little-endian byte order:
```
    Byte 0    Byte 1   Byte 2
  ========== ======== ========
  01 001 110 00000000 10000000
  -- --- --- -----------------
   |  |   |          |
   |  |   |          +-- The second operand's argument value ($8000) in little-endian byte order
   |  |   +------------- The byte code 110 for the second operand ([...])
   |  +----------------- The byte code 001 for the first operand (register A)
   +-------------------- The byte code 01 for the mov mnemonic
```

In summary, two types of machine code are generated for each instruction:
- **Instruction Byte code**: Specifies the instruction to execute (often used to select a microcode sequence).
- **Argument values**: Data that the instruction operates on (e.g., the address for a jump instruction).

Throughout this documentation, "instruction byte code" and "argument value" are used as defined above. In BespokeASM, argument values are always emitted after the instruction's byte code. Operands can affect both the byte code and the argument values.

## Data Words and Endianness
### Data Words
In **BespokeASM**, a "word" is a unit of data whose size matches the native data bit size of the target CPU. A word is what a memory address points to. For example:
- An "8-bit computer" has an 8-bit word size (1 byte).
- A 32-bit CPU has a 32-bit word size (4 bytes).

Bytecode is represented as a sequence of words, and each word is addressable. For a 32-bit CPU, address 0 points to the first 4-byte word, address 1 to the next, and so on.

The word size of the target CPU is a fundamental configuration in **BespokeASM**. It is set in the `general` section of the configuration file. The default word size is 8 bits, but this can be changed as needed.

### Word Segments
A word segment is a subdivision of a word, representing the physical ordering of bits within that word. For example, a 16-bit computer might store its 16-bit words so that the first 8 bits are the least significant (little-endian segment order), and the last 8 bits are the most significant. This is distinct from the endianness of multi-word values (e.g., a 32-bit value on an 8-bit CPU). Word segments are rarely used in most CPUs, but may be needed for special cases, such as the bit layout of an EPROM.

In most cases, the word segment size equals the word size. However, if a word needs to be subdivided and reordered, the segment size can be smaller. The segment size must be less than or equal to the word size, and the word size must be evenly divisible by the segment size.

The word segment size is set in the `general` section of the configuration file. By default, it matches the word size. This feature is rarely needed, so the default is usually sufficient.

### Endianness
**BespokeASM** supports two concepts of endianness:
1. The order of words within a multi-word value (multi-word endianness)
2. The order of word segments within a word (intra-word endianness)

#### Multi-Word Endianness
**Multi-Word Endianness** refers to the order of words in memory that together represent a multi-word value. For example, a 32-bit value `0x12345678` on an 8-bit CPU could be stored as:

```
  Address 0: 0x12
  Address 1: 0x34
  Address 2: 0x56
  Address 3: 0x78
```
(big-endian: most significant byte at the lowest address)

Or:

```
  Address 0: 0x78
  Address 1: 0x56
  Address 2: 0x34
  Address 3: 0x12
```
(little-endian: least significant byte at the lowest address)

If the CPU has 16-bit words, the same 32-bit value in little-endian would be:

```
  Address 0: 0x5678
  Address 1: 0x1234
```

Multi-word endianness is set in the `general` section of the configuration file. The default is `big`.

#### Intra-Word Endianness
**Intra-Word Endianness** refers to the order of segments within a word. For example, a 16-bit word with 4-bit segments and a value of `0x1234`:

- Big-endian: `0x1234` (most significant segment first)
- Little-endian: `0x3412` (least significant segment first)

The address and value of the word remain the same; only the order of segments within the word changes. Intra-word endianness is useful for matching the physical layout required by certain memory devices.

Intra-word endianness is set in the `general` section of the configuration file. The default is `big`. This feature is rarely needed, so the default is usually sufficient.

## String Byte Packing for Data Directives

When `string_byte_packing` is enabled in the `general` section, quoted strings in [`.byte` and `.cstr` data directives](./Assembly-Language-Syntax#data-directives) are packed tightly into words, rather than each character being placed in its own word. This feature is only available if `word_size` is a multiple of 8 and at least 16. If not set, the default behavior is to place each character in its own word.

For example, with `word_size: 16` and `string_byte_packing: true`, the directive:

```asm
.cstr "Hello World"
```

will produce the following 16-bit words (big-endian):

```
0x4865, 0x6c6c, 0x6f20, 0x576f, 0x726c, 0x6400
```

If the string does not fill the last word, the value of `string_byte_packing_fill` (default 0) is used to pad the remaining bytes. For example, with `word_size: 32`, `string_byte_packing: true`, and `string_byte_packing_fill: 0xFF`:

```asm
.byte "Hello World"
```

will produce:

```
0x48656c6c, 0x6f20576f, 0x726c64FF
```

For `.cstr`, the configured `cstr_terminator` value is always appended to the string before packing and padding. If the terminator does not fill the last word, the remaining bytes are padded with `string_byte_packing_fill`.

For example, with `word_size: 32`, `string_byte_packing: true`, `string_byte_packing_fill: 0xFF`, and `cstr_terminator: 0xAA`:

```asm
.cstr "Hello World!"
```

will produce:

```
0x48656c6c, 0x6f20576f, 0x726c6421, 0xAAFFFFFF
```

If `string_byte_packing` is not enabled, the default behavior is to emit each character (and the terminator for `.cstr`) in its own word, regardless of `string_byte_packing_fill`.

# Configuration Sections
The configuration has the following main sections:

## General
The `general` section defines the general configuration of **BespokeASM** and various assembly language features. The `general` section is required. The supported options are:

| Option Key | Value Type | Description |
|:-:|:-:|:--|
| `address_size` | integer |  The number of bits that is required to represent a memory address. |
| `page_size` | integer | _(Optional)_ The default memory page size in bytes to be used with the `.page` directive. Defaults to a value of `1`. |
| `word_size` | integer | _(Optional)_ The default number of bits in a word. Defaults to a value of `8`. |
| `word_segment_size` | integer | _(Optional)_ The default number of bits in a word segment. Defaults to the value of `word_size`. |
| `endian` | string | **deprecated** _(Optional)_ Defines the endianness of multi-word values. Allowed values are `big` and `little`. If not present, this option defaults to `big`. |
| `multi_word_endian` | string | _(Optional)_ Defines the endianness of multi-word values. Allowed values are `big` and `little`. If not present, this option defaults to `big`. |
| `intra_word_endian` | string | _(Optional)_ Defines the endianness of intra-word segments when converting to bytes. Allowed values are `big` and `little`. If not present, this option defaults to the value of `big`. |
| `default_numeric_base` | string | _(Optional)_ Controls how bare, unprefixed numeric tokens in assembly source are interpreted. Allowed values are `decimal` (default), `hex`, `hexadecimal`, `base16`, `octal`, `base8`, `binary`, and `base2`. Explicit numeric forms such as `$7C`, `0x7C`, `7CH`, `0o17`, `17Q`, `b01111100`, `%01111100`, and character ordinals are unaffected. Under `hex`, `1010B` is a hex number rather than a binary one. When this is set to a non-decimal base, register names that would also be valid bare literals in that base are rejected when the ISA configuration loads. |
| `low_high_operators` | string | _(Optional)_ Turns on the `<` (low word) and `>` (high word) [expression operators](./Assembly-Language-Syntax#low-and-high-operators), which split a value by `word_size`; with 8-bit words they are the low and high byte. The value chooses how much of an expression they apply to. `tight`: the term that follows, so `<label+1` is `(<label)+1`, and they may go before any term. `whole_expression`: everything after the operator up to the end of the expression or its enclosing parenthesis, so `<label+1` is `<(label+1)`, and they may only start an expression or a parenthesis, optionally after `~` or `-`. If not present, `<` and `>` are not available. |
| `directive_aliases` | dictionary | _(Optional)_ Other names for data and fill [directives](./Assembly-Language-Syntax#directive-aliases). Each key is an alias and each value is the directive it stands for, both written without the period, for example `word: 2byte` and `res: fill`. A value may be `byte`, `2byte`, `4byte`, `8byte`, `16byte`, `cstr`, `asciiz`, `fill`, `zero` or `zerountil`. An alias may not be the name of an existing directive. Names ignore case. |
| `current_address` | string | _(Optional)_ Turns on `*` as the [current address](./Assembly-Language-Syntax#current-address) in instruction operands and data values, and chooses what it means in an instruction operand. `instruction_start`: the instruction's first word. `value_address`: the address of the operand's own words. In a data value `*` is always the address of the value being written. If not present, `*` is only multiplication. |
| `registers` | list[string] or dict[sting:dict] | _(Optional)_ A list of [register labels](./Assembly-Language-Syntax#register-labels) strings that will be used in this instruction set. Anything that is declared as a register label cannot be used as a constant or address label, and anything not declared as a register label cannot be used an a register operand. If not present, no register labels are defined.<p>Alternatively, this is a dictionary where the keys are the register label strings and the value is a dictionary containing the following elements:<ul><li>`title` - _Optional_ A short display name for the register used in documentation outputs.</li><li>`description` - _Optional_ Descriptive text about the register. Markdown text is allowed.</li><li>`size` - _Optional_ The bit size of the register. If not present, the register size is assumed to be the `word_size`.</li><li>`reserved` - _Optional_ Boolean, defaults to `true`. When `false`, the register appears in generated ISA documentation but its name is **not** reserved as an assembler keyword, so source code may still use the name for labels and constants. Useful for architectures whose instructions never take register operands but whose registers should still be documented: platform-conventional source can then keep using short register-like names (such as `a` or `b`) as ordinary symbols. A register referenced by a `register`-typed operand must remain reserved; declaring it `reserved: false` is a configuration error.</li></ul>|
| `documentation` | dictionary | _(Optional)_ Documentation metadata for the instruction set. See [General Documentation](#general-documentation). |
| `min_version` | string | **(Required)** The minimum version of **BespokeASM** that this instruction set configuration file will work with.  **BespokeASM** will also do a counter-minimum version check to make sure this instruction set configuration file has the schema it is expecting. |
| `identifier` | dictionary | _(Optional)_ Configures name and version information for the assembly language defined by this configuration file. This field is used both by language extension generation and source code language requirements. Contains the following key/value items:<br><ul><li>`name` - The name of the assembly language. Should not contain spaces, but hyphens and underscores are OK.</li><li>`version` - The version of the assembly language. Should be expressed as a semantic version, e.g. "0.1.3".</li><li>`extension` - _(Optional)_ The file extension (not including the period) used to identify source files containing this assembly language. Defaults to `asm`. **BespokeASM** will compile any text, but this extension is used primarily by language extensions to identify specific assembly language versions.</li></ul> |
|`origin`| integer | _(Optional)_ Defines the default starting origin address for byte code generated with this configuration file. This is an offset from the start of the `GLOBAL` memory zone. The starting origin defaults to an address of `0` if this option is not present. |
|`cstr_terminator`| integer | _(Optional)_ Defines the terminating character for byte sequences made with the `.cstr` data directive. Defaults to `0` if unset. |
|`allow_embedded_strings`| boolean| _(Optional)_ If set `true`, the compiler will allow the [embedded string](./Assembly-Language-Syntax#embedded-strings) feature. Defaults to `false`.|
| `string_byte_packing` | boolean | _(Optional)_ If set to `true`, quoted strings in `.byte` and `.cstr` data directives will be packed tightly into words, rather than each character being placed in its own word. Only allowed to be `true` if `word_size` is a multiple of 8 and at least 16. Defaults to `false`. |
| `string_byte_packing_fill` | integer | _(Optional)_ The byte value (0-255) used to pad the last word when string byte packing is enabled and the string does not fill all bytes in the word. Defaults to `0` if not present. |
| `flags` | dictionary | _(Optional)_ Documents the flags operated on by various instructions (e.g., "carry", "overflow", etc). Each entry is keyed by the flag symbol and contains metadata such as `description`.  Generally only used for documentation purposes. |

### General Documentation
The `addressing_modes` entries may include `title` and `description` values. In legacy configurations, `description` maps to `title` and `details` maps to `description` when generating documentation.

`default_numeric_base` applies only to bare source-language numeric tokens for that ISA. It does not change explicit numeric forms, and it does not override defined labels or constants. In other words, if `default_numeric_base: hex` is set, `f + 1` evaluates as `0x10`, but a defined symbol named `face` still resolves as the symbol value rather than the numeric literal `0xFACE`.

To avoid confusing source languages, BespokeASM rejects ISA configurations where a non-decimal `default_numeric_base` would make an ISA-defined source identifier ambiguous with a bare literal. This validation applies to register names, predefined constant names, predefined data labels, and predefined preprocessor symbols. For example, `default_numeric_base: hex` cannot be combined with a register named `b` or a predefined constant named `face`.

The `general` section may include a `documentation` dictionary to describe the ISA at a high level. All fields are optional; when omitted, documentation is skipped.

| Option Key | Value Type | Description |
|:-:|:-:|:--|
| `description` | string | A short description of the instruction set architecture. |
| `addressing_modes` | dictionary | _(Optional)_ A dictionary of addressing modes. Keys are addressing mode names and values are dictionaries with `title` and `description` strings (Markdown allowed). These keys are referenced by operand documentation `mode` values. |
| `examples` | array | _(Optional)_ An array of example instructions. Each example is a dictionary with `title`, optional `description` (Markdown allowed), and `code`. |


## Predefined Values
Both compiler constants and memory blocks can be defined in the ISA configuration file, and the labels defined with these entities can be used in code compiled with the ISA configuration file. This section is identified with the `predefined` key and contains a dictionary with the following key/values.

### Constants
Compiler constants for numerical values can be defined for use in the instruction set. This subsection, identified by the `constants` key, contains a list of dictionaries with these keys:

| Option Key | Value Type | Description |
|:-:|:-:|:--|
|`name`| string | The label string assigned to this constant value. This case-sensitive label can be used at compile time to reference the assigned integer value. |
|`value`| integer | The integer value assigned to this constant. |

Each constant entry may include an optional `documentation` dictionary:

These documentation fields are also used by generated VS Code and Sublime Text hovers when referencing predefined constants.

| Option Key | Value Type | Description |
|:-:|:-:|:--|
| `type` | string | The constant type. Allowed values are `subroutine`, `variable`, or `address`. |
| `size` | integer | _(Optional)_ Size in bytes for `variable` constants. Required when `type` is `variable`. |
| `description` | string | A short summary of the constant's meaning or usage. |

### Data Blocks
Predefined data blocks can be used to reserve sections of memory for hardware features or common uses (such as buffers).  **BespokeASM**  will generate an error if the addresses of compiled code or data should ever overlap with predefined memory blocks. These are defined under the `data` key as a list of dictionaries:

| Option Key | Value Type | Description |
|:-:|:-:|:--|
|`name`| string | The label for the first address value in this data block. This label can be used at compile time to reference the assigned address value. |
|`address`| integer | The start address of the data block. |
|`size`| integer | The number of bytes associated with this data block (minimum 1). |
|`value`| integer | _(Optional)_ The byte value to fill this data block with when generating a binary image. Defaults to `0` if not present. |

Each data block entry may include an optional `documentation` dictionary:

These documentation fields are also used by generated VS Code and Sublime Text hovers when referencing predefined data labels.

| Option Key | Value Type | Description |
|:-:|:-:|:--|
| `description` | string | A short summary of the data block's meaning or usage. |

### Memory Zone
A predefined memory zone can be defined in the `predefined` section under `memory_zones`, as a list of dictionaries:

| Option Key | Value Type | Description |
|:-:|:-:|:--|
|`name`| string | The name of the memory zone. |
|`start`| integer | The start address of the memory zone. |
|`end`| integer | The end address of the memory zone. |

Each memory zone entry may include an optional `documentation` dictionary:

These documentation fields are also used by generated VS Code and Sublime Text hovers when referencing predefined memory zone labels.

| Option Key | Value Type | Description |
|:-:|:-:|:--|
| `title` | string | _(Optional)_ A friendly display name for the memory zone. Falls back to the zone `name` when not provided. |
| `description` | string | A short summary of the memory zone's purpose or usage. |

The `GLOBAL` memory zone may be defined here by using the `GLOBAL` name. If defined, the `origin` value in the `general` settings is interpreted as an offset from the `GLOBAL` zone's start address. If not defined, a default `GLOBAL` zone is created.

Memory zones are where bytecode for code and data is assembled, while a data block is a preallocated block of bytecode.

### Preprocessor Macro Symbols
Preprocessor macro symbols can be predefined in the `predefined` section under `symbols`, as a list of dictionaries:

| Option Key | Value Type | Description |
|:-:|:-:|:--|
|`name`| string | The name of the preprocessor macro symbol. |
|`value`| string | _(Optional)_ The string replacement value for the macro. If not provided, the empty string is assumed. |

## Operand Sets

The `operand_sets` section defines sets of operands for instructions. An operand set represents all possible operand values for a specific operand position and defines the byte code and argument values to be packed when forming machine code. Operand sets are defined separately from instructions to allow reuse. Each operand set consists of one or more distinct operands.

The operand_set section is a dictionary, where the dictionary key is the name for the operand set, and the value is the configuration of that operand set. The name of the operand set is only use internally within this configuration file and does not directly impact the assembly language that is derived from this configuration file.

Each item listed in the `operand_sets` consists of a single element titled `operand_values`, which contains a dictionary that configures each of the operand variants in this operand set.

Operand sets may include an optional `documentation` dictionary alongside `operand_values`:

| Option Key | Value Type | Description |
|:-:|:-:|:--|
| `title` | string | _(Optional)_ A friendly display name for the operand set. Falls back to the operand set key when not provided. |
| `category` | string | _(Optional)_ A grouping label (for example "Registers", "Addressing", "Literals") used to cluster operand sets within generated documentation. |
| `description` | string | A short sentence summarizing the operand set's role. |
| `operand_order` | array[string] | _(Optional)_ Ordered list of operand keys from `operand_values` that dictates how operands are presented in documentation. Defaults to the configuration order if omitted. |

## Operand Configuration Dictionary
The operand configuration dictionary specifies the assembly behavior of a specific operand value. The key is the internal name of the operand value, and the value is a collection of configuration items:

| Option Key | Value Type | Description |
|:-:|:-:|:--|
| `type` | string | Specifies one of the operand types and [operand addressing modes](./assembly-language-syntax#addressing-modes) supported by BespokeASM.  The allowed values are:<br><ul><li>`numeric` - The _Immediate_ addressing mode.  Creates a argument value set to this operand value.</li><li>`indirect_numeric` - The _Indirect_ addressing mode.</li><li>`deferred_numeric` - The _Deferred_ addressing mode.</li><li>`register` - The _Register_ addressing mode.</li><li>`indexed_register` - The _Indexed Register_ addressing mode.</li><li>`indirect_register` - The _Indirect Register_ addressing mode</li><li>`indirect_indexed_register` - The _Indirect Indexed Register_ addressing mode.</li><li>`indirect_indexed_numeric` - The _Indirect Indexed Numeric_ addressing mode: a value and an index inside the operand's `enclosure`, separated by the operand's `index_separator`, as in `($40,x)` or `[$1234 + [a+6]]`.</li><li>`enumeration` - The _Enumeration_ type operand. The byte code and/or argument value is set by a key-value lookup, where the key is the operand string value, and the value for that key is set by configuration.</li><li>`numeric_enumeration` - Similar to the `enumeration` operand type, but the key is a numeric value that can be set by a numeric expression resolved at compile time.</li><li>`numeric_bytecode` - An operand type where the a byte code value is set directly by this operand value, subject to configurable bounds.</li><li>`address` - An immediate operand that represents a valid address. This address can be validated against a specific memory zone, and can be optionally configured to only emit `N` least significant bits of the address value to support "fast" address operations like a "zero page" instruction.<li>`relative_address` - An immediate operand that emits the argument value of the difference between the operand's expression value and this instructions's address. Optionally can be written in an `enclosure`, such as `{...}`.</li><li>`empty` - Used to indicate byte code that should be emitted when no operand is present. This enables instructions that can have a variant behavior for a "no operand" case. This type of operand can only be used with operands configured under the `specific_operands` [Instruction Operands Configuration](#instruction-operands-configuration).</li></ul><br><br>Operand-label annotation in assembly source (`@name:`) is supported only for `numeric`, `indirect_numeric`, `deferred_numeric`, `indirect_indexed_numeric`, `address`, and `relative_address` operand types. See [Operand Labels](./Assembly-Language-Syntax#operand-labels) for wrapper placement rules and constraints. Operand labels are not supported for instruction macros, either in macro definitions or macro invocations.|
| `bytecode` | dictionary |  _(Optional)_ A dictionary that configures the byte code associated with this operand. If not present this operand will not generate any byte code. This dictionary contains the following keys:<br><ul><li>`value` - integer - The value of the byte code. Not used for `enumeration`, `numeric_enumeration`, and `numeric_bytecode` operand types, all of which define the byte code value through alternative means.</li><li>`size` - integer - The bit size of the byte code. The value will be masked to this bit size.</li><li>`word_align` - Controls whether the byte code generated from this operand should be aligned to a word boundary or not.</li><li>`position` - string - _(Optional)_ Describes where the byte code from the operand should be placed relative tot he base byte code of the instruction mnemonic. Valid values are `prefix` and `suffix`. If this option is not present, `suffix` is the default value used.</li><li>`min` - Only used with the `numeric_bytecode` operand type. Enforces a minimum value that the operand can generate into byte code.</li><li>`max` - Only used with the `numeric_bytecode` operand type. Enforces a maximum value that the operand can generate into byte code. </li><li>`value_dict` - Only used with the `enumeration` and `numeric_enumeration` operand types. Contains a dictionary that defines the mapping of the operand value to the byte code that should be generated for that operand value. `enumeration` operands types can use strings as the dictionary keys, while `numeric_enumeration` operand types must use integer as the keys.</li></ul>  |
| `argument` | dictionary | Configures how the operand argument will be emitted into the machine code. Must be present for the `numeric`, `numeric_indirect`, `indirect_indexed_numeric`, `enumeration `, `numeric_enumeration`, and `address` operand types. Ignored for all other types.<br><br>The dictionary contains the following keys:<br><ul><li>`size` -  integer - The bit size for the operand argument. The emitted value will be masked to this bit size.</li><li>`word_align` - boolean - Indicates whether the argument value should be aligned to the next whole word, or can be packed immediately after the prior section's last bit.</li><li>`multi_word_endian` - string - _(Optional)_ The multi-word endianness that should be used for this argument. If not present, the multi-word endianness configured in the `general` section will be used.</li><li>`intra_word_endian` - string - _(Optional)_ The intra-word endianness that should be used for this argument. If not present, the intra-word endianness configured in the `general` section will be used.</li><li>`valid_address` - boolean -  _(Optional)_ Indicates whether the argument value should be enforced to be within the range defined by the `GLOBAL` memory zone. Defaults to `false` if this option is not present. Only used with the `numeric`, `indirect_numeric`, `deferred_numeric`, and `relative_address` operand types.</li><li>`memory_zone` - Only used with the `address` operand type. Validates that the resolved address is within the named memory zone. Defaults to the `GLOBAL` memory zone when not present.</li><li>`slice_lsb` - Only used with the `address` operand type. If `true`, only the least significant `size` bits of the resolved address are emitted. This is useful for page-local or other "fast" address encodings. Defaults to `false`.</li><li>`match_address_msb` - Only used with the `address` operand type. If `true` and `slice_lsb` is also `true`, the omitted high bits of the resolved address must match a comparison page. Defaults to `false`.</li><li>`match_on_argument_bytcode` - Only used with the `address` operand type. If `true`, the comparison page for `match_address_msb` is taken from the address of the first emitted argument word or byte for that operand, rather than from the instruction's start address. Defaults to `false`. This option is only meaningful when both `slice_lsb` and `match_address_msb` are `true`.</li><li>`value_dict` - Only used with and required for the `enumeration` and `numeric_enumeration` operand types. Contains a dictionary that defines the mapping of the operand value to the byte code that should be generated for that operand value. `enumeration` operands types can use strings as the dictionary keys, while `numeric_enumeration` operand types must use integer as the keys.</li><br>
| `register` | string | The assembly code representation of the register value to be used for this operand. Must be one of the register values listed in the `registers` list of the `general` section. Must be present for the `register`, `register_indirect`, and `indirect_indexed_register` operand types, ignore for all other operand types. |
| `offset` | dictionary | Configures the offset value that is optional for the `indirect_register` operand type. Ignored for all other types. If not present, then no offset is enabled, and no argument value will be emitted in the machine code. If `offset` values are enabled, this operand will generate an argument value in the machine code equal to the offset value specified in the assembly code. The compiler will still permit not specifying an offset for a `indirect_register` instruction configured to enabled offsets. In this case, the offset of zero is implied and will be emitted as the argument value.<br><br>The dictionary contains the following keys:<br><ul><li>`size` -  integer - The bit size for the operand offset. The emitted value will be masked to this bit size.</li><li>`word_align` - boolean - Indicates whether the offset value should be aligned to the next whole word, or can be packed immediately after the prior section's last bit.</li><li>`max` - integer - The maximum value allow for the offset.</li><li>`min` - integer - The minimum value allowed for the offset.</li><li>`endian` - string - _(Optional)_ The endianness that should be used for this offset. If not present, the default endianness configured in the `general` section will be used.</li></ul><br>|
| `index_operands` | dictionary | Configures the allowed offset operands for the `indexed_register `, `indirect_indexed_register` and `indirect_indexed_numeric` operand types. Contains a dictionary, where the key is an internal name for each offset operand option, and the value is an operand configuration formatted the same as described in this table. When compiling, **BespokeASM** will attempt to match one operand listed in `index_operands`. </br></br>Note that the byte code of the matched index operand will be appended to this operand's configured byte code to form the overall byte code for this operand. If the matched index operand generates an argument, that will be appended to this operand's arguments, if any.</br></br>For `indirect_indexed_numeric`, the index follows the value and the operand's `index_separator`, as `x` in `($40,x)`, and may be any operand type, such as an `indirect_register` with an `offset` for the `[a+6]` in `[$1234 + [a+6]]`. The value is the operand's argument; an index's argument, such as that offset, follows it. A `register` index operand without a `bytecode` emits nothing, so the operand's own `bytecode` tells the form apart; one with a `bytecode` adds its bits, as for `[n,X]` and `[n,Y]` forms that differ only in the register bits. |
| `index_separator` | string | _(Optional)_ Used only with the `indirect_indexed_numeric` operand type. What is written between the value and the index: `comma` for `($40,x)` or `plus` for `[$1234 + [a+6]]`. Defaults to `comma`. With `plus`, the value may contain `+` of its own: the index is the last `+` term that is a valid index, so `[$1000 + 2 + x]` has the value `$1000 + 2`. |
| `offset_base` | string | _(Optional)_ Used only with the `relative_address` operand type. Where the relative offset is measured from: `instruction_start`, the address of the instruction's first word; `last_word`, the address of its last word; or `next_instruction`, the address just after it, so that a 2-word branch to itself has the offset -2. Defaults to `instruction_start`. In an instruction macro, the instruction is the one that has the operand, not the whole macro. The argument's `min` and `max` apply to the offset from this address. |
| `select_by_value` | boolean | _(Optional)_ Used only with the `address` operand type, which must then have an `argument.memory_zone`. When `true`, the operand matches only when its value lies in that memory zone; otherwise matching moves on to the next operand or instruction variant, as if the operand's syntax hadn't matched. List the value-selected form before the forms it is chosen over, and make it no longer than they are. Values not known when a line is read, such as labels defined later, are settled by relaxation: instructions start in their other forms and switch once their values are known, never back. An instruction with no other form uses this one, and its value is checked. See [Forms Chosen by an Address's Value](./Assembly-Language-Syntax#forms-chosen-by-an-addresss-value). Defaults to `false`. |
| `enclosure` | string | _(Optional)_ Used only with the `indirect_numeric`, `deferred_numeric`, `indirect_indexed_numeric`, `indirect_register`, `indirect_indexed_register` and `relative_address` operand types. What the operand is written in: `brackets` for `[vec]` and `[[vec]]`, `parentheses` for `(vec)` and `((vec))`, or `braces` for `{vec}` and `{{vec}}`. Indirect operand types default to `brackets`; a `relative_address` without it is written bare. Each operand chooses its own, so one instruction set can use several.<br><br>Where an instruction has an operand written in parentheses, an operand at that position that is wrapped wholly in parentheses can only be such a form, in any of the instruction's variants: `lda ($10)` is an error, not `lda $10`, when `lda` has only `($10,x)` there. Two pairs of parentheses are the deferred form where one is configured, and otherwise the single-pair form with a parenthesized expression inside. Instructions with no operand written in parentheses read them as grouping. Braces and brackets never group, so they always mean the configured form. Register and enumeration operands are not affected, since they match their own text. |
| `prefix` | string | _(Optional)_ Used only with the `numeric` operand type. Text that must come before the value, as in `#$10` for an [immediate value](./Assembly-Language-Syntax#addressing-modes). The only allowed value is `#`. With a prefix, the operand matches only a value written after `#`, with or without a space between them. A `numeric` operand without a prefix never matches text starting with `#`, so one instruction can list both a `#` immediate operand and an operand for a bare address. |
|`decorator` | dictionary | _(Optional)_ Indicates whether this operand requires a [decorator](./Assembly-Language-Syntax#decorators) in order to match. Only supported by the `register`, `indirect_register`, and `indirect_indexed_register` operand types. The decorator configuration dictionary requires two keys:</br><ul><li>`type` - string - indicates what decorator is being configured. Supported values are:<ul><li>`plus` - the `+` symbol</li><li>`plus_plus` - the `++` symbol</li><li>`minus` - the `-` symbol</li><li>`minus_minus` - the `--` symbol</li><li>`exclamation` - the `!` symbol</li><li>`at` - the `@` symbol</li></ul><li>`is_prefix` - boolean - _(Optional)_ A boolean value indicating whether the decorator is a prefix (`true`) or a postfix (`false`). Defaults to a postfix (`false`) if not present.</li></ul>|
| `documentation` | dictionary | _(Optional)_ Provides documentation for this operand. Contains:<br><ul><li>`title` - _Optional_ A friendly display name for the operand (falls back to the operand key).</li><li>`syntax_example` - _Optional_ A literal example of how the operand should appear in assembly syntax.</li><li>`mode` - A short string representing the addressing mode (keyed from `general.documentation.addressing_modes`).</li><li>`description` - A short description of the operand.</li></ul> |

_Note: This configuration dictionary is used both by Operand Set configuration and by specific operands in other sections._

> [!NOTE]
> For sliced `address` operands, the comparison page used by `match_address_msb` normally comes from the instruction's start address. When `match_on_argument_bytcode: true` is set, BespokeASM instead uses the page containing the operand's first emitted argument word or byte in the final instruction layout. This matters when an instruction crosses a page boundary between its opcode and its address argument. An operand written as a low part, `<expr` (with [`low_high_operators`](#general) on), is taken as given and its page is not checked; see [Sliced Address Operands](./Assembly-Language-Syntax#sliced-address-operands).

Example:

```yaml
operand_sets:
  fast_address:
    operand_values:
      page_offset:
        type: address
        argument:
          size: 8
          word_align: true
          slice_lsb: true
          match_address_msb: true
          match_on_argument_bytcode: true
```

## Flow Counters

The optional top-level `flow_counters` dictionary enables flow-counter analysis and declares the counter classes available to assembly source. An ISA with no `flow_counters` section has the feature disabled; ordinary source behaves as before, while flow-counter syntax is rejected under either flow-check setting. Flow-specific names are reserved only when this section is present, so a non-flow ISA may continue using `track`, `endtrack`, `entry`, `set`, `suspend`, or `resume` as ordinary symbols or configured mnemonics. The flow functions `COUNTER` and `COORDINATE` are never reserved, because they are functions only when written as a call. `assert` is always reserved because `#assert` is also a general preprocessor directive that does not require flow counters. Merely adding a valid `flow_counters` section or instruction metadata does not change emitted code for source that does not use the feature.

```yaml
flow_counters:
  stack:
    documentation:
      title: Data Stack Depth
      description: Tracks routine-owned bytes on the data stack.
    operation: add
    min_value: 0
    max_value: 16
    coordinate_offsets: positive
    allow_zero_offset: false
    invalidate_on_write:
      - 0xffff
    default_init: 0
    exit_policy: balanced
    unknown_instructions: error
    entry_modes:
      called:
        init: 0
        exit: 0
        description: Entered with a stack-saved return address.
      jumped:
        init: 0
        exit: 0
```

Flow-counter analysis supports concurrent named scalar counters, control-flow propagation across direct branches and loops, scoped counter-coordinate symbols, named entry modes and explicit `#entry` roots, compile-time operand-dependent effects, manual assertion and re-anchoring, indeterminate spans, conventional call summaries, and unconditional return terminals. The key beneath `flow_counters` is the class name used by `#track`; for example, `#track stack mode=called` opens the `stack` class above with its `0 -> 0` routine-owned contract.

Each class accepts:

| Option Key | Value Type | Description |
|:-:|:-:|:--|
| `documentation` | dictionary | _(Optional)_ User-facing metadata for generated ISA documentation. `title` names the class (falling back to the class key when omitted), and optional `description` provides Markdown prose. The generated Flow Counters section combines this prose with properties derived from the validated class configuration. |
| `operation` | string | _(Optional)_ How an instruction effect is combined with the counter. `add` is the default and only currently valid value. |
| `source` | string | _(Optional)_ Non-empty dotted path in a selected instruction's effective configuration from which to read its integer or supported operand-dependent delta. Defaults to `flow_effects.<class-name>`. For example, `source: documentation.cycles` reuses an instruction's configured cycle count. |
| `min_value` | integer | _(Optional)_ Inclusive lower bound, checked at region entry and after each instruction. |
| `max_value` | integer | _(Optional)_ Inclusive upper bound, checked at region entry and after each instruction. |
| `coordinate_offsets` | string | _(Optional)_ Allowed nonzero signs for offsets in `COORDINATE(counter, offset)`: `positive` permits positive offsets, `negative` permits negative offsets, and `both` permits either sign. Defaults to `both`. Use `positive` for a descending stack whose live values are addressed as `sp+N`; use `negative` for the opposite physical orientation. |
| `allow_zero_offset` | boolean | _(Optional)_ Whether a coordinate may be declared at offset zero and remain live when its later referenced offset reaches zero. Defaults to `true`. Set this to `false` when the counter points just outside the live region and the first valid position is, for example, `sp+1`. |
| `invalidate_on_write` | list[integer] | _(Optional)_ Memory-mapped state addresses whose modification makes the counter indeterminate. Each address must fit the ISA address width and may appear only once. A selected instruction identifies its write-target operands with `flow_write_operands`; a compile-time match to one of these addresses invalidates every active instance of this class. |
| `default_init` | integer | _(Optional)_ Initial value when `#track` provides neither `init=` nor `mode=`. Defaults to `0`. |
| `exit_policy` | string | _(Optional)_ `balanced` (default) requires a plain `#endtrack` to restore the entry value; `none` closes without an implicit equality check. An explicit `exit=` is checked under either policy. |
| `entry_modes` | dictionary | _(Optional)_ Named entry conventions selected with `#track ... mode=<name>`. Each mode is a dictionary with an integer `init`, optional integer `exit`, and optional string `description` used in generated ISA documentation. Explicit `init=` / `exit=` directive values override the mode. If a mode omits `exit`, the class's `exit_policy` supplies the default. These values describe state owned by the region; an execution address saved on the stack for later return to the caller is not folded into `init`. |
| `unknown_instructions` | string | _(Optional)_ Controls a selected instruction that lacks this class's configured `source` field: `ignore`, `warn` (default), or `error`. This policy does not remove the separate requirement for explicit `flow_transfer` metadata. |
| `join` | string | _(Optional)_ Only the scalar `require-equal` policy can currently be tracked, and it is the default. `interval` is recognized as a reserved configuration value but is not yet supported by the analyzer. |

Instruction definitions and variants provide the semantics consumed by a tracked class:

```yaml
instructions:
  push4:
    flow_effects:
      stack: 4
    flow_transfer: none
    bytecode:
      value: 0x14
      size: 8
  pop4:
    flow_effects:
      stack: -4
    flow_transfer: none
    bytecode:
      value: 0x15
      size: 8
  addsp:
    flow_effects:
      stack: -ARG(0)
    flow_transfer: none
    # bytecode and one numeric operand omitted
  lds:
    flow_effects:
      stack: 0
    flow_transfer: none
    # bytecode and operand configuration omitted
  store_immediate:
    flow_effects:
      stack: 0
    flow_transfer: none
    flow_write_operands: [1]
    # bytecode, immediate operand 0, and address operand 1 omitted
  replace_stack_pointer:
    flow_invalidates: [stack]
    flow_transfer: none
    # bytecode omitted
  return_from_subroutine:
    flow_effects:
      stack: -2
    flow_terminal:
      stack: before_effect
    flow_transfer: return
    # bytecode omitted
  jump_if_zero:
    flow_effects:
      stack: 0
    flow_transfer: conditional
    flow_target_operand: 0
    # bytecode and one direct target operand omitted
  jump:
    flow_effects:
      stack: 0
    flow_transfer: unconditional
    flow_target_operand: 0
    # bytecode and one direct target operand omitted
  call:
    flow_effects:
      stack: 2
    flow_transfer: call
    flow_target_operand: 0
    flow_call_effects:
      stack: 0
    # bytecode and one direct target operand omitted
```

`flow_effects` maps declared class names to integer deltas, supported operand expressions, or edge maps. `ARG(n)` is a zero-based index into the selected variant's actual source-written operands. It reads a compile-time semantic value such as `4` or `FRAME_SIZE`, not emitted selector bits; a register operand is runtime-valued and is rejected. Arithmetic such as `-ARG(0)` is supported. An out-of-range `ARG()` index is a configuration error. Structural effects such as `COUNT()` are not currently supported.

An edge map describes a physical effect that depends on which successor is taken. For a `conditional` transfer or conditional `call`, use the keys `taken` and `fall_through`; each value may be an integer or supported operand expression:

```yaml
instructions:
  call_if_zero:
    flow_effects:
      stack: {taken: 2, fall_through: 0}
    flow_transfer: call
    flow_target_operand: 0
    flow_call_effects:
      stack: 0
```

Here, the instruction physically pushes a two-byte return address only on its taken edge. `flow_call_effects` is deliberately separate: it declares the caller-visible value after a conventional taken callee has returned, so both call outcomes have a net stack effect of zero. The current scalar analyzer uses that call summary rather than propagating into the callee. General propagation of edge maps on non-call conditional branches is reserved for the forthcoming edge-aware interval analysis; until then, use a scalar delta when such an instruction is reached inside a tracked region. A scalar delta applies the same effect to every successor.

The same edge-map form may appear at a custom class `source`, such as `documentation.cycles`, to express different taken and fall-through cycle costs. Generated documentation renders the example above as `taken +2 / fall-through +0`; configuration uses the underscore spelling `fall_through`.

For a class using the default source, an effect of zero must be written explicitly when the instruction is known not to change that counter and `unknown_instructions: error` is desired. A class with a custom `source` reads that dotted field instead:

```yaml
flow_counters:
  cycles:
    source: documentation.cycles
    exit_policy: none

instructions:
  nop:
    flow_transfer: none
    documentation:
      cycles: 1
```

Root instruction metadata is inherited by effective variants; a selected variant may override it. Instruction aliases use the selected canonical instruction's metadata. Instruction macros may not declare `flow_effects` or other instruction flow metadata themselves—the analyzer consumes the metadata of the concrete instructions produced by macro expansion.

`flow_write_operands` identifies memory addresses written by an instruction. Its entries are zero-based indexes into the selected variant's source-written operands. When a target matches an active class's `invalidate_on_write` address, that counter becomes indeterminate after the instruction and any coordinates belonging to it are permanently invalidated. A run-time or otherwise unresolved target is treated conservatively as a possible match. The source must use `#resume <counter> = <value>` before it can read or assert the counter again. This models memory-mapped state such as a stack pointer: writing its backing address bypasses ordinary push/pop effects, so the analyzer must no longer claim to know the depth.

Macros do not need or accept their own `flow_write_operands`. A macro inherits the aggregate behavior of the concrete instructions in its expansion. For example, a stack-initialization macro that expands to a store at the configured stack-pointer address invalidates the stack counter at that store; the source can then re-anchor the initialized state with `#resume stack = 0`.

`flow_invalidates` handles an instruction that replaces a counter's physical anchor directly rather than through a memory write. It is a list of declared counter classes; every active instance of a listed class becomes indeterminate after the instruction, and its coordinates are permanently invalidated. For example, an instruction that loads the stack-pointer register wholesale from an immediate value or another register can declare `flow_invalidates: [stack]`. Source then uses `#resume stack = <known-depth>` when it knows the resulting logical depth. Like other instruction flow metadata, this key belongs to the real instruction or selected variant. A macro inherits it from its expanded instructions and cannot declare it itself.

Every selected instruction reached on a live tracked path must explicitly declare `flow_transfer`; the analyzer never infers "ordinary instruction" from missing metadata. Multiple named scalar instances may be active concurrently, including multiple instances of one class; each reads and applies its own class effect independently. The classification tells the analyzer where execution can continue after the instruction:

| `flow_transfer` value | Successors | Meaning |
|:-:|:--|:--|
| `none` | physical fall-through | An ordinary, non-branching instruction. Execution continues at the next physical address (`address + word_count`), which must be an unambiguous executable location. Declare this explicitly on every ordinary instruction. |
| `conditional` | direct target *and* physical fall-through | A branch that may or may not be taken (e.g. a `jz` or `bne`). The analyzer follows both edges, and counter values must reconcile wherever the paths rejoin. Requires `flow_target_operand`. |
| `unconditional` | direct target only | A jump that always transfers (e.g. `jmp`). The physically following instruction is *not* a successor of this one; code after it is reachable only through some other edge. Requires `flow_target_operand`. |
| `call` | physical fall-through, after the callee returns | A subroutine call to a direct target. The analyzer does not walk into the callee: it applies the declared `flow_call_effects` summary to each active counter and continues at the fall-through. Requires `flow_target_operand`; the target must be the callee region's initial entry or a label declared with `#entry`. |
| `return` | none | Execution leaves the routine; the path has no successor. Normally declared together with `flow_terminal`, which reconciles each mapped counter's exit contract; a live counter of an *unmapped* class must be closed with `#endtrack` before the return. |
| `indirect` | unknowable | A computed or register-indirect transfer (e.g. a jump through a register). Inside an active tracking region this is an error — suspending a counter does not make the target knowable — so close every region with `#endtrack` before it. Outside any region it is accepted. |
| `multiway` | reserved | Reserved for a future declared-target-set dispatch (jump tables). Not currently analyzable; inside a region it is rejected like `indirect`. |

`flow_target_operand` identifies which operand carries the branch target for the three direct-transfer kinds (`conditional`, `unconditional`, and `call`). Its value is the **zero-based index into the instruction's source-written operand list** for the selected variant — `0` is the first operand as written in assembly source. The indexed operand must resolve to a direct code target at compile time, so its operand type must be `numeric`, `address`, or `relative_address`; register-valued and indirect operand types cannot supply a target. The analyzer never guesses a target from an address-like operand that is not named here — a load whose operand happens to hold an address is not a branch. Declaring `flow_target_operand` for a transfer kind with no direct target (`none`, `return`, `indirect`, `multiway`), omitting it on a direct transfer, indexing outside the selected variant's operand list, or naming an operand of an incompatible type is a configuration error at load.

Direct targets and fall-through addresses must resolve to unambiguous executable locations and may not cross lexical tracking boundaries. A call into a tracked region must target that region's initial entry or a label declared with `#entry`, not an interior label.

`flow_call_effects` maps counter classes to caller-visible net deltas after a conventional call returns. This is distinct from the call instruction's own `flow_effects`, which describes its physical effect when analyzing a callee entry convention. A declared summary may be zero or nonzero, but it is a target-independent ISA calling-convention contract: the analyzer takes it on faith for every target of that instruction variant and does not infer or verify it from callee bodies. The callee need not be in the assembled program: a call target address holding no program content is treated as an external callee (for example, a ROM routine named by a predefined constant), while a target landing on emitted data remains an error. If an active class has no call summary, or its effect varies by target, its post-call value remains unresolved and cannot be used by `COUNTER()`, a coordinate reference, an exit check, or another exact assertion.

`flow_terminal` maps a counter class to `before_effect` or `after_effect`. It reconciles every live instance of each mapped class. `before_effect` checks the incoming value against the exit contract and ends that instance's path without applying the instruction's delta inside the region. For an instruction that returns control to its caller by restoring an execution address saved on the stack, this lets the callee restore its own stack movement to zero before the instruction consumes the caller-owned return address. `after_effect` applies the delta, bounds checks, and coordinate invalidation first, then checks the resulting exit value. A return has no fall-through successor, so every live counter must have a way across it: a live instance of an *unmapped* class reaching the terminal is an error naming the counter — either map that class on the return as well (`after_effect` when the return's own cost belongs in the counter, such as a cycle counter counting the return instruction) or close it with `#endtrack` before the return. A terminal closes mapped execution paths but not lexical extent; following unreachable `#endtrack` directives are legal lexical-only delimiters, and EOF is also valid after all paths have terminated.

Flow checks are enabled by default (`--flow-checks` / `-a`). `--no-flow-checks` / `-A` suppresses optional program verification and listing annotations, but flow-specific ISA configuration remains validated. If emitted bytecode depends on `COUNTER()` or a counter-coordinate reference, the assembler automatically performs the analysis required to resolve the value. No fallback value is guessed when a requested value is unsafe or ambiguous.

## Annotations
The optional top-level `annotations` section declares annotation namespaces: the names source can use with `#annotate`, their typed arguments and presence rules, and optional `data_size` and `value_range` constraints on the annotated symbol. See [Annotations](Annotations#declaring-annotations-in-the-configuration).

## Output Formats
The optional top-level `output_formats` section declares pretty-print formats for this instruction set, each a template with sections written by generators (Intel HEX records, a listing, rows of bytes, a byte table, or one line per annotated symbol). Each becomes a `-t` value for this configuration. The optional `output_format_shared` section holds definitions that several formats share, including memory zones and constants that exist only while such a format is selected. See [Output Formats](Output-Formats#defining-formats-in-the-configuration).

A configuration that uses `annotations` or `output_formats` should set `general.min_version` to `0.9.0` or later.

## Migrations
The optional top-level `migrations` section declares the assemblers whose source [`bespokeasm migrate`](./Installation-and-Usage#migrating-source) can convert to this instruction set's language. Each key names a *dialect*, the value given to `--from`, and holds a `description` and a list of `rules`. The rules run in the order listed; a rule with no parameters may be written as its bare name.

```yaml
migrations:
  oldasm:
    description: The assembler the monitor was first written for
    rules:
      - colonless_labels
      - rename_directives: {include: '#include', org: '.org', dw: '.2byte'}
      - drop_directives: [cpu, list]
      - local_labels: {prefix: '@'}
      - anonymous_labels
      - unsupported:
          - {macro: [endm, endmacro]}
          - section
```

The rule kinds are built into BespokeASM; a configuration chooses among them and sets their parameters. A rule converts code only: it never changes the text of a string or comment, except `string_escapes`, which is about strings. What a rule can't convert is kept as a `; MIGRATE:` comment and reported.

| Rule | Parameters | Converts |
|:--|:--|:--|
| `rename_directives` | mapping of source name to BespokeASM directive | A directive to another name, keeping its arguments: `.include "x"` → `#include "x"`, `dw 1` → `.2byte 1`. A target may add fixed arguments: with `{even: '.align 2'}`, `even` → `.align 2`. A source name matches with or without a leading `.` or `#`, in any case. A bare word matches only where it can't be an instruction or the name being assigned in `name = value`. The target must be a BespokeASM directive, written with its `.` or `#`, or one of the configuration's [directive aliases](#general). |
| `drop_directives` | list of directive names | A directive that means nothing to BespokeASM, such as one selecting a CPU or a listing option. The line becomes a comment. |
| `unsupported` | list of directive names, or of `{start: end}` blocks | A directive BespokeASM can't express, reported. A block, such as `{macro: endmacro}`, reports every line from its first directive to its last, so a macro's body isn't assembled where it is defined; `{repeat: [endr, endrep]}` accepts either ending. A later line that uses a block's name, such as a macro's, is reported too. |
| `local_labels` | `prefix` or `suffix` | A local label to BespokeASM's `.name`: `@loop` with `prefix: '@'`, or `loop$` and `1$` with `suffix: '$'`. A label that would become a directive's name, such as `.byte`, is reported. |
| `anonymous_labels` | none | Anonymous labels: a lone `:` where a label goes defines one, `:+` refers to the next, `:++` to the one after it, and `:-` and `:--` count back. Each becomes a generated local label, `.anon_1` and so on. A reference that crosses another label is reported, since a local label can't reach past one. |
| `colonless_labels` | none | A label in the first column written without a colon: `loop  dex` → `loop: dex`. A name followed by `=`, `equ` or `set` is an assignment and is left as it is. |
| `origin_assignment` | `symbol` (default `*`) | An origin set by assigning to the current address: `*= $8000` → `.org $8000`. |
| `origin_phases` | none | For an assembler whose `.org` sets only the address code is assembled for, leaving where its bytes go to a linker: a `.org` before any bytes, which states where the code is loaded, stays; a later one becomes [`.phase`](./Assembly-Language-Syntax#phase). Runs after the renames, on `.org`. |
| `operand_prefixes` | `drop` and `unsupported` lists | Address-size prefixes on operands. A prefix in `drop`, such as one forcing a short address that value selection picks anyway, is removed; one in `unsupported` is reported. |
| `assignment_operators` | list of operators | Another assignment operator to `=`: with `[':=']`, `COUNT := 3` → `COUNT = 3`. |
| `current_address_symbol` | `symbol` | Another current-address symbol to [`*`](./Assembly-Language-Syntax#current-address): with `symbol: '$'`, a standalone `$` → `*`, while `$7C` stays a hex literal. |
| `string_escapes` | `doubled_quotes: true`, `backslash: literal` | Another way of writing a character in a string to BespokeASM's escapes. With `doubled_quotes: true`, a quote written twice: `'IT''S'` → `'IT\'S'`. With `backslash: literal`, for an assembler where a backslash is a plain character: `"C:\"` → `"C:\\"`. |
| `char_literals` | `double_quoted: true` | A single character in double quotes, used as a number, to a character literal: `"a"` → `'a'`. |
| `split_statements` | none | For an assembler where whitespace and commas separate elements, so several statements may share a line: puts each directive, each run of data and each label that isn't at the start of its line on a line of its own, except a label that ends a line after an origin (`.org $80 count:`). Instructions that share a line stay together, and their operands get commas. Operands written on the next line join their instruction. A label written before an operand, which self-modifying code uses to name the operand's bytes, becomes an [operand label](./Assembly-Language-Syntax#operand-labels): `ldi` followed by `value: 0xff` becomes `ldi @value: 0xff`. A mnemonic written as a value is that instruction's opcode. Uses the instruction set's operand counts. |
| `terminated_strings` | none | String data ending in the instruction set's string terminator to the `.cstr` it is: `.byte "Ready", 10, 0` → `.cstr "Ready\n"`. Where `split_statements` took such data off an instruction and the instruction set has [embedded strings](./Assembly-Language-Syntax#embedded-strings), it goes back on the instruction's line as one: `jps print "Ready\n"`. Only strings and the bytes for a tab, line feed or carriage return are joined; other data stays `.byte`. Runs after `string_escapes`. |
| `bare_data` | `sizing` | Some assemblers treat a line of values with no directive as data, such as `0x41, "hi", start`. This rule adds the directive. Each value goes in a `.byte` or `.2byte`, and values next to each other with the same size share one directive: `0x41, "hi", start, 0x1234, 7` becomes three lines, `.byte 0x41, "hi"`, `.2byte start, 0x1234` and `.byte 7`. `sizing` says how to tell each value's size. Its only value is `as_written`. A value takes one byte if it is a string (one byte per character), a character, a low or high byte (`<x` or `>x`), a hex number with one or two digits, or a decimal number from -128 to 255. Anything else takes two bytes, such as a label, `*`, or a larger number. |
| `muted_origin` | `image_start` (optional) | Some assemblers keep two separate addresses: the **code address**, which labels and instructions get, and the **output address**, where the next byte is written. In those assemblers, `#org` while output is muted changes only the code address. So `#mute`, then `#org 0xfc00`, then `#emit` means: assemble the code that follows as if it runs at 0xfc00, but write its bytes right after the bytes before it. BespokeASM does that with [`.phase 0xfc00`](./Assembly-Language-Syntax#phase). In BespokeASM, `.org` always changes both addresses, so this rule replaces those three lines with `.phase 0xfc00`. It also handles three other differences:<br>• In those assemblers, `*` is the output address, not the code address. If a line inside the phase uses `*`, and no label or instruction comes after it before the next `#org`, the rule puts a `.dephase` before that line, so `*` gives the same value in BespokeASM. Otherwise it reports the line.<br>• Data between `#mute` and `#emit` changes the code address but not the output address. How far apart that leaves them is only known after assembling, so the rule reports the code after the `#emit`.<br>• `#mute` doesn't nest in those assemblers, but it does in BespokeASM. A second `#mute` before an `#emit`, and an `#emit` with no `#mute` before it, are removed.<br>`image_start` is for an assembler whose output address doesn't start at 0: it gives the output address before the first `#org`. The code address still starts at 0. |

Includes are not followed: `migrate` notes each file the source includes, to be migrated on its own. Output line N is input line N unless a rule, such as `split_statements`, puts a statement on a line of its own; reports always give the input line. A configuration that uses `migrations` should set `general.min_version` to `0.10.0` or later.

## Instructions
The `instructions` section defines supported instruction mnemonics. Each instruction definition consists of three parts: the mnemonic, the instruction arguments, and the instruction byte code. This section is a key/value dictionary where the keys are the mnemonic strings and the values are dictionaries defining the instruction's arguments and byte code.

| Option Key | Value Type | Description |
|:-:|:-:|:--|
| `aliases` | list[string] | _(Optional)_ A list of alternative mnemonics for this instruction. Each alias is accepted as a valid mnemonic in assembly source and language extensions, and generates the same code as the root mnemonic. All aliases must be globally unique across all mnemonics and aliases. |
| `bytecode` | dictionary | A dictionary that describes the base byte code for this instruction that should be emitted to indicate the instruction. The key and values that must be present are:<p></p><ul><li>`value` - The value of the byte code</li><li>`size` - The bit size of the byte code. The value will be masked to this bit size.</li><li>`endian` - _(Optional)_ The endian of the instruction prefix byte code. Useful only if the instruction byte code bits size is greater than 8. Defaults to the `general` endian setting.</li><li>`suffix` - _(Optional)_ Defines a byte code fragment that will be appended to the byte code built by the base byte code augmented by operand sourced byte code fragments. This Is itself a dictionary that contains the `value` and `size` keys with similar meaning, but scoped to the suffix alone. A suffix is only created if this configuration is set.</li></ul>This base byte code can be augmented by instruction operands in order to form the finalized byte code for the overall instruction.  |
| `operands` | dictionary | A dictionary that configures the set of operands that are allowed for this instruction mnemonic. The key and values that are used in this dictionary are described in the table below. If not present, then the instruction mnemonic is assumed to have no operands. |
| `variants`| list | *(Optional)* This options allows the specification of one or more alternative configurations for the mnemonic. This is useful when a different instruction byte code prefix should be emitted for a certain operand signature. The value of this key is a list, and each list element is another instruction configuration with `bytecode` and `operands` as specified above. Variant configurations are processed if the operands do not match the main configurations, and then each variant configuration is processed in order present in the list, using the first match found to generate the byte code. Variant dictionaries may also include `mnemonic_decorator`, which makes the decorator part of the mnemonic itself (for example `m+` or `++inc`). |
| `documentation` | dictionary | _(Optional)_ Provides documentation for the instruction. Contains:<br><ul><li>`category` - Instruction category label used to group documentation.</li><li>`title` - Short title or summary.</li><li>`description` - _Optional_ Detailed description (Markdown allowed).</li><li>`modifies` - _Optional_ Array of modification entries. Each entry is a dictionary with the following keys:<ul><li>exactly one of `register`, `memory`, or `flag`, followed by the value/location that is being modified. For `register`, use key entries from the `general.registers` section, and `flag` should use entries from the `general.flags` section.</li><li>`description` - a short description of the change being made.</li></ul></li><li>`examples` - _Optional_ Array of instruction usage examples. Each example is a dictionary with `title`, optional `description` (Markdown allowed), and `code` containing the assembly snippet.</li><li>`cycles` - _Optional_ The integer number of clock cycles this instruction takes.</ul> |
| `flow_effects` | dictionary | _(Optional)_ Maps declared flow-counter class names to integer deltas, supported operand expressions such as `-ARG(0)`, or edge maps such as `{taken: 2, fall_through: 0}`. Root metadata is inherited by variants unless a selected variant overrides it. A class with a custom `source` reads that field instead. Instruction macros cannot declare this metadata. |
| `flow_terminal` | dictionary | _(Optional)_ Maps declared flow-counter class names to `before_effect` or `after_effect` terminal reconciliation. The former checks and closes before the physical instruction delta; the latter applies the delta before checking and closing. |
| `flow_transfer` | string | _(Optional outside flow analysis)_ Assembly control-flow classification. Every selected instruction on a reachable tracked path must declare one of `none`, `conditional`, `unconditional`, `call`, `return`, `indirect`, or `multiway`. See the classification table in the [Flow Counters](#flow-counters) section for the meaning and successor semantics of each value. |
| `flow_target_operand` | integer | Required for `conditional`, `unconditional`, and `call`; forbidden for transfers without a direct target. Zero-based index into the selected variant's source-written operand list identifying the compile-time direct target; the indexed operand's type must be `numeric`, `address`, or `relative_address`. |
| `flow_call_effects` | dictionary | Valid only with `flow_transfer: call`. Maps counter classes to target-independent caller-visible net deltas applied at the call's fall-through state. Values may be zero or nonzero and are ISA contracts taken on faith. A missing active-class summary leaves that value unresolved. |
| `flow_invalidates` | list[string] | _(Optional)_ Declared counter classes whose active instances become indeterminate after the instruction because it directly replaces their physical anchor. Existing coordinates are invalidated and precise use requires `#resume`. Instruction macros cannot declare this metadata; their expanded instructions supply it. |
| `flow_write_operands` | list[integer] | _(Optional)_ Zero-based indexes into the selected variant's source-written operands that identify memory addresses written by the instruction. A known match—or a run-time/unresolved target that might match—a class's `invalidate_on_write` address makes every active instance of that class indeterminate and invalidates its coordinates. Instruction macros cannot declare this metadata; their expanded instructions supply it. |

Instruction variants may also include their own `documentation` block. Variant-level documentation uses the same schema as the top-level instruction documentation and applies only to that operand signature.

When a variant uses `mnemonic_decorator`, the decorator must appear immediately adjacent to the mnemonic in source with no whitespace. The supported decorator types are the same as [operand decorators](#operand-configuration-dictionary): `plus` (`+`), `minus` (`-`), `plus_plus` (`++`), `minus_minus` (`--`), `exclamation` (`!`), and `at` (`@`). The `is_prefix` flag works the same way as operand decorators: `true` means the decorator is written before the mnemonic, and `false` means it is written after the mnemonic. If an instruction also defines `aliases`, the decorated forms apply to those aliases too.

Example:

```yaml
instructions:
  m:
    variants:
      - bytecode:
          value: 0x6
          size: 4
        mnemonic_decorator:
          type: plus
          is_prefix: false
      - bytecode:
          value: 0x7
          size: 4
        mnemonic_decorator:
          type: minus
          is_prefix: false
```

This configuration accepts `m+` and `m-` as distinct source mnemonics even though they share the same root mnemonic `m` in the configuration file.

#### Instruction Aliases

You can define alternative mnemonics (aliases) for an instruction using the `aliases` field in the instruction's configuration. Aliases are treated as first-class mnemonics: they are accepted in assembly source, generate the same code as the root mnemonic, and are included in language extension syntax highlighting. All aliases must be globally unique across all mnemonics and aliases in the configuration.

- The `aliases` field is a list of one or more alternative names for the instruction mnemonic.
- If `aliases` is not present, the instruction has no aliases.
- Aliases are not supported for macros (only for native instructions).

**Example:**

```yaml
instructions:
  jsr:
    aliases: [call, jump_to_subroutine]
    bytecode:
      value: 42
      size: 8
  nop:
    bytecode:
      value: 0
      size: 8
```

In this example, `jsr`, `call`, and `jump_to_subroutine` are all valid mnemonics for the same instruction. Any of these can be used in assembly code, and they will generate the same machine code.
### Instruction Operands Configuration
The `operands` configuration for an instruction requires at least one of `operand_sets` or `specific_operands`, or both.

| Option Key | Value Type | Description |
|:-:|:-:|:--|
| `count` | integer | The number of operands this mnemonic must have. |
| `operand_sets` | dictionary | _(Optional)_ Present if operand sets are used to configure the operands of the mnemonic. Contains the following keys and values:<br><ul><li>`list` - A list of names for the operand sets to be used as the operand options for this instruction. Must have `count` number of items in the list, and the position in the list pertains to the position of the operand.</li><li>`disallowed_pairs` - _(Optional)_ A list of operand name tuples that represents combinations of operands from the configured operand sets that the compiler should not permit. The operand name is the key names of the `operand_values` dictionary for a given operand set. The tuple is expressed as a python-style list. For example, `[a, b]` is used to indicate a disallowed operand set for a mnemonic with two operands where the unallowed operand tuple is `a` from the first operand set in combination with `b` from the second operand set.</li><li>`reverse_argument_order` -  _(Optional)_ A boolean that indicates whether the machine code for the operand arguments should be emitted in reverse order. This is useful when it is more convenient for the microcode to process the last argument first, and then continued reverse order for the rest. Affects all operand combinations for the `operand_sets`, but only has any real impact for instruction operands that need 2 or more arguments emitted. Defaults to `false` if not present.</li><li>`reverse_bytecode_order` -  _(Optional)_ A boolean that indicates whether the byte code for the operands should be emitted in reverse order. The reversing occurs only within the prefix or suffix scope of the operands' byte code. That is, the operands whose byte code gets emitted as a prefix will be reversed separately from the operands that get emitted as a suffix to the base byte code of the instruction. Affects all operand combinations for the operand_sets, but only has any real impact for instruction with 2 or more operands with byte code. Defaults to `false` if not present.</li></ul> |
| `specific_operands` | dictionary | _(Optional)_ A dictionary of specific operand combination configurations that are allowed when assembling this instruction. Takes precedence over the operand combinations allowed in the `operand_sets` configuration for this instruction when both configure the same operand combination. The keys of this dictionary are arbitrary strings used internally to identify a specific operand configuration, and the values are the keys' operand configuration. Each operand configuration is a dictionary that contains the following keys and values:<br><ul><li>`list` - A dictionary of specific operand configurations. The key is an arbitrary string to internally identify the specific operand, and the value is an operand configuration formatted the same as [Operand Configuration Dictionary](#operand-configuration-dictionary).</li><li>`reverse_argument_order` -  _(Optional)_ A boolean that indicates whether the machine code for the arguments of this specific operand configuration should be emitted in reverse order. This is useful when it is more convenient for the microcode to process the last argument first, and then continued reverse order for the rest. Only has any real impact for instruction operands that need 2 or more arguments emitted. Defaults to `false` if not present.</li><li>`reverse_bytecode_order` -  _(Optional)_ A boolean that indicates whether the byte code for the operands should be emitted in reverse order. The reversing occurs only within the prefix or suffix scope of the operands' byte code. That is, the operands whose byte code gets emitted as a prefix will be reversed separately from the operands that get emitted as a suffix to the base byte code of the instruction. Affects all operand combinations configured in this section, but only has any real impact for instruction with 2 or more operands with byte code. Defaults to `false` if not present.</li></ul>|

### Instruction Macros
Instruction macros are a way to make configurable sequences of instructions and then just just use a single instruction (macro) to insert that instruction sequence into the byte code. For example, if the ISA of the computer only has a single byte move instruction named `mov`, a two byte move instruction (macro) named `mov2` can be constructed from the following sequence of instructions:
```asm
     mov [addr1],[addr2]
     mov [addr1+1],[addr2+1]
```
Then, the macro instruction `mov2 [addr1],[addr2]` can be defined such that it expands to this sequence.

**BespokeASM** enables the ability for instruction macros to be defined in the ISA configuration file. Once defined, the macro mnemonic can be used in the assembly code identically to native instruction mnemonics, with the only noticeable difference being that instruction macros generate more byte code than native instructions. What **BespokeASM** does here is essentially run a pre-assembler that expand a macro instruction  into desired set of replacement instruction lines through a string parsing and replacement process. Then the constructed instruction lines are assembled with all the other instruction lines from the assembly code to generate the machine code.

#### Defining Instruction Macros
Macros are defined in the `macros` section of the configuration file. The section is structured similar to the `instructions` section in that the section is a dictionary where the keys are the mnemonic of the macro. Any given macro is defined by a mnemonic, which is used as a key in this section, and a list of one or more configurations, with each configuration allowing for a varying set of operands and corresponding instructions. Each macro entry can be expressed in one of two ways:

1. **Legacy (list) form** - the macro mnemonic maps directly to a list of distinct configurations for that macro. This list is implied to be the `variant` list in the **Dictionary Form** below. All others keys described in the **Dictionary Form** will be set to tyhe default values.
2. **Dictionary form** - the macro mnemonic maps to a dictionary that contains a `variants` key. The value of `variants` is the same list of configurations used in the legacy form. This form allows room for additional macro metadata while keeping the variant definition unchanged.

Either form can be used when defining any given macro within a single configuration file. Regardless of the form used for a macro, the list of configurations for a macro is a list of dictionaries. Each dictionary has two elements, `operands` and `instructions`.

When using the dictionary form, a macro may include a `documentation` block alongside `variants`. The documentation schema matches instruction documentation (`category`, `title`, `description`, `modifies`, `examples`). Each entry in the `variants` list may also include its own `documentation` block with the same fields. The legacy list form does not support macro-level documentation because it has no place for a `documentation` key.

The `operands` section is configured the same as [the `operands` section for instructions](#instruction-operands-configuration) is configured, however it is worth noting that since no byte code is emitted directly from a macro, any configuration provided for a macro's operand's byte code is ignored. The goal of the `operand` section for a macro is simply to define what the allowed types of operands are for a specific macro configurations.

The `instructions` section of a macro definition lists in order the instruction templates that will be used to compile the instruction sequence that the macro will be expanded into. Each instruction is written as is to be assembled, the macro mechanism essentially replaces the macro instruction in the assembly code with the assembly code listed in `instructions`. However, before doing so, certain tokens that may be present in the `instruction` section get replaced with finalized values. The tokens are of the form `@YYY(x)`, where `YYY` is the token label, and `x` is an integer indicating what macro operand will be the source of its value. The first macro operand is represent by `x` being zero to `0`, the second is `1`, and so on. The following macro tokens are supported:

* `@OP(x)` - Generates a value based on the whole string of the `x` macro operand.
* `@ARG(x)` - Generates a value based on the argument numeric expression of the `x` macro operand
* `@REG(x)` - Generates a value based on the register label used in the `x` macro operand.

The specific value emitted by each macro token depends on the operand type that the `x` macro operand is configured to be in the `operands` section of this macro configuration. The following table lists what each macro token will generate for all supported operand types.

| Operand Type | <center>_operand argument_</center><p><center>`@ARG(x)`</center></p> | <center>_operand register_</center><p><center>`@REG(x)`</center></p> | <center>_entire operand_</center><p><center>`@OP(x)`</center></p> |
|:--|:--|:--|:--|
| `numeric` | The original numeric expression | *error* | The original numeric expression |
| `indirect_numeric` | The numeric expression of the indirect address | *error* | The entire operand, including the `[ ]` brackets |
| `deferred_numeric` | The numeric expression of the indirect address | *error* | The entire operand, including the `[[ ]]` brackets |
| `register` | *error* | The register | The register |
| `indirect_register` | The offset expression applied to the register | The register | The entire operand, including the `[ ]` brackets |
| `indirect_indexed_register` | ? | The base register | The entire operand, including the `[ ]` brackets |
| `indirect_indexed_numeric` | The numeric expression before the index | *error* | The entire operand, including its enclosure |
|`enumeration` | The string of the enumeration value | *error* | The string of the enumeration value |
| `numeric_enumeration ` | The numeric expression of the enumeration value | *error* | The numeric expression of the enumeration value |
| `numeric_bytecode` | The original numeric expression | *error* | The original  numeric expression |
| `empty` | *error* | *error* | *error* |

See the table in the original documentation for details on what each token emits for each operand type.

##### Example Macro Definition
To illustrate how to configure a macro, the following shows the dictionary form for the `mov2` example discussed above (remove the `variants` wrapper to use the legacy list form):
```yaml
macros:
  mov2:
    variants:
      - operands:
          count: 2
          specific_operands:
            indirect_indirect:
              list:
                iaddr1:
                  type: indirect_numeric
                  argument:
                    size: 16
                    byte_align: true
                iaddr2:
                  type: indirect_numeric
                  argument:
                    size: 16
                    byte_align: true
        instructions:
          - "mov [@ARG(0)],[@ARG(1)]"
          - "mov [@ARG(0)+1],[@ARG(1)+1]"
```

##### Macro Considerations and Limitations
- Macros cannot define labels or constants, nor use directives. However, they can use predefined labels and constants in expressions.
- Operand labels (`@name:`) are not supported for macros, either in macro definition operands or in macro invocation operands.
- The instructions listed in the `instruction` section of a given instance of a macro definition are tightly coupled to the operands types configured for the macro in the `operands` section. If the instructions do not match what the macro operands would provide, then errors would be generated during assembly. While `operand_sets` can be used to configure a macro's operands, care should be taken to ensure all operands listed in the operand set are consistent with each other in terms of how the macro instructions will use it. If operands are inconsistent, a different configuration for the macro should be created in the list of configurations for a given macro.

# Examples

Example configuration files can be found in [the `examples` directory of the **BespokeASM** repository](https://github.com/michaelkamprath/bespokeasm/tree/main/examples).
