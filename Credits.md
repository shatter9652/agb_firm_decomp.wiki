[Home](Home) > Credits
---

This project stands on public documentation and on other people's reverse
engineering. The pages here cite them; this page says what each one contributed.

## Hardware documentation

| source | used for |
|---|---|
| **gbatek** (`../gbatek`, GBA and DS sections) | SIO register field maps and semantics, the "DS Absent Link Port" note that predicted the serial port works in GBA mode, save-type and cartridge behaviour |
| **3dbrew** (`../3dbrew`) | CFG11, PDN, LGY register blocks, NCCH/FIRM container layout, AGB_FIRM title information, the `CFG11_WIFICNT` bit shared by TwlBg and NWM |
| **NintendoClients wiki** (`../NintendoClientsWiki`) | the page layout this wiki follows, and the LDN/802.11 background for the UDS transport |

## Code used as a reference

| source | used for |
|---|---|
| **open_agb_firm** (`../open_agb_firm`) | the firmware's hardware contract: LGY9/LGY11 layouts, the ARM7 stub and `a7_vector` overlay, the save proxy, FCRAM retiming, the video path. It is a replacement FIRM, not a copy of AGB_FIRM, and it is the cleanest statement of what the hardware needs. |
| **AuroraOS** (`../AuroraOS`, GPL-2.0) | proof that this console's AR6014 Wi-Fi chip can be driven from plain registers with no system services: power, reset, SDIO command sequence, BMI/HTC/WMI bring-up, a WPA2 join and an IP stack. Its `docs/wifi.md` and `src/os/WiFi11.c` are the source for the transport section of [Link cable](Link-Cable). |
| **rcheevos** (`../retroachivemnts/rcheevos`) | the `rc_client` API, console ids, hashing rules and the RA HTTP API used in [RetroAchievements](RetroAchievements). |
| **mGBA** | the reference run of the probe ROM, which shows the probe itself works and where emulator behaviour differs from hardware. |
| **Ghidra** | decompilation and the analysis the whole tree is built on. |
| **devkitARM / devkitPro** | the freestanding toolchain for the probe ROM. |

Code snippets on these pages are quoted for explanation. The tree does not
vendor any of the projects above; they are read from sibling directories.

## The firmware

The input is an `agb.firm` extracted from a console the project owner owns.
**No firmware image, key, or extracted module is redistributed here**, and the
wiki never contains firmware bytes.

One deliberate exception exists in the build tree:
`tools/linkprobe/gba_logo.bin` is 156 bytes of the GBA cartridge logo taken from
`Process9.code.bin`, because the AGB boot ROM validates that logo before it hands
control to a cartridge. It is not a general-purpose asset — regenerate it from
your own image if you rebuild the probe from scratch.

Nintendo, Game Boy Advance, Nintendo 3DS and related names are trademarks of
Nintendo. This project is not affiliated with or endorsed by Nintendo.

## This wiki

The hand-written pages were compiled from the project's own `docs/`, the
decompiled tree, the hardware run records under `tools/linkprobe/runs/`, and the
references above. Generated pages are Ghidra output, rewritten by
`tools/afd_report.py`.

If you contribute a page, add yourself here — or leave the page history to speak
for you.
