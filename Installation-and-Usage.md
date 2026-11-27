# Installation

## Recommended: pipx install

[`pipx`](https://pipx.pypa.io/) installs BespokeASM into its own isolated environment and makes the `bespokeasm` command available globally -- no virtual environment management needed. This is the fastest and most convenient way to install.

**Prerequisite:** Python 3.11+ and `pipx`. If you don't have `pipx`:

```sh
python3 -m pip install --user pipx
python3 -m pipx ensurepath
```

Then restart your shell.

**Install directly from the GitHub repository:**

```sh
pipx install git+https://github.com/michaelkamprath/bespokeasm.git
```

**Or install from a wheel** attached to a [GitHub Release](https://github.com/michaelkamprath/bespokeasm/releases):

```sh
pipx install ./bespokeasm-<version>-py3-none-any.whl
```

After installing, enable shell tab completions for the best experience:

```sh
bespokeasm install-completion
```

See the [Shell tab completion](#shell-tab-completion) section below for details.

**Upgrading and removing:**

- Upgrade: `pipx upgrade bespokeasm` (if installed from repo) or `pipx install --force ./bespokeasm-<new-version>-py3-none-any.whl` (if installed from wheel).
- Remove: `pipx uninstall bespokeasm`.

## Standalone binary (no Python required)

If you don't have Python installed, download a standalone binary from the [GitHub Releases](https://github.com/michaelkamprath/bespokeasm/releases) page (e.g., `bespokeasm-<version>-linux-x86_64`, `bespokeasm-<version>-macos-arm64`, `bespokeasm-<version>-macos-x86_64`, or `bespokeasm-<version>-windows-x86_64.exe`).

- On Linux/macOS, make it executable: `chmod +x bespokeasm-<version>-<platform>-<arch>`.
- Run directly, no Python needed: `./bespokeasm-<version>-<platform>-<arch> -c <config.yaml> <source.asm> -n -p`.
- To use the `bespokeasm` command on your PATH:
  - Linux/macOS: rename or symlink to `bespokeasm` in a PATH dir, e.g., `ln -sf /path/to/bespokeasm-<version>-macos-arm64 /usr/local/bin/bespokeasm`.
  - Windows: rename to `bespokeasm.exe` or place it in a folder on PATH.
- To upgrade, download the new binary and replace the old one (or update the symlink). Re-run `chmod +x` on Linux/macOS if needed.

Note: the standalone binary has a slightly slower startup than a `pipx` install due to its self-contained packaging. If you have Python 3.11+ available, `pipx install` is recommended for the best experience, especially for shell tab completion responsiveness.

## Install from source

Install [uv](https://docs.astral.sh/uv/getting-started/installation/) (on macOS: `brew install uv`), then:

```sh
git clone https://github.com/michaelkamprath/bespokeasm.git
cd bespokeasm
uv tool install .
```

This installs BespokeASM into an isolated tool environment and makes `bespokeasm` available from any directory without activating a virtual environment. If uv reports that its executable directory is missing from your PATH, run `uv tool update-shell` and restart your shell.

```sh
bespokeasm --help
bespokeasm install-completion
```

After updating the checkout, reinstall with `uv tool install --force .` from the repository root. To remove the installation, run `uv tool uninstall bespokeasm`.

## Development setup

From the repository root, synchronize the development environment:

```sh
uv sync --locked
uv run --locked bespokeasm --help
```

uv manages `.venv` and installs the project in editable mode together with the default `dev` dependency group, including test, lint, and packaging tools. Run project commands through `uv run`; no manual environment activation is needed.

To also make the CLI available from any directory while developing, run this from the repository root:

```sh
uv tool install --editable .
```

This creates a separate tool environment whose `bespokeasm` command reflects source edits without reinstalling. Keep the checkout at its original location, and use `uv tool update-shell` if uv reports that its executable directory is missing from PATH. If you previously installed BespokeASM as a non-editable uv tool, use `uv tool install --force --editable .` to replace it. Continue using `uv sync --locked` and `uv run --locked` for tests, linters, and builds in the project environment.

Dependencies are declared in `pyproject.toml` and locked in the committed `uv.lock`. Add runtime dependencies with `uv add <package>` and development tools with `uv add --dev <package>`. After manually changing dependencies or the project version, run `uv lock` and commit both files. To deliberately upgrade locked dependencies, run `uv lock --upgrade`, then `uv sync --locked` and the checks below.

The Makefile also uses uv: `make tests`, `make coverage`, `make flake8`, `make pipx-wheel`, `make pyinstaller`, and `make nuitka`. Standalone builds additionally require host tools such as ripgrep (PyInstaller) or a C compiler (Nuitka).

## Shell tab completion

`bespokeasm` ships a helper to install tab completions for bash, zsh, and fish. Use it with the exact command name you run (a symlink on your PATH is best).

### Quick install
```sh
bespokeasm install-completion --shell <bash|zsh|fish> --prog-name bespokeasm
```
- If you omit `--shell`, the command tries to detect your shell.
- `--prog-name` defaults to the executable name being run; set it explicitly if you use a symlink such as `bespokeasm`.

### Where files are written (defaults)
- bash: `~/.local/share/bash-completion/completions/<prog-name>`
- zsh: `~/.zfunc/_<prog-name>`
- fish: `~/.config/fish/completions/<prog-name>.fish`

### Make it persistent
- **bash**: ensure `bash-completion` is installed; restart your shell or run `source ~/.local/share/bash-completion/completions/<prog-name>`.
- **zsh**: add these lines to `~/.zshrc`, then start a new shell (or run the last two lines now). If you reinstall completions later, delete `~/.zcompdump` and re-run `compinit`.
  ```zsh
  fpath=(~/.zfunc $fpath)
  autoload -U compinit
  compinit
  ```
- **fish**: completions in `~/.config/fish/completions/` are auto-loaded; restart fish if needed.

# Usage

## Command Summary

| Command | Description | Config File Environment Variable |
|---------|-------------|-------------------------------|
| `compile` (default) | Compile an assembly file into bytecode | BESPOKEASM_COMPILE_CONFIG_FILE |
| `generate-extension vscode` | Generate a VSCode language syntax highlighting extension | - |
| `generate-extension sublime` | Generate a Sublime Text language syntax highlighting extension | - |
| `generate-extension vim` | Generate Vim syntax highlighting (syntax + ftdetect) | - |
| `docs` | Generate Markdown documentation of instruction set | - |
| `migrate` | Rewrite source written for another assembler into the instruction set's language | - |

---

## Compiling Byte Code
You can now compile code by running either:

```
bespokeasm compile -c isa-config.json awesome-code.asm
```

or, equivalently:

```
bespokeasm -c isa-config.json awesome-code.asm
```

The 'compile' command is the default, so you do not need to specify it explicitly. Other commands (such as 'generate-extension') still require their explicit subcommand.

Supported options to the `compile` command are:
* `--config-file`/`-c` - File path to the JSON or YAML instruction set architecture configuration file. **Required.** Can also be set with the `BESPOKEASM_COMPILE_CONFIG_FILE` environment variable.
* `--binary`/`-b` or `--no-binary`/`-n` - Flag to indicate whether the binary image file containing the compiled byte code should be generated. Defaults to `--binary`.
* `--output-file`/`-o` - File path to where the byte code binary image should be written. If not provided, defaults to the same file path as the input assembly file, with the file extension changed to `.bin`.
* `--binary-min-address`/`-s` - The address of the generated code that should be the first address written to the output file. Defaults to `0`. Useful when generating ROM images for a given address range.
* `--binary-max-address`/`-e` - The address of the generated code that should be the last address (inclusive) written to the output file. Defaults to the maximum address of the generated byte code. If larger than the generated byte code, bytes will be padded using the binary fill value. Useful when generating ROM images for a given address range.
* `--binary-fill`/`-f` - The word value that should be used to fill empty addresses when generating a binary image of a specific size. Defaults to `0`.

These three options take any [numeric literal](./Assembly-Language-Syntax#numeric-literals), such as `32768`, `0x8000` or `$8000`. In most shells, quote a value starting with `$` (`-s '$8000'`) so the shell doesn't treat it as a variable.
* `--pretty-print`/`-p` - When present, will emit a human readable version of the compilation. Does not emit automatically generated fill bytes, but will emit bytes created via directives such as `.zerountil`.
* `--pretty-print-format`/`-t` - The format to pretty print in. The built-in formats are `listing` (the default), `hex`, `intel_hex` and `symbols` (every label and constant as JSON); the instruction set configuration can define more. See [Output Formats](Output-Formats). Giving `-t` without `-p` is a warning.
* `--pretty-print-output` - If pretty-print is enabled, this specifies the output file. Defaults to `stdout`.
* `--verbose`/`-v` - Verbose output. Can be repeated for higher levels of verbosity, for example, `-vvv` will have a more verbose output than `-v`.
* `--warnings-as-errors`/`-W` - Treat warnings as errors and stop compilation. This only affects user-code warnings, not ISA configuration deprecation warnings.
* `--flow-checks`/`-a` or `--no-flow-checks`/`-A` - Enable or disable flow-counter verification and listing annotations. Checks are enabled by default. When disabled, bounds, exit-balance, flow-assertion, and warning checks are suppressed and the pretty listing omits its flow column. An emitted operand or fixed-size data value using `COUNTER()` or a counter-coordinate reference is still resolved automatically; errors that make a requested value unsafe or ambiguous still fail.
* `--include-path`/`-I` - Include a specific directory in the search path for `#include` files in addition to the default search directory (the containing directory of the target assembly file). **Can be specified multiple times.**
* `--macro-symbol`/`-D` - A preprocessor macro symbol definition. Can either be just the symbol name, in which case the value of an empty string is assumed, or a `<symbol-name>=<macro-value>` formatted definition. **Can be specified multiple times.** Not suitable for complex macro definitions; these should be done in code.

## Generating ISA Documentation

You can generate a Markdown documentation file from an ISA configuration using:

```
bespokeasm docs -c <config-file> [-o <output-file>]
```

**Options:**
* `--config-file`/`-c` (required): Path to the YAML or JSON ISA configuration file.
* `--output-file`/`-o`: Path to write the generated Markdown file. If omitted, the output file is created next to the config file with the same base name and a `.md` extension.
* `--verbose`/`-v`: Verbose output. Can be repeated for higher levels of verbosity.

Example:

```
bespokeasm docs -c my-isa-config.yaml
```

### Output Formats and Annotations in Generated Documentation

Generated documentation has an **Output Formats** section that lists every `-t` value the ISA accepts: the built-in formats and any the configuration defines, with their descriptions, required word size, and the memory zones and constants each one predefines. For an ISA that declares `annotations`, an **Annotations** section documents each namespace: its arguments, their presence rules, and its data-size and value-range constraints. Memory zones and constants that only output formats define are marked with those formats, for example *Only with `-t xmin` or `-t xmin_listing`*. See [Output Formats](Output-Formats) and [Annotations](Annotations).

### Flow Counters in Generated Documentation

For an ISA that declares `flow_counters`, generated documentation includes a **Flow Counters** section between Operand Sets and Instructions. It summarizes each counter class's configured contract, entry modes, and the instructions that perform terminal reconciliation. The class properties also identify memory-mapped addresses whose writes invalidate a counter.

Instruction **Modifies** tables also include generated `Counter` rows. These rows report nonzero instruction effects, terminal reconciliation, and declared caller-visible call effects, plus direct or watched-write counter invalidation. They are derived from the effective instruction and variant metadata, including custom counter `source` fields, so they remain consistent with static analysis. Operand-dependent effects are shown as their configured expressions, such as `-ARG(0)`. Edge-dependent effects use named outcomes in declaration order, such as `taken +3 / fall-through +2`.

ISAs without a `flow_counters` section do not receive the section or generated Counter rows.

## Migrating Source

An instruction set configuration can declare other assemblers whose source it can convert, each a *dialect* in its [`migrations`](./Instruction-Set-Configuration-File#migrations) section. `migrate` rewrites one source file from a dialect into the instruction set's language:

```
bespokeasm migrate -c <config-file> --from <dialect> <source-file> [-o <output-file>]
```

**Options:**
* `--config-file`/`-c` (required): Path to the YAML or JSON ISA configuration file.
* `--from`/`-f`: The dialect the source is written in. Leave it out to list the configuration's dialects. Generated ISA documentation lists them too, in a **Source Migration** section.
* `--output-file`/`-o`: Path to write the migrated source. Defaults to `stdout`. `migrate` never overwrites its source file.
* `--verbose`/`-v`: Verbose output.

Each output line is the source line with the same number, converted, unless the dialect puts a statement that shared a line on a line of its own, as it must for an assembler that allows several statements on a line. Reports always give the source line. A line that can't be converted is kept as a comment starting with `; MIGRATE:` and the reason, so nothing is dropped silently: search the output for `MIGRATE:` to find what needs porting by hand. A line that does nothing in this language, such as one selecting a CPU, becomes a plain comment.

A summary goes to `stderr`: how many source lines each rule changed, every reported line by file and line number, and notes such as the files the source includes or a conversion worth checking. Included files are not followed, so migrate each one on its own. The exit status is `0` when no line was reported and `1` otherwise.

Example:

```
bespokeasm migrate -c my-isa-config.yaml --from oldasm monitor.s -o monitor.asm
```

---

## Installing Language Extensions
BespokeASM can generate a language extension for various editors that enables several features such as syntax highlighting and code completion.

The general syntax is:
```sh
bespokeasm generate-extension editor-key -c isa-config.yaml -d /path/to/config/directory
```

Where `editor-key` is one of:
* `vscode` - Visual Studio Code
* `sublime` - Sublime Text
* `vim` - Vim (syntax highlighting + filetype detection)

Supported options for the `generate-extension` command are:
* `--config-file`/`-c` - File path to the JSON or YAML instruction set architecture configuration file. **Required.**
* `--verbose`/`-v` - Verbose output. Can be repeated for higher levels of verbosity, for example, `-vvv` will have a more verbose output than `-v`.
* `--warnings-as-errors`/`-W` - Treat warnings as errors and stop generating the extension. This only affects user-code warnings, not ISA configuration deprecation warnings.
* `--editor-config-dir`/`-d` - The directory where the editor's configuration and extensions are installed. Defaults:
  * `vscode`: `~/.vscode/` - For Cursor, this should be set to `~/.cursor/`
  * `sublime`: `~/`
  * `vim`: `~/.vim/` - For Neovim, this should be set to `~/.config/nvim/`
* `--language-name`/`-l` - The name of the language that is reported to the editor. Defaults to the value provided in the instruction set configuration file.
* `--language-version`/`-k` - The version string of the language that is reported to the editor. Defaults to the value provided in the instruction set configuration file, or `0.0.1` if not present. Should be formatted as a semantic version string. (Unused by Vim, kept for parity.)
* `--code-extension`/`-x` - The file extension to identify code files of this assembly language. Defaults to `asm` if this option is not present.

### Visual Studio Code
Visual Studio Code must be restarted for the installed language extension to take effect.

> [!WARNING]
> Visual Studio Code only uses one extension per file extension. If another extension is already configured for the file extension you chose, VS Code may not activate the BespokeASM-generated extension. If that happens, disable the competing extension for the relevant workspace.

The Visual Studio extension includes a color theme titled "BespokeASM Color Theme" that is tuned for the BespokeASM syntax highlighting. Visual Studio does not have the ability to assign a specific color scheme to specific code languages, however, [this Visual Studio extension](https://marketplace.visualstudio.com/items?itemName=jsaulou.theme-by-language) does enable this sort of feature.

#### Hover documentation
The generated extension provides hover popups for instruction mnemonics/macros and for label/constant references. Hovering a mnemonic shows the ISA documentation. Hovering a source-defined label/constant shows where it was defined (including definitions pulled in via `#include`) and includes a "Go to definition" link. If a referenced predefined constant/data label/memory zone has documentation in the ISA config, the hover shows that predefined documentation. For labels, this includes both standard `label:` definitions and operand-label definitions written as `@name: expr` in supported operands. Instruction macros do not support operand labels, so this label-hover behavior does not apply to macro definition operands or macro invocation operands.

Hovering a directive, such as `.byte` or `#include`, shows its usage. On an `#annotate` line, hovering the namespace shows the namespace's documentation and its arguments, and hovering an argument name or value shows that argument's, on a continuation line too; on a `#verbatim` line, hovering the namespace shows what its blocks are for, and hovering a part shows what the part is for. Code examples in hovers are colored with the extension's syntax.

#### Hover settings (VS Code)
Hover settings are scoped by language ID and can be set in `settings.json` (or via the Settings UI by searching for "BespokeASM"). The keys are generated as `bespokeasm.<language-id>.*` where `<language-id>` is the language id from the generated extension.

Example `settings.json`:

```json
{
  "bespokeasm.<language-id>.hover.mnemonics": true,
  "bespokeasm.<language-id>.hover.labels": true,
  "bespokeasm.<language-id>.hover.constants": true
}
```

You can also override these per-language using VS Code language-specific settings:

```json
{
  "[<language-id>]": {
    "bespokeasm.<language-id>.hover.mnemonics": false,
    "bespokeasm.<language-id>.hover.labels": true,
    "bespokeasm.<language-id>.hover.constants": true
  }
}
```

### Sublime Text
Once generated, move the `.sublime-package` file to the `Installed Packages` directory of the Sublime Text application settings directory. On MacOS, this can be found at `~/Library/Application Support/Sublime Text/Installed Packages`. Of course, this directory can also be used for the `-d` option in the `generate-extension` command. Sublime Text must be restarted for the installed `.sublime-package` file to take effect.

The generated `.sublime-package` file includes a color scheme tuned for the BespokeASM syntax highlighting. It is recommended that this color scheme be assigned to the file type your created the `.sublime-package` file for (e.g., `.asm`). To do that, in Sublime Text open a BespokeASM assembly file, then open the Sublime Text command palette and find/select the "Preferences: Settings - Syntax Specific" command. A JSON editing window will open, then add the following item to the JSON:
```json
    "color_scheme": "your-language-name.sublime-color-scheme"
```
Where `your-language-name` is the language name you configured in the instruction set configuration file used to generate the relevant `.sublime-package` file.

#### Hover documentation
The generated package provides hover popups for instruction mnemonics/macros and for label/constant references. Hovering a mnemonic shows the ISA documentation. Hovering a source-defined label/constant shows where it was defined (including definitions pulled in via `#include`) and includes a "Go to definition" link. If a referenced predefined constant/data label/memory zone has documentation in the ISA config, the hover shows that predefined documentation. For labels, this includes both standard `label:` definitions and operand-label definitions written as `@name: expr` in supported operands. Instruction macros do not support operand labels, so this label-hover behavior does not apply to macro definition operands or macro invocation operands.

Hovering a directive, such as `.byte` or `#include`, shows its usage. On an `#annotate` line, hovering the namespace shows the namespace's documentation and its arguments, and hovering an argument name or value shows that argument's, on a continuation line too; on a `#verbatim` line, hovering the namespace shows what its blocks are for, and hovering a part shows what the part is for. Code examples and names in hovers are colored as the editor colors source, and links open in your browser.

#### Hover settings (Sublime Text)
Hover settings live in the package settings file (the package name matches your language name). You can edit it via **Preferences -> Package Settings -> <your-language-name> -> Settings**, or directly in `Packages/User/<your-language-name>.sublime-settings`.

```json
{
  "hover": {
    "mnemonics": true,
    "labels": true,
    "constants": true,
    "max_width": 0
  }
}
```

Notes:
- `max_width` is the hover popup width in pixels. Use `0` to auto-size based on your editor viewport.
- You can override settings per-view or per-syntax by adding view settings keys such as `"bespokeasm.hover.mnemonics"` or `"bespokeasm.hover.max_width"` in **Preferences: Settings - Syntax Specific**.

### Vim
The Vim generator creates two files under your Vim configuration directory (default `~/.vim/`):
- `syntax/<language-id>.vim`: syntax highlight groups and colors
- `ftdetect/<language-id>.vim`: filetype detection for your chosen code extension (e.g., `*.asm`)

Notes:
- The Vim filetype is derived from your ISA name as `<isa-name>-assembly`, lowercased with dashes removed (e.g., `bespokeasm-test-assembly` -> `bespokeasmtestassembly`).
- After generation, restart Vim or reload your configuration. If using Neovim, the same files work in `~/.config/nvim/`.
- This generator focuses on syntax highlighting and filetype detection; it does not install snippets or language configuration.

You should add the following settings to your `.vimrc` file to ensure that your syntax highlighting is applied to your code files:
```vim
filetype indent plugin on
syntax on
set termguicolors
```
# Contributions
Contributions are welcome. All contributions should pass the configured linters. A `pre-commit` hook can be configured to lint all code at commit time. The configuration can be found in the `.pre-commit-config.yaml` file in this repository. To install:

```sh
cd /path/to/bespokeasm/repository
uv sync --locked
uv run --locked pre-commit install
```

Before submitting changes, run:

```sh
uv run --locked pre-commit run --all-files
uv run --locked pytest -q
```
