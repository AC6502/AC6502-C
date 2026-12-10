# How a C program is put together

The details behind [AC6502-C](../README.md): the headers, the linker configuration, the library, and what each piece
of it costs. Cartridges have a page of their own, [cartridges.md](cartridges.md), and the tools and make targets are in
[building.md](building.md).

Six pieces, five of them shared at the top level:

| File | What it is |
|---|---|
| `6502.h` | The Kernal, the IO registers and the constants, for C (BIOS 1.x, TMS9918A) |
| `6502.inc` | The same thing for ca65 — kept identical to the copy in [AC6502-ASM](https://github.com/AC6502/AC6502-ASM) |
| `6502-VDP.h`, `6502-VDP.inc` | The same pair for BIOS 2.x and the AC6502-PICOVDP — see [Choosing a build](#choosing-a-build) |
| `6502.cfg` | The linker config: where the program, the C stack and the heap go |
| `6502-16K.cfg` | The same, for a cartridge ROM at `$C000` |
| `6502-128K.cfg` … `6502-1M.cfg` | The same, for a banked Flash Cart — generated, see [Banked cartridges](cartridges.md#banked-cartridges) |
| `lib/` | The sources of `6502.lib` and `6502-VDP.lib` — startup, Kernal wrappers, `write()` |
| `<Program>/` | Your `.c`, its Makefile, its README |

## Choosing a build

| | `make` | `make VDP=1` |
|---|---|---|
| Machine | any ACE, TMS9918A | ACE with an AC6502-PICOVDP |
| BIOS | 1.x | 2.x |
| Header | `6502.h` | `6502-VDP.h` |
| Library | `6502.lib` | `6502-VDP.lib` |
| Cartridge startup | `lib/crt0cart.o` | `lib/vdp/crt0cart.o` |
| Flash Cart startup | `lib/crt0cart-flash.o` | `lib/vdp/crt0cart-flash.o` |
| Outputs | `HelloWorld.prg` | `HelloWorld-VDP.prg` |

A source that builds both ways picks its header with the `VDP` macro. The
Makefile passes `-D VDP` for cc65 and `--asm-define VDP` for ca65, since
`cl65 -D` does not reach the assembler:

```c
#ifdef VDP
#include "6502-VDP.h"
#else
#include "6502.h"
#endif
```

`6502-VDP.h` is `6502.h` for BIOS 2.x, section for section: the PICOVDP's
second port pair, its registers, bit fields, status values and font IDs as
`VC_*` names from the card's `SPEC.md`; the video variables (`VID_PEN`,
`VDP_CAPS` ...); and wrappers for the thirteen PICOVDP Kernal entries,
`VdpInfo()` through `VdpStatus()`. There is no Monitor on 2.x, so there are no
`MONITOR_*` names, and `TMS_*` name the sixteen colors of palette row 0.

The two libraries come from the same sources. The PICOVDP wrappers
(`lib/vdp.s`) are only in `6502-VDP.lib`, so a legacy program cannot link a
call its ROM does not have. **Nothing built with `VDP=1` runs on a TMS9918A**;
a legacy build that only calls the Kernal also runs on 2.x.

On 2.x the video console colors every cell. `VideoSetColor()` sets the pen,
the color of text printed from then on, and the border follows the
background; conio's `textcolor()` and `bgcolor()` set the pen the same way.
`waitvsync()` is the Kernal's `WaitVBlank`.

## 6502.h

The C counterpart of `6502.inc`, section for section, name for name. Hardware
registers and system variables are volatile lvalues; every Kernal jump table
entry has a `__fastcall__` wrapper of the same name, which is a JSR and a
register shuffle:

```c
#include "6502.h"

PrintStr("READY.");
VideoSetColor(TMS_LT_GREEN << 4 | TMS_BLACK);
if (HW_PRESENT & HW_SID) { SidPlayNote(0, SID_NOTE_A4); }
```

The IO registers also come as one struct per card, overlaid on that card's base
address, for the cases where a flat macro name cannot say what you mean:

```c
SID.voice[i].freq = SID_NOTE_A4;   /* index the voices, or write both */
GPIO.pcr          = GPIO_PCR_CB2_LO;   /* frequency bytes in one go */
if (ST.status & ST_STATUS_BSY) { ... }
```

`SID.voice[0].freq_lo` is the same address as `SID_V1_FREQ_LO` and compiles to
the same absolute store — the structs are a second view of Section 5, not a
replacement, and the two mix freely. A *variable* index is the one thing that
costs extra, since `SID.voice[i]` has to build a pointer.

Routines that report failure in the carry return `unsigned char` — 0 for
success, 1 for error — so they read as `if (FsLoadFileAddr(...) != 0)`.
Routines that return several values in A/X/Y take a pointer instead
(`RtcReadTime`) or pack the pair into an `unsigned int` (`VideoGetCursor`,
`NvStat`).

`XModemLoad`/`XModemSave` and `StReadSector`/`StWriteSector` have no wrappers:
their arguments are zero page pointers the routine advances in place, which is
not something a C prototype describes well. Drive them through the `XFER_PTR`,
`CF_BUF_PTR` and `CF_LBA` macros, or from assembly.

## 6502.cfg

```
$003A-$00FF   Zero page — the cc65 runtime takes the first 26 bytes
$0800-$77FF   Program: startup, code, rodata, data, bss, then the heap
$7800-$7FFF   C parameter stack, growing down from $8000
```

The zero page window is the range the BIOS documents as free for user
programs. Everything below `$3A` belongs to BASIC, the Kernal or the Monitor,
so a stock cc65 config — which helps itself to `$0080` upwards — would quietly
corrupt the machine underneath you. That is the one thing you cannot get away
without changing.

The C stack here is cc65's parameter stack, not the CPU stack; the CPU stack
stays at `$0100-$01FF` where the hardware puts it. `malloc` takes whatever is
left between the end of BSS and the bottom of the parameter stack, so
shrinking `__STACKSIZE__` hands that space to the heap and vice versa.

## lib/

`6502.lib` is built from `lib/` and holds three things:

**`crt0.s`** — the startup. It emits the same 12-byte tokenized `10 SYS 2060`
stub an assembly `.prg` carries, points `c_sp` at the top of RAM, clears BSS,
runs the constructors and calls `main()`. There is no `KernalInit` in it: a
`.prg` runs on a machine that is already up, with hardware probed, interrupts
enabled and `IO_MODE` set. Returning from `main()` and calling `exit()` both
restore the CPU stack pointer saved on entry and `RTS` back to BASIC.

**`crt0cart.s`** — the same job for a cartridge, which starts from reset with
none of that done. See [Cartridges](cartridges.md). It is built by `lib/` but
deliberately *not* archived into `6502.lib`: it exports the same symbols as
`crt0.s`, and the linker cannot be asked to choose between two modules that
both satisfy `__STARTUP__`. Cartridge Makefiles name `../lib/crt0cart.o` on
the command line, which resolves the import before the library is scanned.

**One module per hardware area** — `chario.s`, `video.s`, `sound.s`, `fs.s`,
`gpio.s`, `serial.s`, `rtc.s`, `system.s`, `print.s`. Split up rather than
combined so a program that only prints a string does not also link the RTC and
the filesystem.

**The parts of cc65's own library that need a machine underneath them.** Each
is the small piece cc65 leaves to the target, and supplying it brings a whole
standard header to life:

| Module | Gives you |
|---|---|
| `write.c` | `<stdio.h>` — everything written goes to `Chrout`, and `'\n'` becomes CR+LF on the way out, so `printf("...\n")` lands where you expect |
| `conio.s` | `<conio.h>` — `clrscr`, `gotoxy`, `cputs`, `cprintf`, `cgetc`, `kbhit`, `cputhex8/16`, `chline`, `cvline`. Output follows `IO_MODE`, so it works on the serial console too |
| `gettime.c` | `<time.h>` — `time`, `localtime`, `gmtime`, `mktime`, `strftime`, `ctime`, backed by the DS1511Y |
| `settime.c` | `clock_settime`, to put a `time_t` back into the clock |

The clock is the one the C64 cannot match: a stock C64 fakes the time from the
jiffy counter and loses it at every reset, while the DS1511Y is battery-backed
and keeps it across a power cycle. `mktime` finishes by subtracting
`_tz.timezone`, and `_tz` defaults to all zeroes, so the RTC is read as UTC
unless a program says otherwise.

`clock()` is deliberately absent. It needs a free-running tick, and this
machine has no counter for one — nor is `CLOCKS_PER_SEC` even defined for
target `none`.

On BIOS 1.x, three conio calls do not fit a TMS9918, which colors the whole
screen rather than each cell: `textcolor()` and `bgcolor()` recolor everything,
`bordercolor()` is the same register as `bgcolor()`, and `revers()` records
the flag but has no attribute to drive. And while conio's *output* follows
`IO_MODE` onto the serial console, its *cursor* is the BIOS's video cursor —
with no video card fitted the text still appears but `wherex()`/`wherey()`
always read 0,0. The comment at the top of `lib/conio.s` spells all of this
out before you rely on any of it.

`video.s` also carries **`waitvsync()`**, which waits for the VDP to finish a
frame so an update lands in the blanking interval. On 1.x the BIOS never reads
the VDP status register and leaves VDP interrupts off, so nothing competes for
the frame flag — but a program that installs its own handler through `IRQ_PTR`
could, so the wait gives up after about five frames rather than hanging. The
VDP build calls `WaitVBlank`, which polls a status register nothing clears.

`6502-VDP.lib` adds **`vdp.s`**, one wrapper for each of 2.x's PICOVDP entries.
Each returns 1 (or 0, or -1 where it also returns a value, as `6502-VDP.h`
says) when there is no PICOVDP or an argument is out of range.

## What it costs

`printf` is the whole formatter; on a 30 KB machine that is worth knowing
about before you put one in a loop:

| Program | `.prg` size |
|---|---|
| `PrintStr` only | 434 bytes |
| The same, plus one `printf` | 2,511 bytes |
| `clrscr` + `cputsxy` + `cputc` | 716 bytes |
| One `cprintf` | 2,189 bytes |
| One `time()` | 2,285 bytes |

`PrintStr` and `Chrout` stay cheap because they are the Kernal's own code,
already in ROM. Reach for `printf` when formatting is what you actually want,
and for `PrintStr`/`PrintDecU16` when it isn't.

`cprintf` is the same formatter as `printf` without the stdio layer under it,
which is worth about 350 bytes and no more — the formatter is the expensive
part either way. Plain conio, with no formatting, is cheap. `time()` costs what
it does because `mktime` is real 32-bit arithmetic; reading `RtcReadTime()`
straight is a fraction of that when a `time_t` is not what you actually need.

252 of that first figure is `write()` and the character I/O module behind it,
which `crt0.s` pulls in unconditionally so that stdio always resolves — see
the comment there for why, and for how to get the bytes back.

