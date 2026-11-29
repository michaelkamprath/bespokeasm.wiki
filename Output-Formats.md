# Output Formats

Besides the binary image, **BespokeASM** can write a human- or tool-readable version of an assembly, called a pretty-print format. Select one with `-p` (`--pretty-print`) and `-t` (`--pretty-print-format`):

```sh
bespokeasm compile -c isa.yaml -n -p -t intel_hex program.asm
bespokeasm compile -c isa.yaml -n -p -t symbols --pretty-print-output program.json program.asm
```

The text goes to stdout unless `--pretty-print-output` names a file. Without `-t`, the format is `listing`.

**BespokeASM** has several **built-in** formats. An instruction set configuration can also **define** its own formats, which exist only for that configuration; several of the example configurations in the **BespokeASM** repository do. Generated ISA documentation (`bespokeasm docs`) lists every format an instruction set accepts, and shell completion offers them for `-t`.

* `-t` names are checked after the configuration loads. A name the configuration does not define is an error that lists the available formats.
* Built-in names match without regard to case (`-t Intel_Hex`); names a configuration defines must match exactly.
* Giving `-t` without `-p` is a warning.

## Contents

- [Output Formats](#output-formats)
  - [Contents](#contents)
  - [Built-in formats](#built-in-formats)
    - [Replacing `listing`](#replacing-listing)
    - [`-t symbols`](#-t-symbols)
  - [Defining formats in the configuration](#defining-formats-in-the-configuration)
    - [Templates](#templates)
  - [Generators](#generators)
    - [`listing` options](#listing-options)
    - [`rows`](#rows)
    - [`byte_lines`](#byte_lines)
    - [`exports`](#exports)
    - [`verbatim`](#verbatim)
  - [Tables](#tables)
  - [Shared definitions and format-scoped names](#shared-definitions-and-format-scoped-names)
    - [Format-scoped memory zones and constants](#format-scoped-memory-zones-and-constants)
  - [Warnings](#warnings)

## Built-in formats

| Format | Output |
| --- | --- |
| `listing` | The source listing: line numbers, addresses, assembled bytes, source and comments. [`#annotate listing`](Annotations#the-listing-namespace) shapes it, and [its options](#listing-options) set how it shows long lines. A configuration may replace it. |
| `hex` | A text hex dump of the assembled bytes. |
| `intel_hex` | Intel HEX encoding of the assembled bytes. |
| `symbols` | Every label and constant as JSON, with its annotations. |

`listing`, `hex` and `intel_hex` are defined formats, written in the same schema a configuration uses ([`builtin_formats.yaml`](https://github.com/michaelkamprath/bespokeasm/blob/main/src/bespokeasm/assembler/output_format/resources/builtin_formats.yaml)). `hex` and `intel_hex` need 8-bit words.

### Replacing `listing`

A configuration may define a format named `listing`, written in lower case. It replaces the built-in `-t listing` for that instruction set, which is how an instruction set gives the listing its own defaults:

```yaml
output_formats:
  listing:
    documentation:
      description: Source listing, with long lines wrapped at 96 characters.
    template: "{listing}"
    sections:
      listing:
        generator: listing
        overflow: wrap
        width: 96
```

No other built-in format can be replaced.

`minhex` was a built-in format before **BespokeASM** 0.9.0. It is now defined by [the Minimal CPU example configuration](https://github.com/michaelkamprath/bespokeasm/tree/main/examples/slu4-minimal-cpu).

### `-t symbols`

`symbols` writes JSON for other tools. Symbols that the configuration predefines come first, naming the configuration file and with a null `line`; then every label and constant in source, in the order they are defined.

```json
{
  "format": "bespokeasm-symbols",
  "format_version": 1,
  "bespokeasm_version": "0.9.0",
  "isa": { "name": "my-cpu", "version": "1.0.0", "word_size": 8, "address_size": 16 },
  "source_file": "program.asm",
  "symbols": [
    { "name": "STACK_TOP", "kind": "constant", "scope": "global", "value": 61440,
      "file": "isa.yaml", "line": null, "annotations": {} },
    { "name": "pa", "kind": "label", "scope": "global", "value": 275,
      "file": "program.asm", "line": 27,
      "annotations": { "export": { "arguments": { "kind": "var", "type": "int" }, "resolved_symbols": {} } },
      "data": { "size": 2, "words": [0, 0] } }
  ]
}
```

* `kind` is `label` or `constant`; `scope` is `global`, `file` or `local`; `value` is a label's address or a constant's value.
* `file` is relative to the main source file's directory.
* `annotations` holds each namespace's arguments, with defaults applied, and the resolved value of each `symbol`-typed argument. An argument that was not given and has no default is left out.
* An annotated label also has `data`: the size, in words, and the words of its [data run](Annotations#a-labels-data).
* `verbatim` lists every [verbatim block](Annotations#verbatim-blocks) in source order, each with its `namespace`, `part` (`null` when it names none), `file`, `line` and `text`.

## Defining formats in the configuration

A top-level `output_formats` section declares formats. Each becomes a `-t` value for that configuration. A format is a **template** with named **sections**; each section runs one **generator** and sets its options.

The examples on this page define a `script` format for a script that calls the assembled code: a declaration for each symbol carrying the `export` [annotation](Annotations) (declared under [Declaring annotations in the configuration](Annotations#declaring-annotations-in-the-configuration)), the script text from the source's [verbatim blocks](Annotations#verbatim-blocks), then the assembled code as Intel HEX.

```yaml
output_formats:
  script:
    documentation:
      description: A script that declares the exported symbols, then the assembled code.
    requires_word_size: 8
    template: |
      # {source_file}: generated by BespokeASM {bespokeasm_version} ({isa_name} {isa_version})
      {?{header}

      }{symbols}{?

      {script}}

      code
      {code}
    sections:
      code:
        generator: intel_hex
      symbols:
        generator: exports
        annotation: export
        order: address
        lines_key: kind
        lines:
          addr: "address {name} = 0x{?{address:04x}}{?{value:04x}}"
          var: "{type} {name}{?[{count}]} at 0x{address:04x}"
          const: "const {type} {name} = {value}"
      header:
        generator: verbatim
        namespace: export
        part: header
      script:
        generator: verbatim
        namespace: export
```

For a source with a routine, three `int` variables and a constant annotated with `#annotate export`, a `#verbatim export header` block and a `#verbatim export` block, this writes:

```
# program.asm: generated by BespokeASM 0.9.0 (my-cpu 1.0.0)
# AddLib

address AddW = 0x0100
int pa at 0x0113
int pb at 0x0115
int pr at 0x0117
const int MAXARG = 1000

def Add(int a, int b):
  pa = a
  pb = b
  call AddW
  return pr

code
:10010000761301A415017E1701761401F316017E02
:0901100018016900000000000064
:00000001FF
```

| Key | Meaning |
| --- | --- |
| `documentation.description` | Shown in the generated ISA documentation. |
| `requires_word_size` | Selecting the format on an instruction set with another word size is an error. |
| `template` | The text of the output, with fields. |
| `sections` | The named sections the template places, each a generator and its options. |
| `shared` | A shared set to start from (see [Shared definitions](#shared-definitions-and-format-scoped-names)). |
| `predefined` | Memory zones and constants that exist only while the format is selected. |

A format may not have the name of a built-in format, except [`listing`](#replacing-listing). A configuration that declares formats should set `general.min_version` to `0.9.0` or later.

### Templates

A template is text with `{field}` or `{field:spec}` placeholders, where `spec` is a [Python format spec](https://docs.python.org/3/library/string.html#formatspec) such as `04x`, `>8` or `03o`. Fields are fixed names, not expressions.

* The template's fields are `source_file`, `isa_name`, `isa_version` and `bespokeasm_version`, plus one field per section, which takes no format spec. A section may not be named like a template field.
* A section's text never starts or ends with a blank line; the template decides the spacing around it.
* `{?...}` is an **optional group**: it is written only when every field inside it has a value. `{name}{?[{count}]}` gives `buf[16]` when `count` is 16, and `pa` when there is no count. Groups do not nest. A group can hold a section, which has a value when its text is not empty: the `script` template above writes the blank line before `{script}` only when the source has `#verbatim export` blocks, and the one after `{header}` only when it has `#verbatim export header` blocks.
* A field with no value prints as nothing, and its format spec is not applied.
* Literal braces are written `{{` and `}}`.

Template mistakes, such as an unknown field or a format spec that cannot apply to it, are configuration errors.

## Generators

| Generator | Output | Options |
| --- | --- | --- |
| `intel_hex` | Intel HEX records, as `-t intel_hex`. Needs 8-bit words. | none |
| `hex` | A text hex dump, as `-t hex`. Needs 8-bit words. | none |
| `byte_list` | Comma-separated `0x..` bytes, for a format that embeds a blob. Needs 8-bit words. | none |
| `listing` | The source listing, as `-t listing`, with `#annotate listing` applied. | [`overflow`, `width`](#listing-options) |
| `rows` | Rows of bytes, with an address line at each `.org`. Needs 8-bit words. | `bytes_per_row`, `row_prefix`, `byte`, `org_line` |
| `byte_lines` | A table with one row per assembled byte. Needs 8-bit words. | `columns`, then `separator`, `header_rule`, `rule_separator` |
| `exports` | One line or table row per symbol that carries an annotation. | see below |
| `verbatim` | The text of [verbatim blocks](Annotations#verbatim-blocks). | `namespace`, `part`, `separator` |

Using a generator that needs 8-bit words on another word size, leaving out a required option, or giving an option the generator does not take is a configuration error.

### `listing` options

`overflow` says how the listing shows a line whose source text is wider than `width` characters. With `none`, the default, the instruction column is as wide as the widest line. With `wrap`, the text continues on the rows below, broken after a comma or a space outside quotes, next to the line's further bytes. With `truncate`, it is cut short and ends in `...`. `width` is a whole number, at least 16, and defaults to 80. A line in the column's width is shown as written either way.

Both options are also **source options**: source can set them for its lines with [`#output-format`](Assembly-Language-Syntax#output-format-options), as in `#output-format listing overflow=wrap width=96`. The values in a format's definition are its defaults, used where source sets none. Generated ISA documentation lists each format's source options with this instruction set's defaults.

### `rows`

All four options are required.

| Option | Meaning |
| --- | --- |
| `bytes_per_row` | The most bytes in a row. |
| `row_prefix` | Text at the start of each row. |
| `byte` | A template for each byte, with the field `byte`. |
| `org_line` | A template written on its own line at each `.org`, with the field `address`. The current row ends first. |

Muted lines (`#mute`) are skipped. For example:

```yaml
code:
  generator: rows
  bytes_per_row: 16
  row_prefix: ":"
  byte: "{byte:02x} "
  org_line: "{address:04x}"
```

```
8000
:0e fe 16 ff ff 0e 13 36 0e 80 36 38 24 80 37 37
:14 05 80 48 65 6c 6c 6f 2c 20 57 6f 72 6c 64 21
```

### `byte_lines`

One table row per assembled byte, in address order, using the [table](#tables) options. Its fields are:

| Field | Value |
| --- | --- |
| `label` | The labels at that address, separated by spaces, on the line's first byte. |
| `address` | The byte's address. |
| `byte` | The byte. |
| `source` | The line's instruction text, on its first byte only. |
| `comment` | The line's comment, on its first byte only. |

Muted lines are skipped but keep their addresses, so the table has a gap there. Data that the configuration predefines (`predefined.data`) is not listed.

### `exports`

One line, or one table row, per symbol that carries an [annotation](Annotations).

| Option | Meaning |
| --- | --- |
| `annotation` | **Required.** The annotation namespace to export. |
| `order` | `source` (default): in the order symbols are defined. `address`: labels in address order, then constants in the order they are defined. |
| `unique` | `name`: two exports with one name is an error. |
| `name_pattern` | A regular expression every export name must match. |
| `reserved_names` | Names no export may have. |
| `comment_field` and `comment_prefix` | With line templates: when the named field (such as a `description` argument) has a value, each of its lines is written above the export's line, starting with `comment_prefix` (such as `"# "`). Not with `columns`. |
| `blank_line_after` | With line templates: names a boolean argument. An export that sets it is followed by a blank line (except the last), so the source groups the declarations. For example, with `blank_line_after: gap`, `#annotate export kind=const type=char gap` is followed by a blank line. Not with `columns`. |
| `value_map` | Rewrites enum argument values in the output, as `{ type: { str: char } }`. Lines and table cases are still chosen by the source value. |
| `lines_key` and `lines` | Line templates: `lines_key` names an enum argument, and `lines` gives a template for each of its values. |
| `columns`, `separator`, `header_rule`, `rule_separator` | A [table](#tables) instead of line templates. |

An `exports` section has either `lines_key` and `lines`, or `columns`, never both. Each export has these fields:

| Field | Value |
| --- | --- |
| `name` | The annotation's `name` argument, if it has one, else the symbol's name. Checked against `name_pattern`, `reserved_names` and `unique`. |
| `symbol` | The symbol's name. |
| `address` | A label's address; empty for a constant. |
| `value` | A constant's value; empty for a label. |
| `size` | The size of a label's data run, in words; empty when it has none. |
| `words` | The words of a label's data run, in hex, separated by spaces. |
| every argument | Each annotation argument. A `symbol`-typed argument is its resolved value; a count that the data set reads like a written one. An argument that was not given and has no default is empty. |

An annotation argument may not be named like one of these fields, except `name`.

### `verbatim`

Every `#verbatim <namespace>` block of one namespace and part, in source order, with included files' blocks where they are included.

| Option | Meaning |
| --- | --- |
| `namespace` | **Required.** An annotation namespace that accepts verbatim blocks (`verbatim` in its declaration). |
| `part` | A part the namespace declares: the section writes the blocks that name it, such as `#verbatim export header`. Without `part`, the blocks that name no part. |
| `separator` | The text between two blocks. Default: `"\n\n"`, one blank line. |

Each block is written as it is in the source, except that trailing spaces are removed and the blank lines at its start and end are dropped. A source with no blocks gives an empty section.

## Tables

`byte_lines`, and `exports` with `columns`, write a table.

```yaml
columns:
  - { field: address, header: Loc, format: "03o" }
  - { field: byte, header: Data, format: "03o" }
  - { field: label, header: Label, min_width: 8 }
  - { field: source, header: Contents, min_width: 16 }
  - { field: comment, header: Comments }
separator: " | "
header_rule: "="
```

```
Loc | Data | Label      | Contents          | Comments
==================================================================================
004 | 023  | init       | ld a, 1           |
005 | 001  |            |                   |
006 | 034  |            | ld [OUTPUT], a    | init the screen display
007 | 200  |            |                   |
010 | 367  | .loop      | jm left_loop      | call left_loop function
```

Each column names a `field`, or a list of fields, of which the cell shows the first that has a value (`field: [address, value]`). A column can also set:

| Key | Meaning |
| --- | --- |
| `header` | The column's header. Default: empty. The header row is written unless every header is empty. |
| `format` | A Python format spec for the value, such as `03o` for octal. |
| `align` | `left` (default) or `right`. |
| `min_width` | The column's least width. Default 0. |

In an `exports` table, a column can instead choose its field per row, the table counterpart of `lines_key`: `by` names an enum argument, and `cases` maps its values to a `field` and `format`. A row whose value has no case gets an empty cell.

```yaml
- header: value
  by: kind
  cases:
    addr: { field: address, format: "#06x" }
    const: { field: value }
```

Layout:

* Each column is as wide as the largest of its `min_width`, its header and its widest formatted value. The last column is not padded, and trailing spaces are removed.
* `separator` goes between columns. Default: two spaces.
* `header_rule` (one character) draws a line under the header row.
* `rule_separator` goes between columns in that rule, such as `-+-` under a `" | "` separator.
* When only one of `separator` and `rule_separator` is set, the other gap takes its width: spaces in the rows, or rule characters in the rule.

## Shared definitions and format-scoped names

Several formats often need the same definitions. A top-level `output_format_shared` section holds named **sets**; a format names one with `shared` and adds or overrides items for itself.

```yaml
output_format_shared:
  script:
    requires_word_size: 8
    predefined:
      memory_zones:
        - name: SCRIPT_CODE
          start: 0x0100
          end: 0x0FFF
    sections:
      symbols:
        generator: exports
        annotation: export
        unique: name

output_formats:
  script:
    shared: script
    template: ...
    sections:
      code:
        generator: intel_hex
      symbols:
        order: address
        lines_key: kind
        lines: ...
  script_listing:
    shared: script
    template: ...
    sections:
      code:
        generator: listing
      symbols:
        columns: ...
```

* A format is its set with the format's own keys applied over it. `predefined` merges by item name: the same name replaces the set's item, a new name adds one. `sections` merges by section name, and then by option key.
* A set can hold any format key except `template`, `documentation` and `shared`.
* A section of the set that a format's template does not use is not part of that format; it is not checked there.
* An error in a merged value names the key where it was written, in the set or in the format.

### Format-scoped memory zones and constants

A format's or set's `predefined` section declares `memory_zones` and `constants`, with the same keys as the top-level [predefined](Instruction-Set-Configuration-File#predefined-values) ones. They **exist only while a format that defines them is selected**: the assembler adds them before it reads the source, and then they act like top-level ones.

Using one when no such format is selected is an error that names the formats that define it. So source that uses a format-scoped name compiles only with one of those formats, and not with a built-in one. That is one reason to define a listing format that shares the set, like `script_listing` above.

Source that should also build with other formats can choose its lines with the [`__OUTPUT_FORMAT__`](Assembly-Language-Syntax#output-format-symbol) preprocessor symbol, which names the selected format: for example, `#if __OUTPUT_FORMAT__ == script` around the `.memzone SCRIPT_CODE` line, with an `.org` for other builds after `#else`.

* A format-scoped name may not reuse a top-level predefined name, name the `GLOBAL` zone, or appear twice in one list.
* Two formats may define the same constant with different values, so their builds can assemble different bytes. Keeping them consistent is up to the configuration.

## Warnings

Configuration problems are errors, reported by key path when the configuration loads. These are warnings instead, and become errors with `-W`:

* `-t` given without `-p`.
* A section the template never uses.
* A shared set that no format uses.
* `header_rule` when no column has a header.
* `separator` and `rule_separator` of different widths, so the rule does not line up with the columns.
* An `exports` section whose annotation no symbol carries.
