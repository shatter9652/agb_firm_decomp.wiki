[Home](Home) > Naming and symbols
---

Every function in this tree is `FUN_<address>`. That is not a placeholder to be
tidied later; it is the honest state of the reconstruction. A name is only worth
using when something in the image proves it, and the proving pass has not run
yet.

## Why nothing is named

`make label` runs `tools/ghidra/LabelFunctions.java`, which renames a function
only when it finds one of three kinds of evidence:

| evidence | example |
|---|---|
| an SVC or IPC wrapper whose number is known | `svcGetSystemInfo`-style thunks |
| a thunk that jumps to a uniquely named target | tail-call veneers |
| a referenced string | `[AGB] FinishFcramForAgb` → `AgbBg_FinishFcramForAgb` |

The pass is implemented but **has not been run** against this project. The
strings are still in the binaries, not in the exported C, because the exporter
emits code only — so the strongest naming evidence is currently invisible.

## `FUN_00306d1c` is not an audio mixer

The one name this project got wrong is worth keeping visible. `FUN_00306d1c` was
described as an audio mixer; it is a 17 KB float-heavy routine in AgbBg whose
purpose is not established, and there is no audio code in AGB_FIRM or
open_agb_firm to justify the name. It has been retracted on
[AgbBg](AgbBg#a-claim-to-retract) and in the docs.

The lesson is the convention: **do not name from shape**. A float-heavy routine
is not necessarily a mixer, and a routine that writes a save aperture is not
necessarily the save service.

## How a name becomes permanent

1. **Prove it** from a string, an SVC number, a unique callee, or a call site.
2. **Rename in Ghidra** (or add the mapping to `symbols/<module>.namefix.csv`).
3. **Run `make label`**, then `make export` and `make normalize`.
4. **Rebuild the wiki** (`make wiki`) so the generated pages use the new name.

`namefix.csv` is the durable form: the normalizer applies it after every export,
so a hand-chosen name survives re-decompiling the module. Editing a generated
`.c` file directly does not survive.

## Conventions in this tree

| pattern | meaning |
|---|---|
| `FUN_<addr>` | unnamed function at module-relative address (`0x080306c8`) |
| `<Module>_<StringName>` | name derived from a referenced string, module-prefixed |
| `DAT_<addr>` | global data with a guessed type |
| `[AGB] …` | firmware log/trace strings in AgbBg |
| `[Lgy ] …` | LGY traces, e.g. the RTC format string |

Module prefixes exist because addresses repeat across modules (AgbBg imports at
`0x00300000`, Process9 at `0x08020000`), so a bare name would be ambiguous in
`symbols/all.csv`.

## Symbol tables

| file | contents |
|---|---|
| `symbols/<module>.csv` | `Location,Name,Namespace,Mode,Size,Segment` per function and data object |
| `symbols/<module>.sym` | grep-friendly `name = 0xaddr;` table |
| `symbols/all.csv` | every module, with a `Module` column |
| `symbols/all.sym` | one section per module, for import into other tools |
| `symbols/<module>.namefix.csv` | surviving hand/label names, applied by the normalizer |

`Mode` is `$a` for ARM and `$t` for Thumb (data objects use `$d`), which is why
the ARM/Thumb counts on [Modules](Modules) can be recomputed from the CSV alone.

## Addresses

Addresses on these pages are exact and always mean the module's own link
address, not a FIRM load address. For the NCCH programs those differ — AgbBg is
imported at `0x00300000` but loaded at `0x18000000` — so state which one is
meant. [Firmware container](Firmware-Container) lists both columns.

## What is still missing

* string xrefs in the exported C (the naming evidence);
* the LGY9 / LGY11 / LGYCAP structs applied as Ghidra data types, so offsets stop
  being anonymous;
* the function-discovery gaps, without which some xrefs cannot exist at all.

These are mechanical, and they would do more for readability than re-running the
decompiler: see [Decompilation pipeline](Decompilation-Pipeline).
