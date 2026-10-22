Welcome to the AGB_FIRM wiki!

This wiki documents `agb.firm`, the firmware a Nintendo 3DS runs to play Game Boy
Advance games, and the decompilation tree that turns it into readable C. It is
written for people who want to know **what the firmware does**, **what the
hardware it drives can and cannot do**, and **where in the image each answer
comes from**.

The project is a reconstruction, not a leak: it starts from the `agb.firm` on
your own console, every address on these pages was read out of that image, and
the wiki never contains firmware bytes.

## Status at a glance

| | |
|---|---|
| Input | `firms/agb.firm`, SHA-256 `793f7b96…96b7` |
| Modules | 5 (2 NCCH programs, 2 raw ARM11 sections, 1 ARM9 stub) |
| Functions | 4,145, one `.c` file each |
| Names | none yet — `make label` has not been run, so functions are `FUN_<addr>` |
| Types | none yet — LGY9/LGY11/LGYCAP layouts exist in open_agb_firm, not here |
| Repack | byte-identical to the original (`make verify`) |
| Link cable | serial block measured on hardware; interception designed, not built |
| RetroAchievements | design + host harness; firmware integration not started |

## Firmware

* [Overview](Overview) — what AGB_FIRM is, and why there is no emulator in it
* [Firmware container](Firmware-Container) — FIRM sections, NCCH split, entry points
* [Modules](Modules) — the five modules, their roles, and the boot chain
* [Process9](Process9) — the ARM9 module: save bus, stub install, AGB descriptor
* [AgbBg](AgbBg) — the ARM11 back-end: capture, scaling, memory mode switch
* [AGB memory windows](Memory-Windows) — what the ARM9 can see of the GBA

## Features

* [Link cable](Link-Cable) — why there is no firmware-only path, and the shim design
* [Wireless adapter](Wireless-Adapter) — the AGB-015 on the JOY bus
* [RetroAchievements](RetroAchievements) — memory mirror, rcheevos, TLS
* [Link probe](Link-Probe) — the one-cartridge ROM that measured the serial port

## Limits

* [Hardware limitations](Hardware-Limitations) — every ceiling, classed and prioritised

## Pipeline

* [Decompilation pipeline](Decompilation-Pipeline) — extract → Ghidra → normalize → repack
* [Naming and symbols](Naming-and-Symbols) — how `FUN_` names become evidence-based names
* [Tools](Tools) — what each script in `tools/` is for

## Reference (generated)

These pages are rebuilt by `make wiki` and always describe the code on disk:

* [Reference index](reference/index.md)
* [Memory map, per Ghidra program](reference/memory-map.md)
* [Supervisor calls](reference/svc.md)
* [Function index, per module](functions/Process9/index.md)

## Meta

* [Open questions](Open-Questions) — what is still unmeasured, and the experiment for each
* [Glossary](Glossary)
* [Credits](Credits)

## Reading this wiki in a repository

The pages are plain markdown with a `Home.md` and a `_Sidebar.md`, so the folder
can be published as a GitHub wiki unchanged. Generated pages live in
`processes/`, `functions/` and `reference/`; everything at the top level is
hand-written. See [README](README) for the split and for how to rebuild.
