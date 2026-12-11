# Building the programs

How to build the programs in [AC6502-C](../README.md): the tools and the make targets. Which header, library and
linker configuration each build uses is in [library.md](library.md).

Each program directory contains its own Makefile. To build a program, navigate to its directory and use `make`.

## Prerequisites

### CC65 Compiler

On macOS, install via Homebrew:
```bash
brew install cc65
```

For other platforms or installation methods, refer to the [cc65 project](https://github.com/cc65/cc65).

### bin2woz

Install from NPM (recommended):
```bash
npm install -g bin2woz
```

For more information, see the [bin2woz project](https://github.com/acwright/bin2woz).

### cffs

Install from NPM:
```bash
npm install -g cffs-image-tool
```

The `cffs` tool is used to create CompactFlash disk images and add files to them. It's required for the `make cf` target.

For more information, see the [cffs project](https://github.com/AC6502/AC6502-CFFS).

### 6502 CLI

Installed via the [AC6502-EMULATOR](https://github.com/AC6502/AC6502-EMULATOR) app's Settings → Command Line → Install. Required for the `make run` target.

## Available Targets

- `make` or `make all` - Build the program (`make VDP=1` builds the AC6502-PICOVDP version)
- `make view` - Display hexdump of the built program
- `make size` - Print the segment sizes from the link map
- `make woz` - Create a Wozmon compatible file using [bin2woz](https://github.com/acwright/bin2woz)
- `make cf` - Create a CompactFlash disk image containing the program
- `make run` - Launch the emulator app with the built program loaded (`ROM=path/to/BIOS.bin` boots that BIOS image instead of the bundled one)
- `make clean` - Remove build artifacts

Cartridge projects build a `.crt` instead of a `.prg`, so they have no `woz`
or `cf` target and add one of their own:

- `make eeprom` - Burn the image to a 28C256 with [minipro](https://gitlab.com/DavidGriffith/minipro)
- `make FLASH=128K|256K|512K|1M` - Build a banked Flash Cart image instead — see [Banked cartridges](cartridges.md#banked-cartridges)
- `make all-flash` - Build all four Flash Cart sizes
- `make flash` - Burn a Flash Cart in circuit through the Flash Helper

At the top level, `make` builds `6502.lib` and `6502-VDP.lib` first and then
every program directory, `make VDP=1` builds every program's VDP version, and
`make check` runs the header checks in `tests/` and the banked-config check.
`make configs` regenerates the four banked cartridge configs.

Those configs are this repository's own, written by `tools/make-cart-cfg.mjs`. AC6502-CRT has a generator of the same
name that writes the assembly configs, and both follow one Flash Cart bank layout: a change to that layout is made in
both generators, and both sets of configs are regenerated.

## Example

```bash
cd <directory-name>
make        # Build the program
make size   # See where the bytes went
make run    # Launch the emulator
```

