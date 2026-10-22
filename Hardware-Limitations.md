[Home](Home) > Hardware limitations
---

AGB_FIRM does not emulate a GBA, so every limitation is about the AGB block that
Nintendo actually put in the 3DS. Each one is one of three kinds:

* a **hardware ceiling** — no firmware change can fix it;
* a **firmware policy** — fixable in ARM9/ARM11 code;
* **in-GBA interception** — possible because firmware can install ARM7 vectors,
  pre-load code the AGB block executes, and write the 32 MiB ROM window.

The last kind is what makes [Link cable](Link-Cable) and
[RetroAchievements](RetroAchievements) possible at all.

## Summary

| limitation | class | software action | priority |
|---|---|---|---|
| link cable | no connector, but in-GBA hooks exist | ARM7 shim + SIO interception + transport ([Link cable](Link-Cable)) | **1** |
| wireless adapter (AGB-015) | no connector | JOY-bus device model on the same shim ([Wireless adapter](Wireless-Adapter)) | **1** |
| RetroAchievements | needs RAM visibility | ARM9 mirror of IWRAM/EWRAM + `rc_client` ([RetroAchievements](RetroAchievements)) | **1** |
| >32 KiB SRAM | firmware policy | add a 64 KiB SRAM save type; also a usable mailbox | 2 |
| save autodetect | firmware policy | bus-watching detector in ARM9 | 2 |
| >32 MiB ROM | hardware map | refuse cleanly; a mapper needs a game-side convention | 3 |
| extra cartridge hardware | hardware | none — RTC is already emulated | 3 |
| save states | needs a GBA-side dumper | possible once the RAM windows are proven | 3 |
| sound aliasing | hardware, unless CSND captures it | open — check AgbBg for capture programming | 3 |

## ROM larger than 32 MiB

**Ceiling: the GBA address map.** Cartridge ROM is `0x08000000`–`0x09FFFFFF`
(32 MiB); the AGB block decodes that window and reads through to the FCRAM
image. There is no bank register in LGY9 or LGY11.

open_agb_firm truncates at `LGY_MAX_ROM_SIZE` (32 MiB), then pads to a power of
two with `0xFF`, mirrors a 1 MiB image four times for Classic NES Series, and
fills the rest of the window with an open-bus pattern. An over-size ROM
therefore reads as open bus and fails in a way that looks like a bad dump.

The only worthwhile fix is to **refuse the file explicitly** in `loadGbaRom`.
A bank-switching mapper is not buildable without a free register and a
game-side convention, and the AGB ROM interface is not writable.

Note that the same window is where a link shim's code would live
([Link cable](Link-Cable#2-the-four-mechanisms-that-make-interception-possible)),
so the loader must stop treating every byte past the image as filler.

## Save sizes above 32 KiB (homebrew SRAM)

**Firmware policy, partially fixable.** The save bus is proxied, not the block's
own memory: LGY9 gives `gba_save_type`, `gba_save_map` and per-part timings, and
firmware answers the game's requests.

The type table stops at `SAVE_TYPE_SRAM_256k` (`0xE`, 32 KiB); `SAVE_TYPE_NONE`
is `0xF`, so the encoding is full. A homebrew game asking for 64 KiB gets 32 KiB
and the upper half reads as open bus.

Patch: add a 64 KiB SRAM type, map it linearly across the 64 KiB aperture,
enlarge the save file, and extend the SRAM detection strings. More than 64 KiB
needs banking inside the aperture — mechanically the same code the flash types
already use, but it needs a game-side convention to select banks.

Secondary payoff: a banked save type is also a usable **mailbox** between the GBA
and the ARM9. Prefer the IWRAM window if it turns out to be readable.

## GBA serial port / link cable

**No connector — but not impossible.** The SIO registers are inside the AGB
block; on a real GBA they reach the EXT connector, and on a 3DS those pins are
not bonded to anything. LGY11's GPIO overrides are DS-mode GPIO, not GBA serial
lines, and AGB_FIRM contains no SIO driver.

The port was measured rather than assumed, and it is a **real** serial port:
normal-mode transfers complete, received data is the pulled-high bus state
(`FF`, `FFFFFFFF`), the idle line reads `000F`, and `SIOCNT`'s field map matches
the documented one. So a title that probes in normal mode and falls through to
single player already works.

Two measured deviations change the design:

* **A multiplayer round started as parent never ends** — the busy bit was still
  set after 64 ms (≈1.07 M cycles), where a real GBA gives up when the next child
  does not answer. Multiplayer titles therefore hang; the shim is **mandatory**
  for multiplayer, and "falls through to single player" is true of normal-mode
  probes only.
* **Completion time is not the programmed bit rate** (two rows read the same
  `0xE92`, ~222 µs, where 8- and 32-bit at 256 kHz should differ 4×), and
  `SIOCNT` bits 0/3 read back inconsistently. No game will time out, but a shim
  must keep its own register shadow instead of reading the block back.

The full design, the reachability limit on the IRQ vector, and the transport
options are in [Link cable](Link-Cable). The measurements are in
[Link probe](Link-Probe).

## Cartridge hardware other than RTC

Rumble, tilt, solar and gyro are physically absent, same as the link connector.
RTC is the exception and **is** emulated: LGY9 has `gba_rtc_bcd_date/time`,
`gba_rtc_toffset/doffset` and `gba_rtc_cnt` with busy/write-error flags, and
AgbBg contains the RTC formatting code.

## Save type detection during gameplay

**Firmware policy, fixable.** Detection is static today: hash the ROM against
`gba_db.bin`, scan for `SRAM_V110` / `FLASH1M_V103` / `EEPROM_V124` strings,
fall back to a default. A homebrew ROM with no ID string and no database entry
gets the default, and if it uses a different protocol the save fails.

Because the bus is proxied, a real fix is possible: watch the first N accesses
(DMA length/address for EEPROM, command bytes for flash), identify the protocol,
and switch `gba_save_type` before the first write lands. The
`gba_save_timing[4]` register exists so the proxy can stretch timing per part.
This is self-contained ARM9 work and needs nothing from the AGB block.

## Reboot between games, no save states

**Ceiling.** State lives inside the AGB block, and there is no register-level
dump/restore interface for its internal RAM, CPU registers or video state. Save
states would mean emulating the GBA instead of using the block — the entire
reason open_agb_firm is a FIRM.

Switching games means re-running the boot path; the only improvement available is
speed (keep the FIRM resident and re-init rather than cold boot).

## Sound aliasing

**Hardware, unless CSND captures it.** open_agb_firm has no audio path at all —
only `CODEC_setAudioOutput()` and `CODEC_setVolumeOverride()`, with
`CODEC_init()` commented out. The AGB DAC reaches the CODEC in hardware, before
any firmware code runs.

`libn3ds` ships a full CSND driver including capture, used only by its sound
test. So the question is answerable: if the AGB audio path appears to the DSP as
a CSND capture source, a resampler is buildable; if it does not, there is nothing
to hook. Look for capture programming at `0x10103800` in [AgbBg](AgbBg#audio-the-one-open-question).

Lowest priority, and the only limitation here whose answer is still open.
