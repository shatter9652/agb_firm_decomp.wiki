[Home](Home) > [Overview](Overview) > [Modules](Modules) > Process9
---

Process9 is the ARM9 system module in FIRM section 3. It has the same lineage as
the native FIRM's Process9 — file system, media, FIRM signature and whitelist
checking — plus everything AGB-specific. It is the only code that can touch the
GBA save hardware, because the save bus is remapped into the ARM9 address space
through LGY9.

## Facts

| | |
|---|---|
| NCCH program id | `0004013000003000` |
| NCCH location | `0x08013E00` (section 3 + `0xD600`) |
| Import base | `0x08020000` |
| Code bytes | 257,000 |
| Functions | 1,960 (69 ARM, 1,891 Thumb) |
| Symbol rows | 3,642 in `symbols/Process9.csv` |
| Language | ARM:LE:32:v5t |
| Generated page | `processes/Process9.md` |
| Function index | `functions/Process9/index.md` |

Not one function has a non-`FUN_` name: `make label` has not been run against
the project, so the SVC and string evidence that would name them is still
sitting in the image.

## What it owns

| job | where it shows up |
|---|---|
| **GBA save proxy** — load/store the save image, per-part timing, RTC | writes to `0x08080000` (the ARM9 save aperture), the `gba_save_*` registers at LGY9 `0x10018000` |
| **ARM7 stub install** — put the stub where the AGB block executes it | the `0x080BFE00` / `0x03007E00` literal pair |
| AGB mode descriptor | the block at `0x08030684` |
| The usual ARM9 services | file system, media, FIRM checks |

The save bus is the only bidirectional channel between the GBA and the ARM9, and
`gba_save_map` is what toggles it — so any feature that needs to read GBA state
(RetroAchievements) or push data into it (a link shim) either uses this aperture
or the IWRAM window. Both are mapped out in
[AGB memory windows](Memory-Windows).

## The AGB descriptor at `0x08030684`

Seventeen 32-bit literals sit in a 68-byte gap between `FUN_0803063c` (a
`memset`) and `FUN_080306c8`. **No instruction in the current export references
the block**, which is a function-discovery failure, not proof that the data is
inert — two verified misses elsewhere in Process9 are enough to explain it (see
below).

| literal | reading |
|---|---|
| `0x10018000` | LGY9 base |
| `0x10141100` | LGY11 base (ARM11 side) |
| `0x10018104` | LGY9 + `0x104` |
| `0x080C0000` | top of AHB RAM in the ARM9 view |
| `0x08080000` | ARM9 save aperture (`AHB_RAM + 0x80000`) |
| `0x080BFE00` | ARM9 alias of the ARM7 stub at GBA `0x03007E00` |
| `0x080FFE00` | unidentified |
| ten more | addresses in AHB RAM/FCRAM whose roles are not established |

It reads like an AGB-mode descriptor, which is exactly the table a save, link or
RetroAchievements feature needs. **Do not treat the field meanings as
established**; the honest next step is to find the function that loads it, not
to guess the struct.

The same `0x080BFE00` / `0x03007E00` pair appearing here is direct evidence that
AGB_FIRM uses the same aliasing open_agb_firm does: the ARM9 writes the ARM7 stub
where the AGB block will execute it.

## Reading it today

Function discovery has holes, and Process9's matter:

* 227 gap runs, 108,817 bytes with no symbol;
* 107 of those runs start with a Thumb prologue (`push {…,lr}`, `0xB5xx`),
  about 34 KiB of real code;
* two were verified end to end: `0x0804F6BC` (560 bytes, inside a 1,452-byte
  gapless run) and `0x080346D0` (88 bytes). Both end in `pop {…,pc}` and have
  no function symbol.

Some gaps are legitimate `.rodata` — one contains the string `firm` — so the
target is "gap runs with a prologue ≈ 0", not "gap bytes ≈ 0". Until then the
AGB service is unreadable for a structural reason, not a naming one:
`asm/Process9.s` contains no reference to `0x10018000` or `0x10141100`, yet
both are literals in the block above.

## First steps when the work resumes

1. Re-run the import with aggressive instruction finding and a per-segment
   Thumb/ARM split (Process9 is Thumb-dominant but has ARM veneers at
   `0x080304C0` and `0x080306C8`).
2. Add the gap-filling pass described in
   [Decompilation pipeline](Decompilation-Pipeline#function-discovery-gaps).
3. Re-export and re-measure; then resolve xrefs from `0x08030684`, the save
   aperture and the stub alias.
4. Apply the LGY9 struct from open_agb_firm as a Ghidra data type so the
   `gba_save_*` writes stop being anonymous offsets.

The ROM cartridge header material is also here: `Process9.code.bin` at `0x3835C`
holds the 156-byte Nintendo logo followed by the `endCodeSeed_B` string — the
same bytes `tools/linkprobe/mkrom.py` copies into the probe's header, because
the AGB boot ROM validates the logo before handing control to a cartridge.
