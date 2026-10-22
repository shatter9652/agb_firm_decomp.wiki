[Home](Home) > [Overview](Overview) > [Modules](Modules) > AgbBg
---

AgbBg is the ARM11 application/back-end of AGB mode. It is the module that
actually operates the 3DS side of AGB mode: it reconfigures memory for the AGB
block, captures the block's video, scales it to the 3DS screen, reads input, and
programs LGY11.

## Facts

| | |
|---|---|
| NCCH program id | `00040138000002ff` |
| FIRM load address | `0x18000000` (section 0) |
| Import base | `0x00300000` |
| Code bytes | 1,201,704 |
| Functions | 1,013 (203 ARM, 810 Thumb) |
| Language | ARM:LE:32:v6 |
| Generated page | `processes/AgbBg.md` |
| Function index | `functions/AgbBg/index.md` |

The size is misleading: only about 106 KiB of the 1.2 MiB is inside a symbol.
Most of the module is `nn::lyt` resources — menu layouts, error dialogs, the
graphics the 3DS shows around the game — not code.

## What it owns

| job | evidence |
|---|---|
| FCRAM re-timing and the AXI-WRAM carve-up | strings `[AGB] FinishFcramForAgb`, `[AGB] PrepareArm9ForAgb`, `[AGB] AxiWramCommonInit` |
| Video capture and scaling | LGYCAP at `0x10111000`; `[AGB] GetGammaTable`, `[AGB] GetAlphaBlendParameter`; the 6×8 scaler matrices for 360×240 |
| Input, sleep, mode switch | LGY11 at `0x10141100`: `padcnt`, `pad_sel`/`pad_val`, `gpio_sel`/`gpio_val`, sleep, `[AGB] GetSleepKeys` |
| RTC plumbing | `[Lgy ] %04d-%02d-%02d %02d:%02d:%02d` |
| Menu and error UI | the `nn::lyt` resources above |

The three `[AGB]` memory strings are the reason this module matters for anything
that touches GBA RAM or the capture path: they are the mode switch that decides
how memory is carved up before the block starts running. See
[AGB memory windows](Memory-Windows).

## Audio: the one open question

There is no software audio path in open_agb_firm — it only calls
`CODEC_setAudioOutput()` and `CODEC_setVolumeOverride()`, never `CSND_init()`.
The AGB DAC reaches the CODEC in hardware, before any firmware code runs.

That leaves one question: does the AGB audio path appear to the DSP as a CSND
**capture** source? If it does, a firmware-side resampler is buildable with the
CSND driver already in `libn3ds`. The way to answer it is decompilation, not
guessing: look for capture-channel programming at `0x10103800`
(`CSND_REGS_BASE + 0x800`, the two capture units) and for AGB audio routing in
the `[AGB]` init sequence.

Until then the aliasing is a hardware limitation, not a task.

### A claim to retract

`FUN_00306d1c` is **not** an audio mixer. It is a 17 KB float-heavy routine in
AgbBg whose purpose is not established, and the earlier description of it as a
mixer was wrong. Treat it as unidentified.

## Reading it today

Ghidra's gaps are larger here in absolute terms: 215 gap runs and 1,091,373 gap
bytes, but most of that is resources. 105 runs start with a Thumb prologue,
about 40 KiB of real code that is not a function yet.

That matters for the same reason as in Process9: without function discovery, an
xref to `[AGB] PrepareArm9ForAgb` cannot be followed, so the memory carve-up is
currently a string with no caller. See
[Decompilation pipeline](Decompilation-Pipeline#function-discovery-gaps).

## Where to start

| goal | target |
|---|---|
| memory carve-up, EWRAM question | `FinishFcramForAgb`, `PrepareArm9ForAgb`, `AxiWramCommonInit` |
| scaler and gamma | LGYCAP setup, the 6×8 matrix blob |
| capture output | `0x10111000` writes, AGC command lists |
| audio (open) | CSND capture programming near `0x10103800` |

Open_agb_firm rebuilds the capture command lists by hand in `gpu_cmd_lists.c`
and loads `gba_scaler_matrix.bin` from SD; the same constants are in this module,
so decompiling them gives an authoritative table instead of a dumped file.
