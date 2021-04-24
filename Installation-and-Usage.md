# Requirements
`bespokeasm` requires Python 3.9 or greater. 

# Installation

To install, clone this repository and install using `pip`. Preferably, you have a `python` virtual environment set up when you do this.

```
git clone git@github.com:michaelkamprath/bespokeasm.git
pip install ./bespokeasm/
```

# Usage
Once installed, assembly code can be compiled in this manner:

```
 bespokeasm compile -c isa-config.json awesome-code.asm
```

Note that supplying an instruction set configuration file is required via the `-c`/`--config-file` option.