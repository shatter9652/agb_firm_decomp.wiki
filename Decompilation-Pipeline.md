[Home](Home) > Decompilation pipeline
---

How `firms/agb.firm` becomes the tree under `src/`, and what "readable" means at
each stage. Everything here is reproducible from the Makefile; the hand-written
inputs are `tools/` and `docs/`.

```
firms/agb.firm
   │  make extract        tools/afd_firm.py
   ▼
build/firm/section{0..3}.bin      raw FIRM sections
build/firm/modules/*.cxi          NCCH containers
build/firm/modules/*.code.bin     decompressed .text+.rodata+.data
build/firm/layout.json            base addresses, sizes, SHA-256s
   │  make import         tools/afd_import.py → Ghidra
   ▼
../ghidra_proj_dir/AGB_Firm_Decomp   one program per module
   │  make export         tools/ghidra/ExportProgram.java
   ▼
src/<module>/c/*.c  include/<module>.h  asm/<module>.s  symbols/*.csv
   │  make normalize      tools/afd_normalize.py
   ▼
src/<module>/c/*.c (compilable)
   │  make symbols / wiki  tools/afd_report.py
   ▼
analysis/<module>.json  wiki/functions/  symbols/*.csv
   │  make firm + verify  tools/afd_firm.py
   ▼
build/agb.repacked.firm   byte-identical to the original
```

## 1. Extraction

`tools/afd_firm.py` parses the FIRM header (magic `FIRM`, four section entries
with `offset`/`address`/`size`/`copy method`), writes each section, and for the
two NCCH sections also parses the NCCH header and exheader, **decompresses** the
`.code` partition and writes it as a flat blob starting at the exheader text
address.

Flat import at that base gives the same absolute addresses the running firmware
has, which is why `src/` reads like normal firmware code. Details and the full
address table: [Firmware container](Firmware-Container).

## 2. Import and analysis

`tools/afd_import.py` drives `analyzeHeadless` once per module. Per module it

* imports the blob at the right base with the listed processor,
* runs auto-analysis (aggressive instruction find, ARM/Thumb interleave),
* seeds Thumb where the code is Thumb-dominant — which is the difference between
  a good and a useless ARM decompilation here,
* writes the program under the module name, overwriting any previous one.

Import is **idempotent per module**: `python3 tools/afd_import.py Process9`
re-analyses only Process9, which is the normal loop when working on one
subsystem.

## 3. Export

`tools/ghidra/ExportProgram.java` emits, per module:

* `src/<module>/c/<addr>_<name>.c` — one decompiled function per file;
* `include/<module>.h` / `include/<module>_protos.h` — the types and prototypes
  the emitted C needs;
* `asm/<module>.s` — linear disassembly, authoritative where the decompiler is
  weak;
* `symbols/<module>.csv` / `.sym` — address, name, size for every function.

One function per file keeps diffs small when a function is re-decompiled or
renamed, and lets the wiki and the report tool address a function by path.

## 4. Normalize

Ghidra's C is not compilable C. `tools/afd_normalize.py` fixes the mechanical
part: `undefined4`/`undefined` typedefs, `code` casts, `in_FS_OFFSET`,
`__return_storage_ptr__`, `SUB41`/`CONCAT44` and friends, constant-suffix and
cast noise, and unresolved `halt_baddata()` paths.

It does **not** invent structure. A `DAT_080b8000` load stays a load through a
`uint*`; it does not become `Lgy9.gba_save_type`. That boundary between
"normalized" and "understood" is where the remaining work is.

`make check-syntax` compiles every `src/*/c/*.c` with
`arm-none-eabi-gcc -march=armv6k -marm -mfloat-abi=soft -fsyntax-only`. It is a
syntax gate, not a correctness gate: the same flags are used for ARM9 and ARM11
code, so a file can pass while being wrong for its CPU. A failure is a real bug
in the exporter or normalizer; a pass means "it parses".

## 5. Labels, symbols, wiki

`make label` runs `tools/ghidra/LabelFunctions.java` per module. It renames
functions **only from evidence**: SVC/IPC wrappers whose SVC number is known,
thunks that jump to a uniquely-named target, and functions that reference a
string (the string becomes the name, e.g. `[AGB] FinishFcramForAgb` →
`AgbBg_FinishFcramForAgb`).

Names that survive are stored in `symbols/<module>.namefix.csv`, which the
normalizer applies after export, so a hand-chosen name is not lost when a module
is re-exported. `make wiki` then regenerates `analysis/<module>.json`,
`wiki/functions/`, the symbol tables and the generated pages from the current
sources.

`make label` has **not been run** against this project, which is why every
function is still `FUN_<addr>`. See [Naming and symbols](Naming-and-Symbols).

## 6. Repack and verify

`tools/afd_firm.py repack` rebuilds each section and the FIRM header from
`build/firm/`, and `verify` byte-compares the result with `firms/agb.firm`.
`make cxi` is the narrower self-test: repacking an uncompressed NCCH module must
reproduce its bytes exactly.

Together these prove the extraction is lossless — if `make verify` passes,
nothing in `build/firm/` is a lossy interpretation of the original. They are also
the safety net for patching: a modified module can be repacked and checked for
*expected* differences rather than "it boots or it does not".

## 7. Current state

| stage | state |
|---|---|
| extract / layout / verify | working, lossless |
| import / export | working, 4,145 functions across five modules |
| normalize | working; output compiles (syntax) |
| label | implemented, **not run** → no evidence-based names |
| string xrefs in the C | missing; strings live in the binaries, not in `src/` |
| types | missing; LGY9/LGY11/LGYCAP layouts are in open_agb_firm's C, not applied |
| function discovery | **incomplete** — below |

## Function discovery gaps

Ghidra did not turn every code region into a function. Measured against the
symbol tables, treating any run of ≥ 64 bytes with no symbol as a gap:

| module | functions | gap runs | gap bytes | gaps starting with a Thumb prologue |
|---|---|---|---|---|
| Process9 | 1,960 | 227 | 108,817 | **107 (≈ 34 KiB)** |
| AgbBg | 1,013 | 215 | 1,091,373 | **105 (≈ 40 KiB)** |

Most of AgbBg's gap bytes are resources (the module is 1.2 MiB and only ~106 KiB
is inside a symbol), and Process9's gaps include real `.rodata` (one gap
contains the string `firm`). But a prologue heuristic (`push {…,lr}`, i.e.
`0xB5xx`) finds ~34 KiB in Process9 and ~40 KiB in AgbBg, and two were verified
end to end:

* `0x0804F6BC` — `push {r3,r4,r5,r6,r7,lr}` … `pop {r3,r4,r5,r6,r7,pc}`, 560
  bytes, inside a 1,452-byte gapless run, **no function symbol**;
* `0x080346D0` — `push {r4,r5,r6,r7,lr}` … `pop {r4,r5,r6,r7,pc}`, 88 bytes,
  likewise absent.

This is the root cause of a symptom that looks like a different problem: no
instruction anywhere in `asm/Process9.s` references `0x10018000` (LGY9) or
`0x10141100` (LGY11), yet both appear as literals at `0x08030684` in a gap
between `FUN_0803063c` and `FUN_080306c8`.

Fix, in order:

1. Re-run the import with aggressive instruction find over executable segments,
   and seed the Thumb/ARM split per segment (Process9 is Thumb-dominant but has
   ARM veneers at `0x080304C0` and `0x080306C8`).
2. Add a gap-filling script: for each uncovered run, decode as Thumb at every
   even offset for prologue patterns, create a function, and accept it only if
   the body ends in `pop {…,pc}` / `bx lr` within the run and no instruction
   decodes as undefined. `tools/ghidra/FindDword.java` and `XrefsTo.java` are
   already there for this kind of check.
3. Re-export and re-measure. The target is "gap runs with a prologue ≈ 0", not
   "gap bytes ≈ 0" — rodata is legitimate.

## 8. Reproducing on a fresh machine

```sh
make extract                      # needs firms/agb.firm
make import                       # needs ../ghidra/support/analyzeHeadless
make export
make normalize && make symbols
make firm && make verify          # must print OK / byte-identical
make check-syntax                 # needs devkitARM
```

The RetroAchievements host harness is separate and independent of the firmware
tree:

```sh
cd ra && make test
```
