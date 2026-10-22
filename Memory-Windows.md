[Home](Home) > [Overview](Overview) > AGB memory windows
---

The AGB block runs with its own address map. The ARM9 sees a few of those
windows through AHB RAM and FCRAM; everything else is invisible to firmware.
This page is the map of what is visible, how that was established, and what is
still unknown.

## The map

| GBA window | contents | view from firmware | confidence |
|---|---|---|---|
| `0x03000000`–`0x03007FFF` | IWRAM, 32 KiB | ARM9 `0x080B8000`–`0x080BFFFF` | **high** — arithmetic plus firmware constants |
| `0x0E000000`–`0x0E00FFFF` | save aperture, 64 KiB | ARM9 `0x08080000` when `gba_save_map = ARM9` | high — LGY9 struct and code |
| `0x08000000`–`0x09FFFFFF` | cartridge ROM, 32 MiB | FCRAM `0x20000000` + offset (`LGY_ROM_LOC`) | high |
| `0x02000000`–`0x0203FFFF` | EWRAM, 256 KiB | **unknown** | open |
| `0x04000000`+ | IO, palette, VRAM, OAM | not exposed | high — no register exists |

The windows above all live inside AHB RAM. This tree does not establish a base
or size for that region beyond the windows themselves, so do not extrapolate
from one window to another.

## How the IWRAM alias was established

open_agb_firm's own stub arithmetic computes the ARM9 address of GBA
`0x03007E00`:

```asm
_gba_boot_swi_a9_addr = . - _gba_boot + 0x80BFE00  @ 0x03007E00 in ARM9 space
```

`0x080BFE00 - 0x03007E00 = 0x050B8000`, so GBA `0x03000000` is ARM9
`0x080B8000` — 32 KiB ending at `0x080C0000`, which is exactly the "top of AHB
RAM" literal in Process9.

The firmware corroborates it independently. As 32-bit little-endian literals:

```
Process9.code.bin   0x080BFE00  @ 0x080306BC      0x03007E00  @ 0x080304A0
                    0x08080000  @ 0x080306B4, 0x0804E8BC
AgbBg.code.bin      0x0E000000  (37 hits), 0x20000000 (659 hits)
agb_arm9_stub.bin   0x08080000  (1 hit)
```

Process9 carrying the same `0x080BFE00` / `0x03007E00` pair is direct evidence
that AGB_FIRM writes the ARM7 stub to the same ARM9 alias open_agb_firm uses.
See [Process9](Process9#the-agb-descriptor-at-0x08030684).

## Writing to IWRAM: proven; reading it: inferred

The stub proves the ARM9 **writes** the IWRAM window. Reading it back is
inferred from the mapping, not measured — nothing in open_agb_firm reads
`0x080B8000` during gameplay. That distinction matters for RetroAchievements,
whose whole design assumes the mirror can be read:
[RetroAchievements](RetroAchievements#reading-gba-memory).

A cheap test exists: write a pattern through the stub, read it back on the ARM9,
and compare. It has not been run.

## The save aperture

The save side is not the AGB block's own memory — it is proxied. LGY9 exposes
`gba_save_type` and `gba_save_map`, and the aperture is remapped to the ARM9 at
`AHB_RAM + 0x80000` so firmware code answers the game's save requests.

Two consequences:

* **It is the only bidirectional channel** between the GBA and ARM9 that works
  during gameplay, so a mailbox without another window has to live here — at
  the cost of racing the game's own saves.
* **It is not free to use.** Flipping `gba_save_map` during gameplay takes the
  save bus away from the block; RetroAchievements must not do it, and the link
  shim prefers IWRAM for that reason.

The GBA SRAM aperture is 64 KiB, and the save file may be up to 128 KiB because
flash parts bank inside the aperture.

## The EWRAM question

EWRAM is where most GBA games keep their mutable state, so it is the single most
valuable unknown on this page. If it is mapped into AHB RAM, three things become
cheap: RetroAchievements reads of `0x02xxxxxx`, save states, and a wide link
mailbox.

The natural candidate is `0x08040000`–`0x0807FFFF` — 256 KiB, sitting exactly
between the known low ARM9 windows and the save aperture — but that is an
inference from the gaps, not a measurement.

Cheap decisive experiment, no Ghidra required:

1. Run any homebrew or test ROM that fills EWRAM (`0x02000000`) with a known
   pattern and then idles.
2. On the ARM9 side, dump `0x08040000`–`0x080FFFFF` to SD while it runs.
3. Search the dump for the pattern.

Until that is done, treat EWRAM as unavailable and design around IWRAM + ROM.

## What this map enables

| feature | needs | state |
|---|---|---|
| RetroAchievements | read IWRAM (+ EWRAM if it lands) | IWRAM read inferred |
| save states | dump/restore IWRAM + EWRAM | not possible until EWRAM is known |
| link mailbox | a window both CPUs can see | IWRAM window is the candidate |
| ROM shim storage | writable ROM window | proven — open_agb_firm writes the whole 32 MiB |
