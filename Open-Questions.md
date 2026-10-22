[Home](Home) > Open questions
---

Everything on this page is unmeasured or unreferenced. A claim belongs here until
something in the image, on the console, or in a decoded run proves it; then it
moves into the relevant page and off this list.

## Hardware and the AGB block

| # | question | how to answer | where it lands |
|---|---|---|---|
| 1 | What sits in the ARM7 IRQ slot (`V18`) today? | page 2 of [the probe](Link-Probe) on hardware | [Link cable](Link-Cable) §3c |
| 2 | Can the GBA write its own IRQ slot (`W18`)? | same run, `W18` vs `V18` | [Link cable](Link-Cable) §3c |
| 3 | Does EWRAM execute (`0x02000000`)? | same run, `EWRAM r=` | [Link cable](Link-Cable) §2 |
| 4 | Does the stock vector reach a handler at `0x03007FFC`? | same run, `IRQ n=` should be 5 and `m=1F` | [Link cable](Link-Cable) §3c |
| 5 | Is EWRAM visible to the ARM9? | fill EWRAM with a pattern, dump `0x08040000`–`0x080FFFFF` from ARM9, search | [Memory windows](Memory-Windows#the-ewram-question) |
| 6 | Is the IWRAM window readable, or only writable? | write a pattern through the stub, read it back on ARM9 | [Memory windows](Memory-Windows#writing-to-iwram-proven-reading-it-inferred) |
| 7 | Is the SIO completion time rate-dependent? | re-run the current probe build; the 2 MHz row and the 8-bit read-back were illegible in the first photo | [Link probe](Link-Probe) |
| 8 | Does a multiplayer round ever report a timeout? | same re-run: the `!` flag on `MLT` | [Link cable](Link-Cable) §1 |

## Firmware

| # | question | how to answer | where it lands |
|---|---|---|---|
| 9 | Are the fields of the AGB descriptor at `0x08030684` a struct? | find the function that loads it after the gap-fill pass | [Process9](Process9#the-agb-descriptor-at-0x08030684) |
| 10 | Is the AGB audio path a CSND capture source? | look for capture programming near `0x10103800` in AgbBg | [AgbBg](AgbBg#audio-the-one-open-question) |
| 11 | What joins the ARM9 and ARM11 boot sides? | follow the entry stubs and any PXI/SPI writes after the section-1 strap | [Modules](Modules#boot-chain) |
| 12 | Where does AHB RAM start and end? | the observed windows all end at `0x080C0000`; the docs call the region 1 MiB, which does not follow from those windows alone | [Memory windows](Memory-Windows) |
| 13 | Which functions are hiding in the gap runs? | gap-fill pass, then re-measure prologue hits | [Decompilation pipeline](Decompilation-Pipeline#function-discovery-gaps) |

## Transport and product decisions

| # | question | how to answer | where it lands |
|---|---|---|---|
| 14 | Can AGB_FIRM touch the Wi-Fi chip at all? | ~30 lines in the probe: `CFG11_WIFICNT` bit 0, `GPIO_DATA4` bit 0, CMD5, CIS `MANFID` (expect `0271/0201`) | [Link cable](Link-Cable#5-milestones) |
| 15 | If it cannot, is a bridge on another machine acceptable? | decide before writing a transport — this changes the product | [Link cable](Link-Cable) §4 |
| 16 | Which titles desync even on UDS? | two-console tests, per-title list | [Link cable](Link-Cable#6-risks-and-what-will-not-work) |

## Notes on the list

* Questions 1–4 and 7–8 are one hardware session: page 2 of the existing probe
  ROM, plus a re-run of the current page 1 build.
* Question 5 is the highest-value single experiment in the project: it decides
  whether RetroAchievements can evaluate EWRAM conditions, whether save states
  are buildable, and whether the link shim gets a wide mailbox.
* Question 14 gates the whole transport design. Do it before writing any link
  code; if the answer is no, the remaining option is a host bridge, and that
  should be chosen deliberately rather than discovered late.

When one of these is answered, update the page named in the last column, record
the measurement in `tools/linkprobe/runs/` if it came from hardware, and delete
the row here.
