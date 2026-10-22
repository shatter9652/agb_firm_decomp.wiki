[Home](Home) > Link cable
---

The 3DS has no GBA link connector, and no rewrite of AGB_FIRM or open_agb_firm
can make the AGB block talk to a cable. Multiplayer therefore has to be
**synthesised**: intercept the GBA's serial traffic and service it from firmware
over a network. That means running code inside the GBA, which the platform
allows in four specific ways.

This page covers the wired/normal path. The wireless adapter (AGB-015) is a
separate device model: [Wireless adapter](Wireless-Adapter).

## 1. Why there is no firmware-only path

* `SIOCNT`/`SIODATA*`/`RCNT`/`JOY*` live at `0x04000120`–`0x0400015A`, inside
  the AGB block, behind the GBA bus.
* Neither LGY9 nor LGY11 has an SIO register, a pin mux or a shift-register
  window. The GBA-facing knobs are `a7_vector`, save type/map/timings, RTC and
  the `pad_*`/`gpio_*` overrides — none touch serial.
* LGY11's GPIO overrides are DS-mode GPIO (`0x10147100`), not GBA serial lines.
* There is no GBA link connector on a 3DS, and the IR port and 802.11 are
  separate buses with no path to the block.

But the serial port itself is hardware, and it was measured rather than assumed
([Link probe](Link-Probe)):

| test | on a 3DS | a real GBA, no cable |
|---|---|---|
| idle line state (`RCNT` low nibble, general-purpose mode) | `000F` — SC/SD/SI/SO all high | pulled high |
| 8-bit normal transfer, 256 kHz | completes, `D=FF` | completes, `FF` |
| 8-bit normal transfer, 2 MHz | completes, `D=FF` | completes, `FF` |
| 32-bit normal transfer, 256 kHz | completes, `D=FFFFFFFF` | completes, `FFFFFFFF` |
| multiplayer round as parent, no children | **never ends** — busy still set after 64 ms (`T=0x104C5E`, ≈1.07 M cycles) | ends when the next child does not answer |
| `SIOCNT` read-back | `1234`→`1204`, `FFFF`→`7FAF` (read-only zero bits 15, 6, 4) | same |
| `RCNT` write `8000` | reads `800F`: bit 15 stores, low nibble is line state | same |
| transfer time | `0xE92` (~222 µs) on two rows | 512 cycles (8-bit) / 2048 (32-bit) |

So the block is a real serial port, not a stub, and a title that probes in
normal mode and falls through to single player already works. The two deviations
— a multiplayer round that never completes, and a completion time that does not
follow the programmed rate — are what force a shim for multiplayer and a
register shadow rather than read-back.

What page 1 of the probe could not answer — vector contents, whether the GBA may
write the IRQ slot, whether EWRAM executes, whether the stock IRQ path reaches
`0x03007FFC` — is page 2, which has not been captured on hardware.

## 2. The four mechanisms that make interception possible

| mechanism | evidence | usable for |
|---|---|---|
| `Lgy9.a7_vector[8]` — 32 bytes of **code** overlaid on the ARM7 low address space, writable at runtime | `lgy9.h:41`; `setupBiosOverlay()` writes it and patches SWI 1 → `0x26` | replacing SWI/IRQ vectors live, without touching the game |
| 512-byte executable window at GBA `0x03007E00`, ARM9 alias `0x080BFE00` | `LGY9_ARM7_STUB_LOC` / `LGY9_ARM7_STUB_LOC9`; `_gba_boot_swi_a9_addr` in `lgy7_code.s` | a bootstrap that runs before the game, with full GBA access |
| ROM window `0x08000000`–`0x09FFFFFF` backed by FCRAM | `LGY_ROM_LOC = FCRAM_BASE`; `fixRomPadding()` fills all 32 MiB | **code storage**: the shim lives in ROM space past the image |
| save aperture remap + IWRAM window `0x080B8000` | `LGY_backupGbaSave()`; see [Memory windows](Memory-Windows) | a data channel / mailbox between GBA and ARM9 |

`a7_vector` is not a table the hardware decodes. It is straight-line code that
the ARM7 executes from address zero. open_agb_firm's overlay is four
instructions:

```asm
_gba_vector_overlay:
	mov  r0, #1
	mov  r1, #0x4000000
	strb r0, [r1, #0x300]   @ POSTFLG
	ldr  pc, =0x3007E00      @ continue in the ARM7 stub
```

Only 16 of the 32 bytes are used; reset falls through them into the stub.

### Reachability: the EWRAM-only constraint

To hook the **IRQ** vector (the word at `0x18`) you get one 32-bit ARM
instruction, and `b` has a 24-bit signed word offset from `PC = addr + 8`. From
`0x18` that reaches at most `0x0200001C`:

| target | reachable from vector `0x18`? |
|---|---|
| `0x02000000` EWRAM base | yes — the last encodable word |
| `0x02000020`+ | no |
| `0x03000000` IWRAM | no (50 MiB away) |
| `0x03007E00` the stub | no |
| `0x08000000` / `0x09FF0000` ROM | no (128 MiB away) |

Consequences:

* The vector hook can only point at the **first 28 bytes of EWRAM**. A
  `ldr r0,=handler; bx r0` trampoline (12 bytes with its literal pool) fits;
  nothing else does.
* EWRAM belongs to the game, and open_agb_firm's stub runs
  `swi 0x01` (RegisterRamReset), which clears it. Install the trampoline *after*
  the RAM clear — from the stub, just before it jumps to the cartridge — and
  re-install it if a title clears EWRAM later.
* The stub cannot branch to ROM either; that needs `ldr rX,=addr; bx rX`. That
  is fine inside the window. `_gba_boot` is only ~70 bytes (20 ARM + 28 ARM + 22
  Thumb including its pool word), so about 440 of the 512 bytes at
  `0x080BFE00` are free — but appended code must not rely on the SVC/SYS stacks
  the entry sequence sets up.
* Everything else in the shim (SIO thunks, state, mailbox) lives in the ROM
  window and is reached by absolute `bl`/`bx`, so it is unaffected by this limit.

The ROM-window trick is the important one: place the shim at a fixed high
address (e.g. `0x09FF0000`) *instead of* the open-bus pattern, and patched game
code can `bl` into it. That removes the 512-byte limit and keeps the shim out of
the game's RAM.

## 3. What has to be patched, and how

The GBA has no MMU and no traps on IO access: a `strh r0,[r1,#0x128]` to
`SIOMLT_SEND` is invisible to firmware. Two ways in:

### 3a. Site patching (works for any game)

Scan the ROM for accesses into `0x04000120`–`0x0400015A` and rewrite them to
call the shim. GBA code reaches the IO page in a small number of shapes:

* `ldr rN, =0x04000000` (or `+off`) literal plus `ldrh`/`strh [rN,#off2]`;
* PC-relative literal loads of `0x0400012x` directly;
* a base pointer computed once and reused across a whole driver.

A scanner over the 32 MiB image, limited to ARM/Thumb loads/stores with resolved
literals, finds these reliably. Then either insert a `bl` thunk per site, or —
cheaper — rewrite the base literal to point at a **shadow IO page** the shim
owns. The shadow page cannot be write-protected (the GBA has no MPU), so stores
still need thunks or a page the shim refreshes each round.

### 3b. SDK-signature patching (cheap, per-title)

Almost every commercial GBA game links an SDK serial driver (`SiStart`,
`SiWaitSend`, `SioSendAndReceive`, the `Sio*` family in `libagbsyscall` /
`libgsi`). Those routines are small, have stable prologues, and sit behind a
handful of addresses. Matching them by byte signature or by the `0x04000120`
cluster they touch is the same technique the save-type detector already uses,
and yields one hook per title instead of dozens of sites.

Ship both: 3b for a curated list, 3a as the generic fallback with a dry-run
report ("N SIO sites found, M patched").

### 3c. The vector hook (no patch needed, for time-keeping)

Point the ARM7 IRQ vector (`a7_vector[6]`, word at `0x18`) at the EWRAM
trampoline, tail-call the shim, then chain to the game's handler — the pointer
the game left at IWRAM `0x03007FFC`, where the BIOS dispatcher reads it. That
gives the link state machine a clock and gives RetroAchievements a periodic
hook.

Two details decide whether it works:

* the trampoline is forced into EWRAM by the one-instruction slot, so it must be
  installed after `swi 0x01` and re-installed if the game clears EWRAM;
* the game's handler must still run. Save the original `0x03007FFC` value,
  preserve `r0`–`r3`/`lr` and the SPSR path, and restore-and-branch afterwards.
  An IRQ hook that returns with wrong flags breaks the game's audio and input,
  not just ours.

open_agb_firm proves the *write* side from the ARM9 (`setupBiosOverlay` writes
`a7_vector`). Four things are not proven: what sits in the IRQ slot today,
whether the GBA can write that slot itself, whether `0x02000000` executes, and
whether a handler at `0x03007FFC` is reached through the stock vector. Page 2 of
[the probe](Link-Probe) measures all four.

## 4. Shim design

```
GBA side (ROM window + IWRAM mailbox)
  sio_thunk_ld16 / sio_thunk_st16   per patched site, mode-dispatch
  sio_state                          mode, baud, SIOCNT shadow, shift regs
  sio_tick                           called from the IRQ hook each VBlank
  mailbox                            struct in IWRAM, also visible to ARM9

ARM9 side (open_agb_firm ARM9 section)
  mailbox poll  → exchange bytes with the ARM11 over PXI
  save-bus staging (if the mailbox must survive a boot)

ARM11 side (open_agb_firm ARM11 section)
  link transport: UDS or UDP; peer table; round scheduler
  protocol: normal / multiplayer / UART / JOY (wireless adapter)
```

Register semantics to reproduce:

| mode | `SIOCNT` bits | behaviour |
|---|---|---|
| 0 normal, 8/32-bit | start, baud 262 k/524 k/1 M/2 M, SI/SD/IRQ | master shifts 8 or 32 bits, slave answers with its `SIODATA` |
| 1 multiplayer | baud 115 k/2 M, SI/SD, 4 slots | one 16-bit word per unit per round; all four shift together |
| 2 UART | 9600/38400/57600/115200, 8N1 | byte-at-a-time |
| 3 JOY bus | 2 Mbit/s, `JOYCNT`/`JOY_RECV`/`JOY_TRANS`/`JOYSTAT` | the wireless adapter |

Multiplayer is the hard one: the GBA protocol expects every unit in the same
round, and a late unit returns garbage to everybody. The shim makes the round a
**barrier** — collect one word from each peer, then release all — with a
deadline.

### Transport

Budget:

* GBA frame: 16.74 ms (59.73 Hz); one round per frame is the natural cadence.
* Local wireless (UDS, 3DS↔3DS): ~2–6 ms round trip in practice.
* WPA2 infrastructure Wi-Fi: ~10–40 ms, with jitter and occasional 100 ms+ stalls.

Games poll the busy bit with a timeout and tolerate a stalled round far better
than a missing partner. The shim should answer "busy, no data yet", let the game
spin, and deliver the word later — that is what makes latency tolerance possible
without rewriting game logic.

Do not promise cycle accuracy. Promise: trading, battling and other turn-based or
tolerant titles work; twitch 4-player racing will desync.

**UDS fits the frame budget, and the second radio is no longer the unknown.**
`AuroraOS/` drives the AR6014 Wi-Fi chip on this console with no system services:

| what AuroraOS proves | detail |
|---|---|
| chip reachable as plain registers | power `CFG11_WIFICNT` (`0x10140180`) bit 0, reset `GPIO_DATA4` (`0x10147028`) bit 0, SDIO host at `0x10122000` in the TMIO layout the SD slot uses |
| bring-up from nothing | CMD5/3/7/52/53, CCCR function 1, CIS `MANFID` `0x0271:0x0201`, BMI upload of four blobs, HTC/WMI |
| a full join and IP stack | WPA2-PSK/CCMP, DHCP, ARP, ICMP, TCP; measured 48 ms ping, ~160 KB/s |
| no service involved | every step is a register or SDIO access from the FIRM's own code |

Three consequences:

* **AGB mode is the unknown, not the chip.** Nothing yet shows that AGB_FIRM's
  kernel lets us touch CFG11 and `0x10122000` while the block streams video.
  It is a ~30-line probe away from being known: power the chip, pulse reset,
  CMD5, read the CIS `MANFID` (expect `0271/0201`). Do that **before** writing
  any transport.
* **Reuse its bring-up, own the transport.** Porting BMI/HTC/WMI and the join
  removes the largest unknown; what remains ours is the link protocol on top.
  Infrastructure mode is not peer-to-peer, though — two consoles need a shared
  access point and UDP. AuroraOS has no UDS/ad-hoc code, so UDS stays new work.
* **The firmware blobs are an install problem.** The four AR6014 images are
  Nintendo copyright; AuroraOS loads them from SD and its Settings screen copies
  them from the console's NAND NWM module. An AGB-mode firmware has no NAND
  filesystem, so the copy must happen outside GBA mode (installer or companion
  app), and the docs must say so rather than shipping blobs.

### "No partner" semantics

Many single-player modes probe the link port and refuse to continue if the probe
hangs. `SIOCNT` must report a clean disconnected state (no SD activity, timeout
flag set) so games fall through. That alone fixes a class of "hangs at the menu
with no cable" bugs and is worth shipping before any networking exists — though
note that the measured block already does this for normal mode, and does *not*
for a multiplayer round.

## 5. Milestones

1. **Probe the block, then hook it.** Block probed; hook not started. Page 1 of
   [the probe](Link-Probe) shows normal-mode fall-through needs no shim and a
   multiplayer round never ends. Page 2 supplies the vector/EWRAM/IRQ
   preconditions and has not been captured on hardware.
   Test: a title that probes the link port falls through to single player, and
   our hook runs every VBlank without disturbing it.
2. **Is the Wi-Fi chip reachable from AGB mode?** ~30 lines in the probe ROM:
   `CFG11_WIFICNT` bit 0, `GPIO_DATA4` bit 0, CMD5, CIS `MANFID`. If it answers,
   the transport is open; if not, no in-console transport exists, which is a
   product decision rather than an implementation detail.
3. **Shadow page + site scanner.** Report SIO sites per ROM, patch to thunks,
   verify against mGBA's link-cable-over-LAN as the reference behaviour.
4. **Normal mode, two consoles**, over the first working transport. Acceptance:
   FireRed ↔ LeafGreen trade and battle across two 3DSes; a two-player tolerant
   title runs.
5. **Multiplayer mode, four consoles.** Barrier scheduler, presence bits.
6. **UART mode.**
7. **AGB-015 device model.** Acceptance: Union Room join on two consoles.
8. **UDS as the low-latency transport**, replacing the UDP bridge from
   milestone 4.
9. **Per-title patch database** with a "hold X to skip patches" escape hatch,
   matching open_agb_firm's patch-skip convention.

Single-pak (multiboot) is out of scope initially: it needs the GBA BIOS
multiboot loader, which the 3DS replaces with a stub.

## 6. Risks and what will not work

* **Per-title patching is permanent maintenance.** A site scanner plus SDK
  signatures keep it bounded; some titles will still need hand work.
* **Latency-sensitive titles desync** even on UDS. Publish a title list rather
  than claiming universal support.
* **Patched ROMs break RetroAchievements identification.** RA hashes the file,
  so link patches must be applied in memory only and the hash must come from the
  unpatched image — see [RetroAchievements](RetroAchievements#correctness-hashing-patches-hardcore).
* **No electrical link.** A game that bit-bangs the link port as GPIO cannot be
  reproduced. Those titles are unfixable.
* **Save-bus contention.** A save-aperture mailbox races the game's own saves.
  Prefer IWRAM; fall back to reserved save space only when IWRAM is full.
