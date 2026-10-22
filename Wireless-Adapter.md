[Home](Home) > Wireless adapter
---

The GBA Wireless Adapter (AGB-015) is not a cartridge and not a link cable. It
is a device on the GBA's **JOY bus** — SIO mode 3 — and it is what Pokémon
FireRed, LeafGreen and Emerald use for the Union Room, trading and battling.

On a 3DS the adapter is as absent as the link connector, so the same
interception machinery applies; only the register model differs.

## What the adapter is

| | |
|---|---|
| connection | GBA EXT port, SIO mode 3 (JOY bus) |
| registers | `JOYCNT`, `JOY_RECV`, `JOY_TRANS`, `JOYSTAT`, `JOYCNT` at `0x04000140`–`0x0400015A` |
| link speed | 2 Mbit/s |
| protocol | `librfu`: connect, then fixed-slot packets of up to ~200 bytes, with a beacon/clock discipline driven by the adapter |
| titles | Pokémon Gen 3 (FRLG/Emerald) and a few dozen others |

## Plan

Model the AGB-015 as a **device behind the link shim**: implement
`JOYCNT`/`JOY_RECV`/`JOY_TRANS`/`JOYSTAT` and the command set, and relay the
slot traffic to peers over the same transport as the wired link.

Do **not** try to route the adapter through `SIODATA` emulation. The protocols
differ: multiplayer mode is a four-word barrier per round, while the adapter has
its own command layer, slot assignment and clock recovery.

## Why this is a separate milestone

* The adapter's own firmware handshake is undocumented in the GBA SDK headers.
  The usable reference is the Pokémon decompilation (`pokeemerald`
  `librfu`/`librfu_intr`) plus the adapter's command list.
* Getting `librfu` right is a state machine of its own; doing it before wired
  link works would mean debugging two new protocols at once.
* Its payoff is concentrated: the Pokémon titles are the reason people ask for
  wireless link support in the first place, so it is worth doing — after
  milestone 4 of [Link cable](Link-Cable#5-milestones).

## Scope note: single-pak (multiboot)

Out of scope initially. It requires the GBA BIOS multiboot loader, which the 3DS
replaces with a stub. Implementing it means writing a multiboot host in the
shim and a matching client in the peer's shim — possible, but it belongs after
two-console wired link is solid.
