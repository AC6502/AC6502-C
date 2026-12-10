AC6502-C
========

Small programs in C for the AC6502 family of homebrew 65C02 computers, built with [cc65](https://cc65.github.io/),
with the headers and the library that let a C program call the machine's Kernal. Each program is a directory with its
own source, Makefile and README.

**[Website](https://ac6502.org)** · **[Docs](https://docs.ac6502.org/crossdev/cc65)** · **[The programs](#the-programs)**

## What it is

A C program here compiles to exactly what an assembly program does: a `.prg` that loads at `$0800`, carries a BASIC
stub so `RUN` starts it, and returns to BASIC when it finishes. `6502.h` names every Kernal routine, IO register and
constant, so `PrintStr("READY.")` or `SidPlayNote(0, SID_NOTE_A4)` is a call into the BIOS. A C program can also be a
cartridge the machine runs from reset, or a banked Flash Cart: that is a different linker configuration and startup
module, not a different language.

Every program also builds two ways from the same source: `make` for any ACE on BIOS 1.x with a TMS9918A, and `make
VDP=1` for an ACE converted to an [AC6502-PICOVDP](https://github.com/AC6502/AC6502-PICOVDP) on BIOS 2.x. See
[Choosing a build](docs/library.md#choosing-a-build).

## The programs

There is no separate template repository for C: these two are the ones to copy, and they live here because a C
program needs the library and the headers next to it.

| Program | What it is |
|---|---|
| [HelloWorld](HelloWorld/README.md) | Prints "Hello, World!": a `.prg` loaded from BASIC |
| [HelloWorldCart](HelloWorldCart/README.md) | The same greeting as a cartridge ROM, and with `FLASH=` a banked Flash Cart |

## Build and run

Install [cc65](https://cc65.github.io/) (`brew install cc65` on macOS), and for a program that loads from BASIC also
`npm install -g bin2woz cffs-image-tool`. `make run` needs the `6502` command, installed from the
[AC6502-EMULATOR](https://github.com/AC6502/AC6502-EMULATOR) app's Settings → Command Line → Install. Then:

```bash
make                # at the top level: the library, then every program
cd HelloWorld
make                # build it
make run            # run it in the emulator
make VDP=1          # the build for an AC6502-PICOVDP on BIOS 2.x
```

[docs/building.md](docs/building.md) has every make target, including burning a cartridge.

## Banked cartridges

A banked Flash Cart gives a C program 120 KB to just under 1 MB of `const` data, and **less** room for code than a
32 KB ROM cart: 8,186 bytes against 16,378, because everything the C runtime assumes is flat has to live in the fixed
8 KB region. So **you move to a banked cart for the banks, not for the code space.** The rule that keeps one working:
all C code stays in the fixed region, and only `const` data goes in a bank, placed there with
`#pragma rodata-name (push, "BANK01")` and reached with `set_bank()`.

[Banked cartridges](docs/cartridges.md#banked-cartridges) has the whole of it, with why calling a function in a bank
is a trap. The docs' chapter [Bigger cartridges](https://docs.ac6502.org/assembly/flash-carts) explains the Flash
Cart itself.

## More in this repository

- **[docs/library.md](docs/library.md):** how a C program is put together: `6502.h` and `6502-VDP.h`, `6502.cfg`,
  the library in `lib/` (startup, Kernal wrappers, `stdio`, `conio` and `time.h` on the machine's clock), and what
  `printf` and the rest cost in bytes.
- **[docs/cartridges.md](docs/cartridges.md):** cartridges and banked Flash Carts in C.
- **[docs/building.md](docs/building.md):** the tools and every make target.
- **[docs/CONTRIBUTING.md](docs/CONTRIBUTING.md):** adding a program of your own.
- **[AGENTS.md](AGENTS.md):** the checks that keep the headers, the includes and the configs right.

[AC6502-ASM](https://github.com/AC6502/AC6502-ASM) and [AC6502-BAS](https://github.com/AC6502/AC6502-BAS) are the same
kind of collection for assembly and for BASIC. The assembly templates are
[AC6502-PRG](https://github.com/AC6502/AC6502-PRG) for a program in RAM,
[AC6502-CRT](https://github.com/AC6502/AC6502-CRT) for a cartridge or a Flash Cart, and
[AC6502-BIN](https://github.com/AC6502/AC6502-BIN) for raw machine code with no BASIC stub.

AC6502 is a family of five 65C02 computers: see [ac6502.org](https://ac6502.org) and
[the family in the docs](https://docs.ac6502.org/family/).

## License

MIT License — see [LICENSE](LICENSE).
