[Home](Home) > Glossary
---

| term | meaning here |
|---|---|
| **AGB** | Nintendo's name for the Game Boy Advance hardware; "AGB mode" is a 3DS running GBA software |
| **AGB block** | the real GBA SoC inside the 3DS that AGB_FIRM drives — CPU, memory interface, video and audio |
| **AGB-015** | the GBA Wireless Adapter, a JOY-bus device, not a cartridge |
| **`agb.firm`** | the FIRM container this project decompiles |
| **AGB_FIRM** | the firmware in `agb.firm`; also the 3DS title that runs it |
| **AHB RAM** | ARM9-side RAM where the IWRAM and save windows appear; the ARM11 cannot see it |
| **`a7_vector`** | LGY9 register holding 32 bytes of ARM7 code overlaid on the GBA's low address space |
| **ARM7 stub** | code the ARM9 writes to GBA `0x03007E00` (ARM9 alias `0x080BFE00`) that runs before the cartridge |
| **EWRAM** | GBA `0x02000000`, 256 KiB of game work RAM; whether the ARM9 can see it is [open](Open-Questions) |
| **exheader** | NCCH extended header; its text address is the module's link base |
| **FCRAM** | the 3DS main RAM; holds the ROM image at `0x20000000` and the RetroAchievements mirror |
| **FIRM** | the container format of `agb.firm`: header plus four sections, each loaded at an address |
| **hardcore** | RetroAchievements mode that disallows cheats and save states; on by default |
| **IWRAM** | GBA `0x03000000`, 32 KiB; visible to the ARM9 at `0x080B8000` |
| **JOY bus** | GBA SIO mode 3, the bus the wireless adapter uses |
| **LGY9** | ARM9 register block at `0x10018000`: mode, `a7_vector`, save type/map/timings, RTC |
| **LGY11** | ARM11 register block at `0x10141100`: mode, sleep, pad and GPIO overrides |
| **LGYCAP** | video capture block at `0x10111000`, programmed by AgbBg |
| **multiboot / single-pak** | GBA BIOS mode that downloads a program to other units; out of scope |
| **NCCH** | the encrypted/compressed container format used for the two program modules |
| **open_agb_firm** | the open-source replacement FIRM this project uses as its hardware reference |
| **PXI** | the 3DS inter-CPU mailbox interface between ARM9 and ARM11 |
| **RA** | RetroAchievements |
| **rcheevos / `rc_client`** | the RetroAchievements client library integrated in the design |
| **RTC** | real-time clock; the one cartridge extra that AGB mode emulates |
| **save aperture** | GBA `0x0E000000`–`0x0E00FFFF`, proxied by firmware and remappable to ARM9 at `0x08080000` |
| **shadow page** | a RAM page of SIO register values the shim owns, so a patched literal points at it |
| **shim** | the code inside the GBA that intercepts serial accesses and services them from firmware |
| **SIO** | the GBA serial registers at `0x04000120`–`0x0400015A` (normal, multiplayer, UART, JOY modes) |
| **SVC** | supervisor call; the SVC number is evidence for naming a wrapper |
| **UDS** | 3DS local wireless (ad-hoc) transport; fits the 16.74 ms GBA frame budget |
