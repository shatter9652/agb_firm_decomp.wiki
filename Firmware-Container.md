[Home](Home) > [Overview](Overview) > Firmware container
---

`agb.firm` is a FIRM container: a header, then four sections. The kernel maps
each section at the address in its header entry and jumps to the entry point
that section declares.

## Sections

| # | load address | size | contents | module |
|---|---|---|---|---|
| 0 | `0x18000000` | `0x73600` | NCCH **AgbBg**, program `00040138000002ff` | [AgbBg](AgbBg) |
| 1 | `0x1FF96000` | `0x15000` | raw ARM11 code | `agb_arm11_boot` |
| 2 | `0x1FFAB000` | `0x3000` | raw ARM11 entry stub | `agb_arm11_entry` |
| 3 | `0x08006800` | `0x4CE00` | ARM9 stub, then NCCH **Process9** at `+0xD600` | `agb_arm9_stub`, [Process9](Process9) |

Entry points, as recorded in the header:

| CPU | entry |
|---|---|
| ARM11 | `0x1FFAC01C` |
| ARM9 | `0x0801301C` |

Section 3 starts at `0x08006800`, so the Process9 NCCH begins at
`0x08013E00`. Its `.text` starts at `0x08020000`; the space in between is NCCH
metadata (header, exheader, exefs), not code.

Section 0 is compressed, which is why a `0x73600`-byte section yields a
1,201,704-byte `AgbBg.code.bin` when the NCCH `.code` partition is decompressed.

## Why the split matters for analysis

NCCH `.code` is `text + rodata + data` in one contiguous run, and the exheader
text address is the address the loader uses. Importing that flat blob at the
exheader base therefore gives Ghidra the same absolute addresses the running
firmware has, with no section-to-address mapping to get wrong.

| module | import base | bytes | processor |
|---|---|---|---|
| `AgbBg` | `0x00300000` | 1,201,704 | ARM:LE:32:v6 |
| `Process9` | `0x08020000` | 257,000 | ARM:LE:32:v5 |
| `agb_arm11_boot` | `0x1FF96000` | 86,016 | ARM:LE:32:v6 |
| `agb_arm11_entry` | `0x1FFAB000` | 12,288 | ARM:LE:32:v6 |
| `agb_arm9_stub` | `0x08006800` | 54,784 | ARM:LE:32:v5 |

Splitting section 3 into two modules is deliberate: the stub can then be read as
ARM7TDMI-friendly code and Process9 as an ordinary ARM9 module instead of one
blob with two personalities.

## Extraction products

`make extract` writes:

```
build/firm/section0.bin … section3.bin   raw sections
build/firm/modules/*.cxi                 NCCH containers (sections 0 and 3)
build/firm/modules/*.code.bin            decompressed .text+.rodata+.data
build/firm/layout.json                   bases, sizes, SHA-256s
```

`layout.json` pins every later stage to one exact input: the source SHA-256
(`793f7b96…96b7` for the current image), both entry points, and per-section
hashes.

## Repacking proves the extraction is lossless

```sh
make firm      # rebuild sections and header → build/agb.repacked.firm
make verify    # byte-compare with firms/agb.firm
make cxi       # narrower: repacking an uncompressed NCCH must reproduce its bytes
```

If `make verify` passes, nothing under `build/firm/` is a lossy interpretation
of the original. That matters for patching: a modified module can be repacked
and checked for *expected* differences instead of "it boots or it does not".

`make cxi` is the narrower check: repacking an **uncompressed** NCCH module must
reproduce that module's bytes exactly, which isolates a bug in the NCCH path
from a bug in the FIRM path.

See [Decompilation pipeline](Decompilation-Pipeline) for the stages that turn
these blobs into `src/`.
