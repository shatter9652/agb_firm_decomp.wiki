[Home](Home) > [Overview](Overview) > Modules
---

Five modules, in two pairs and one oddity: two are NCCH programs, two are raw
ARM11 sections, and one is an ARM9 stub that sits in the same FIRM section as
Process9.

| module | CPU | FIRM section | import base | bytes | functions | ARM / Thumb |
|---|---|---|---|---|---|---|
| [Process9](Process9) | ARM9 | 3 (NCCH at `0x08013E00`) | `0x08020000` | 257,000 | 1,960 | 69 / 1,891 |
| [AgbBg](AgbBg) | ARM11 | 0 (NCCH) | `0x00300000` | 1,201,704 | 1,013 | 203 / 810 |
| `agb_arm11_boot` | ARM11 | 1 | `0x1FF96000` | 86,016 | 669 | 84 / 585 |
| `agb_arm11_entry` | ARM11 | 2 | `0x1FFAB000` | 12,288 | 19 | 13 / 6 |
| `agb_arm9_stub` | ARM9 | 3 (head) | `0x08006800` | 54,784 | 484 | 40 / 444 |

The import base is the module's own link address, which for the NCCH programs is
the exheader text address — not the FIRM load address. Both are in
[Firmware container](Firmware-Container).

Each module has a generated reference page with its entry point, memory blocks,
most-called functions and SVC table: `processes/<module>.md`, linked from
[Reference index](reference/index.md). Function lists are under
`functions/<module>/index.md`.

## Boot chain

The header's entry points each land inside a small module, not inside the big
one:

* **ARM11 entry `0x1FFAC01C`** lies in section 2, `agb_arm11_entry`
  (`0x1FFAB000`–`0x1FFAE000`). That module is a jump table — 19 functions, 13 of
  them ARM — so it dispatches rather than runs the boot. Section 1,
  `agb_arm11_boot`, is the strap that brings up [AgbBg](AgbBg).
* **ARM9 entry `0x0801301C`** lies in section 3 but *before* the Process9 NCCH
  at `0x08013E00`, i.e. inside `agb_arm9_stub`
  (`0x08006800`–`0x08013E00`). The stub therefore runs first, and Process9 —
  which the stub's section also contains — follows it.

That is the whole chain this tree establishes: section 2 dispatches, section 1
brings up the ARM11 back-end, the ARM9 stub starts the ARM9 side, and Process9
takes over the privileged work. Which PXI/SPI handshake joins the two sides is
not established yet; see [Open questions](Open-Questions).

## `agb_arm11_boot`

86 KiB of raw ARM11 code with 669 functions. It exists to get AgbBg running:
there is no NCCH header, no exheader and no service registration of its own in
this section, so it is the last code that runs before the application/back-end
has a process. Most of its functions are Thumb.

## `agb_arm11_entry`

The smallest module: 12 KiB, 19 functions, a jump table. It is in ARM state
more often than the others because a table of absolute branches has to be.
Its generated page is `processes/agb_arm11_entry.md`.

## `agb_arm9_stub`

54,784 bytes of Thumb with an ARM veneer, and it contains the ARM9 entry point.
Two things make it worth reading in full rather than skimming:

* it runs **before** Process9, so anything it installs is in place before the
  AGB service exists;
* its tail is what the Process9 NCCH is appended to, so the boundary at
  `0x08013E00` is a container boundary, not a code boundary.

## `Process9` and `AgbBg`

The two modules that matter for features. Each has its own page:

* [Process9](Process9) — the AGB save bus, ARM7 stub install, and the
  descriptor block at `0x08030684` that no instruction currently references.
* [AgbBg](AgbBg) — FCRAM/AXI-WRAM reconfiguration, LGYCAP capture, scaling, and
  the one open question about audio.
