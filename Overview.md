[Home](Home) > Overview
---

`agb.firm` is the firmware the 3DS runs to play Game Boy Advance games. It is
loaded as a FIRM by the 3DS kernel, takes over the machine, and hands the AGB
block a cartridge image. open_agb_firm replaces it wholesale; this tree
reconstructs it.

## What the firmware does

The 3DS contains a real AGB (Game Boy Advance) SoC, not a software emulator.
AGB_FIRM is the driver for it: it powers the block, copies the ROM into FCRAM
where the block can read it, answers the block's save-bus requests, and captures
the block's video and audio output into the 3DS display and CODEC.

That single sentence explains every limit in
[Hardware limitations](Hardware-Limitations): the block has whatever hardware
Nintendo put in it, and no firmware change can add a pin, a mapper or a serial
connector.

## Architecture

`agb.firm` has four sections and five code modules:

| part | CPU | what it is |
|---|---|---|
| **Process9** | ARM9 | the system module: save proxy, ARM7 stub install, title/media services, FIRM checks |
| **AgbBg** | ARM11 | the back-end: FCRAM/AXI-WRAM mode switch, frame capture and scaling, input, LGY11 |
| **agb_arm11_boot** | ARM11 | raw boot strap that brings up AgbBg |
| **agb_arm11_entry** | ARM11 | 12 KiB entry stub, a jump table |
| **agb_arm9_stub** | ARM9 | stub that runs ahead of the Process9 NCCH |

See [Firmware container](Firmware-Container) for load addresses and sizes, and
[Modules](Modules) for per-module facts and the boot order.

The software surface is small, and that is the point:

| block | base | registers |
|---|---|---|
| **LGY11** | ARM11 `0x10141100` | `mode`, `sleep`, `padcnt`, key overrides (`pad_sel`/`pad_val`), GPIO overrides (`gpio_sel`/`gpio_val`) |
| **LGY9** | ARM9 `0x10018000` | mode, `a7_vector[8]`, GBA save type, save map, RTC, save timings |

Neither block has a GBA serial register, a cartridge bus window, or a way to
read GBA RAM. Everything else is done by running code in the AGB block itself,
which is why [Memory windows](Memory-Windows) and [Link cable](Link-Cable) are
about *where code and data can be placed*, not about registers.

## State of the decompilation

| module | functions | ARM / Thumb | language |
|---|---|---|---|
| Process9 | 1,960 | 69 / 1,891 | ARM:LE:32:v5t |
| AgbBg | 1,013 | 203 / 810 | ARM:LE:32:v6 |
| agb_arm11_boot | 669 | 84 / 585 | ARM:LE:32:v6 |
| agb_arm11_entry | 19 | 13 / 6 | ARM:LE:32:v6 |
| agb_arm9_stub | 484 | 40 / 444 | ARM:LE:32:v5t |

4,145 functions, one `.c` per function. This is **decompiler output, not
original source**: control flow and expressions are recovered, names and types
are not. Functions are `FUN_<address>` until a labelling pass proves a better
name from a string, an SVC number or a call site, and that pass has not been run.
Read [Naming and symbols](Naming-and-Symbols) before quoting a name.

Two limits are recorded rather than hidden:

* global data is emitted as `DAT_xxxxxxxx` macros with a guessed type;
* inline assembly, NEON/VFP-heavy and hand-written routines decompile poorly —
  for those, `asm/<module>.s` is the linear disassembly and is authoritative.

Function discovery is also incomplete, which matters more than the naming:
roughly 34 KiB in Process9 and 40 KiB in AgbBg begin with a Thumb prologue and
are not functions at all. That is why the AGB save service currently has no
xrefs; see [Decompilation pipeline](Decompilation-Pipeline#function-discovery-gaps).

## Where to look first

| question | page |
|---|---|
| How is the image laid out? | [Firmware container](Firmware-Container) |
| Which module does what? | [Modules](Modules) |
| Where is the save bus handled? | [Process9](Process9), [Memory windows](Memory-Windows) |
| Why can't a 32 MiB+ game work? | [Hardware limitations](Hardware-Limitations#rom-larger-than-32-mib) |
| Why can't the link cable work? | [Link cable](Link-Cable) |
| Does the AGB serial port work on a 3DS? | [Link probe](Link-Probe) |
| What can RetroAchievements read? | [RetroAchievements](RetroAchievements) |
| What is still unknown? | [Open questions](Open-Questions) |

Long-form reasoning lives in `docs/`: `01-overview`, `02-pipeline`,
`03-hardware-limitations`, `04-retroachievements`, `05-link-cable`,
`06-firmware-surface`.
