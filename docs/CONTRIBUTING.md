# Adding a program

A program here is a directory: the top-level Makefile builds `lib/` first and
then picks up anything with a `Makefile` in it, so adding one is the whole of
the mechanism.

1. **Copy the nearest worked example.** [HelloWorld](../HelloWorld) for a `.prg`,
   [HelloWorldCart](../HelloWorldCart) for a cartridge — its `FLASH=` build is
   also the banked one. Name the directory after the program in CamelCase, and
   give the `.c` file the same name.
2. **Change `TARGET` and `EIGHTTHREE` in the Makefile**, and nothing else to
   begin with. `TARGET` is the program name; `EIGHTTHREE` is the at-most-eight
   characters the file is called on a CompactFlash image, which is why
   `HelloWorld` ships as `HELLOWLD.PRG`.
3. **Use the shared headers, configs and library.** Your Makefile reaches the
   top level for all three — `-I ..` for the headers, `-C ../6502.cfg` (or
   `../6502-16K.cfg` for a cartridge) for the config, `../6502.lib` for the
   library — and keeps no copies of its own. `6502.inc` and `6502-VDP.inc` are
   kept identical to [AC6502-ASM](https://github.com/AC6502/AC6502-ASM)'s, and
   `make check` compares each header against its include so the pair cannot
   drift apart.
4. **Build both ways if the program can.** `make VDP=1` picks `6502-VDP.h` and
   `6502-VDP.lib` and writes its outputs with a `-VDP` suffix — see
   [Choosing a build](library.md#choosing-a-build). A program that only calls the Kernal
   needs no VDP build; one that touches the PICOVDP has no legacy build.
5. **Keep the usual targets working:** `make`, `make view`, `make size` and
   `make clean`, plus `woz` and `cf` for a `.prg`, or `eeprom`, `flash`,
   `FLASH=` and `all-flash` for a cartridge.
6. **Write a README for the directory** — what the program does, what hardware
   it needs, and anything surprising about what it costs. The size table in
   [What it costs](library.md#what-it-costs) is the reason: on a 30 KB machine, what a
   program links is worth writing down.
7. **Commit what the source builds, not the disk image.** The `.prg` or `.crt`
   and its `.lst` are committed so a reader can see what comes out without
   installing cc65: for a cartridge, the 32 KB `.crt` and every Flash Cart size
   `make all-flash` builds, with and without `VDP=1`. `.img` and `.map` are in
   `.gitignore`.

Then open a pull request. If the program turned into something with a life of
its own while you were writing it, give it a repository of its own instead and
[add it to the software list](https://docs.ac6502.org/software/)
on the documentation site.

