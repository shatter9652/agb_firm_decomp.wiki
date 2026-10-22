[Home](Home) > Tools
---

Everything under `src/`, `include/`, `asm/`, `symbols/`, `analysis/` and the
generated part of `wiki/` is produced by these scripts. The hand-written inputs
are `tools/`, `docs/` and the top-level wiki pages.

## Pipeline scripts

| tool | does | invoked by |
|---|---|---|
| `tools/afd_firm.py` | parses the FIRM and NCCH containers, extracts sections and `.code` blobs, repacks, verifies | `make extract`, `make firm`, `make verify` |
| `tools/afd_import.py` | imports one module into the Ghidra project and analyses it | `make import` |
| `tools/afd_normalize.py` | turns Ghidra C into compilable C; applies `namefix.csv` | `make normalize` |
| `tools/afd_report.py` | writes `analysis/*.json`, `symbols/all.*`, the summary and the generated wiki pages | `make symbols`, `make wiki` |

`afd_import.py` takes a module name, which is the normal edit loop:

```sh
python3 tools/afd_import.py Process9    # re-analyse only Process9
make export normalize wiki
```

`afd_firm.py` also has narrower subcommands used by the self-tests:

```sh
python3 tools/afd_firm.py extract          # build/firm/
python3 tools/afd_firm.py repack -o out.firm
python3 tools/afd_firm.py verify out.firm  # byte-compare with firms/agb.firm
python3 tools/afd_cxi.py selftest module.cxi
```

## Ghidra scripts

| script | purpose |
|---|---|
| `ExportProgram.java` | walks a program and emits C, headers, asm and symbol CSVs |
| `LabelFunctions.java` | evidence-based renaming (SVC numbers, unique thunks, strings) |
| `SetEntryPoints.java` | applies entry points before analysis |
| `ForceThumb.java` | seeds Thumb where the module is Thumb-dominant |
| `ProbeThumb.java` | checks whether a region decodes as Thumb |
| `FindDword.java` | finds a 32-bit literal in the image (used for the LGY constants) |
| `XrefsTo.java` | lists references to an address |
| `DumpProgramInfo.java` | prints blocks, language and function counts |

The last two are the ones used to investigate a block like the AGB descriptor at
`0x08030684` — see [Process9](Process9#the-agb-descriptor-at-0x08030684).

## Probe and test harnesses

| path | what it is |
|---|---|
| `tools/linkprobe/` | the single-cartridge GBA ROM that measures the SIO block and the vector/IRQ path; `make` builds `probe.gba` ([Link probe](Link-Probe)) |
| `tools/linkprobe/runs/` | decoded hardware run records, with the unreadable values marked |
| `ra/` | rcheevos host harness: `ra_engine.c`, `ra_gba.c`, a fake memory map and tests; `cd ra && make test` |
| `analysis/logs/` | Ghidra import/export logs, kept for failed runs |

## Make targets

| target | rebuilds | needs |
|---|---|---|
| `make extract` | `build/firm/` | `firms/agb.firm` |
| `make import` | the Ghidra project | `../ghidra/support/analyzeHeadless` |
| `make export` | `src/`, `asm/`, `include/`, `symbols/` | an analysed project |
| `make normalize` | compilable `src/` | devkitARM for `check-syntax` |
| `make symbols` / `make wiki` | `analysis/`, `symbols/all.*`, generated wiki pages | `analysis/*.json` |
| `make firm` | `build/agb.repacked.firm` | extracted sections |
| `make verify` | byte-comparison with `firms/agb.firm` | a repacked image |
| `make cxi` | NCCH self-test | extraction |
| `make check-syntax` | `-fsyntax-only` over every generated unit | devkitARM |

`make` with no target runs extract → normalize → wiki → firm → verify. Full
details, including what each stage can and cannot prove, are in
[Decompilation pipeline](Decompilation-Pipeline).

## Environment

| variable | default |
|---|---|
| `PYTHON` | `python3` |
| `GHIDRA` | `../ghidra/support/analyzeHeadless` |
| `PROJ_DIR` | `../ghidra_proj_dir` |
| `PROJ_NAME` | `AGB_Firm_Decomp` |
| `DEVKITARM` (linkprobe) | `/opt/devkitpro/devkitARM` |
| `DISTKARM` (check-syntax) | `/opt/devkitpro/devkitARM/bin/arm-none-eabi-` |
