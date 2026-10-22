[Home](Home) > Link probe
---

`tools/linkprobe/` is a single-cartridge GBA ROM that measures the AGB serial
(SIO) block, the ARM7 exception vector block and IRQ delivery, and prints the
results on screen. It needs no peer, no cable, and no change to open_agb_firm.

It exists because the link-cable design rests on claims that were predictions,
not measurements:

* gbatek (`ds.md`, "DS Absent Link Port") says the ARM7 in this hardware family
  carries the complete GBA serial port set, and that *"in GBA mode, the ports
  are working as on real GBA (as when no cable is connected)"*;
* the interception design needs four facts about the vector block that no
  document states.

## Build

```sh
cd tools/linkprobe
make              # probe.gba
```

Needs devkitARM's `arm-none-eabi` toolchain (`/opt/devkitpro/devkitARM` by
default, override with `DEVKITARM=`). No libgba: `crt0.s` sets up the stacks and
`mkrom.py` writes the cartridge header.

The 156-byte Nintendo logo in the header is not vendored from a toolchain: it is
extracted from this console's own firmware (`Process9.code.bin` offset `0x3835C`),
which is the copy Process9 itself uses, and its digest is checked at build time.
A valid header means the ROM boots on a cold AGB boot as well as through
open_agb_firm, and that emulators accept it.

`make CFLAGS+=-DPROBE_FIRST_PAGE=1` starts on page 2, so a headless emulator run
can capture it without injecting a key press.

## Run

Copy `probe.gba` to the SD card and boot it with open_agb_firm — it is a normal
cartridge image, `directBoot` is not required. **A** switches between the two
pages; the screen keeps showing the last one.

## Page 1 — the serial block

```
AGB SIO PROBE  A=NEXT
IDLE C=xxxx R=xxxx       SIOCNT and RCNT before we touch anything
WR 1234=xxxx FFFF=xxxx   SIOCNT written 0x1234 then 0xFFFF, read back each time
WR RCNT =xxxx            RCNT written 0x8000, read back
NORM C=xxxx R=xxxx       normal mode configured, SO high, idle: line state
N8S C=xxxx D=xx T=xxxxx  normal 8-bit, 256 kHz
N8F C=xxxx D=xx T=xxxxx  normal 8-bit, 2 MHz
N32 C=xxxx D=xxxxxxxx    normal 32-bit, 256 kHz
N32 T=xxxxxxxx
MLT C=xxxx T=xxxxxxxx    multiplayer, started as parent, no children
MLT D0=xxxx D1=xxxx      SIOMULTI0/1 after the round
```

How to read it:

* `WR … FFFF` — bit 15 is read-only zero and bit 2 is the incoming SI level, so
  a `0xFFFF` write cannot read back as `0xFFFF` (`7FFF` in an emulator, `7FAF`
  on the console). A block that is not implemented returns `0000` or `FFFF`
  unchanged whatever was written.
* `IDLE R` low nibble is the live SC/SD/SI/SO state. With nothing plugged in
  they are pulled high, so expect `000F`, not 0.
* `N8x D` — on a real GBA with no cable, an internal-clock transfer still
  completes and receives `FF` because SI floats high. `!` (timeout) would mean
  the engine waits for something external.
* `T` at 256 kHz — 64 cycles per bit, so about `0x200` for 8 bits and `0x800`
  for 32 bits on real hardware, plus loop overhead. The counter is 32-bit
  (timer 0 chained into timer 1) because a multiplayer round can take tens of
  milliseconds.
* `MLT` — the interesting part is whether the round ends at all (`!` if not),
  how long it took, and what the mode/busy/IRQ/error bits say afterwards.

## Page 2 — vectors, EWRAM and IRQs

```
AGB VEC/IRQ  A=NEXT
V00=xxxxxxxx ... V1C=xxxxxxxx   the 32-byte ARM7 exception vector block
W18=xxxxxxxx    IRQ slot written with 0xEA000000 and read back, then restored
EWRAM w=xxxxxxxx r=x  "bx lr" copied to 0x02000000, called: r=1 means EWRAM
                      executes and the call returns
IRQ n=nnnnn m=xx  VBlank IRQs counted through the stock vector block, and the
                  CPSR mode the handler was entered in
IE=xxxx IF=xxxx IME=xxxx  the three interrupt registers after the test
```

Why each row matters:

* `V18` should be a branch (`0xEAxxxxxx`) into the BIOS IRQ dispatcher. That word
  is what the hook replaces with `a7_vector[6]`; the shim then chains to the
  game's handler at `0x03007FFC`.
* `W18` equal to the value written means the GBA can program its own IRQ slot
  and no ARM9 write is needed; `W18` equal to `V18` means the block is read-only
  from the GBA side, which is the expected result.
* `EWRAM r=1` is the precondition for the trampoline. If it is 0, EWRAM writes
  need cache maintenance from the ARM9 before they are fetched.
* `IRQ n=` should be 5 (one per VBlank) and `m=1F` (SYS mode), because the GBA
  IRQ dispatcher switches to SYS before calling the handler. `n=0` would mean
  the stock path never reaches `0x03007FFC`, which rules out chaining and forces
  a different hook.

## Hardware run (3DS, AGB_FIRM, no cable)

Recorded in `tools/linkprobe/runs/2026-10-21-3ds.txt`, transcribed from a photo:

| row | reading | meaning |
|---|---|---|
| `IDLE C=0004 R=800F` | bit 15 set, SC/SD/SI/SO high | four pulled-up lines, nothing attached |
| `WR 1234=1204`, `FFFF=7FAF` | read-only-zero bits are 15, 6, 4; bit 2 is the live SI level | a real register with the documented field map |
| `WR RCNT =800F` | bit 15 stores, low nibble is line state | general-purpose mode is bit 15 |
| `N8S C=0000 D=FF` | completed, received `FF` | SI floats high |
| `N8F C=000F D=FF` | 2 MHz row completed | (time illegible in the photo) |
| `N32 C=1000 D=FFFFFFFF` | completed, all ones | SI floats high |
| `MLT C=20AC T=00104C5E` | bit 7 still set after 1,067,102 cycles ≈ 64 ms | **the parent round never ends** |

Normal-mode transfers complete and receive the pulled-high bus state, and the
idle line state reads `000F`: "a real GBA with no cable attached" for
normal-mode probes. Two deviations matter:

* **A multiplayer round never ends.** A real GBA finishes a parent's round when
  the next child fails to answer; here the busy bit stayed set. Multiplayer
  titles therefore hang, so the shim is mandatory for them.
* **The times do not follow the programmed rate.** Two legible rows both read
  `0xE92` (3730 cycles ≈ 222 µs) where 8-bit and 32-bit at 256 kHz should differ
  by 4×. Prompt, so no game times out, but nothing may be derived from it about
  rate accuracy.

Three values in that run are **not quotable**: the 2 MHz time (illegible), the
8-bit `SIOCNT` read-back (the transcription disagrees between rows), and whether
the multiplayer row reports a timeout (no `!` is visible, but `T` matches the
probe's own poll bound). Re-running the current build settles all three.

Page 2 was **not** photographed, so all four vector/EWRAM/IRQ preconditions are
still open.

## Emulator reference run (mGBA, no link)

Emulating the same ROM is a sanity check that the probe itself works. Page 1:

```
IDLE C=0000 R=8000
WR 1234=1234 FFFF=7FFF
WR RCNT =8000
NORM C=0000 R=0001
N8S C=0000 D=00 T=00284
N8F C=000F D=00 T=000A4
N32 C=1000 D=00000000 T=008A4
MLT C=200C T=0007048
MLT D0=0000 D1=0000
```

`D=00` because mGBA has no peer and its SI input reads low, where a real
console's floating SI reads `FF`. `NORM C=0000` is mGBA-specific too: the SO
level written to bit 3 shows up in `RCNT` but not in the `SIOCNT` read-back. The
timings are emulator-specific (idle-loop detection can shorten the busy poll),
so they are evidence that a transfer completed, not a hardware reference.

Page 2 on mGBA: every vector word reads `E129F000`, writes are ignored
(`W18=E129F000`), `EWRAM r=1`, but `IRQ n=00000 m=00` with `IE=0001 IF=0000
IME=0000`. mGBA's HLE BIOS answers the vector region with a constant instead of
its own vector image and, in this build, did not dispatch to `0x03007FFC` — so
page 2 is only meaningful on hardware. It is still worth running: it shows the
page renders and that nothing hangs or crashes.

## Not covered yet

* UART mode, JOY bus mode and the wireless adapter (later milestones).
* The interrupt-on-completion bit (`SIOCNT` bit 14) is only read back, never
  exercised; it belongs with the `IRQ` row once page 2 runs on hardware.
* Any actual peer. Two-console tests need a second unit with one end in
  normal-mode slave, or a host-side SIO emulator; the multiplayer parent path
  above is the single-unit half of that.
