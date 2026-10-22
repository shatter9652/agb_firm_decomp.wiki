# `AgbBg`

ARM11 application/back-end: FCRAM and AXI-WRAM reconfiguration, GBA frame capture and scaling, input, LGY11 and LGYCAP programming.

## Facts

| | |
|---|---|
| First function (symbol order) | `00300158` |
| Functions | 1013 |
| Data objects | 1166 |
| `.text` bytes | 1201704 |
| Language | `ARM:LE:32:v6` |
| Decompiled | 1013/1013 |
| Source | [`src/AgbBg/c`](../../src/AgbBg/c) |
| Symbols | [`symbols/AgbBg.csv`](../../symbols/AgbBg.csv) |

## Memory blocks

| block | start | end | size | flags |
|---|---|---|---|---|
| `ram` | `00300000` | `00425627` | 1201704 | `rwx` |

## Most called functions

- `FUN_00330a58` — 27 call sites
- `switch8_r3` — 13 call sites
- `FUN_003308b4` — 11 call sites
- `FUN_003314e0` — 11 call sites
- `FUN_003313c0` — 10 call sites
- `FUN_00330b98` — 10 call sites
- `FUN_00330b7c` — 10 call sites
- `FUN_003303dc` — 10 call sites
- `FUN_0032db74` — 10 call sites
- `FUN_0032edc4` — 10 call sites
- `FUN_0032ce14` — 10 call sites
- `FUN_003309c4` — 9 call sites
- `FUN_0032f49c` — 9 call sites
- `FUN_00330fc4` — 9 call sites
- `FUN_0032c68c` — 9 call sites

## Functions with no direct callers

- [`FUN_00300682`](../functions/AgbBg/00300682_FUN_00300682.md) at `00300682`
- [`FUN_0030156c`](../functions/AgbBg/0030156c_FUN_0030156c.md) at `0030156c`
- [`FUN_00301888`](../functions/AgbBg/00301888_FUN_00301888.md) at `00301888`
- [`FUN_00301a7a`](../functions/AgbBg/00301a7a_FUN_00301a7a.md) at `00301a7a`
- [`FUN_00301e7a`](../functions/AgbBg/00301e7a_FUN_00301e7a.md) at `00301e7a`
- [`FUN_0030247a`](../functions/AgbBg/0030247a_FUN_0030247a.md) at `0030247a`
- [`FUN_003026f8`](../functions/AgbBg/003026f8_FUN_003026f8.md) at `003026f8`
- [`FUN_00302900`](../functions/AgbBg/00302900_FUN_00302900.md) at `00302900`
- [`FUN_00302924`](../functions/AgbBg/00302924_FUN_00302924.md) at `00302924`
- [`FUN_00302a3e`](../functions/AgbBg/00302a3e_FUN_00302a3e.md) at `00302a3e`
- [`FUN_00302d46`](../functions/AgbBg/00302d46_FUN_00302d46.md) at `00302d46`
- [`FUN_00302f36`](../functions/AgbBg/00302f36_FUN_00302f36.md) at `00302f36`
- [`FUN_00303132`](../functions/AgbBg/00303132_FUN_00303132.md) at `00303132`
- [`FUN_003036a4`](../functions/AgbBg/003036a4_FUN_003036a4.md) at `003036a4`
- [`FUN_003037d0`](../functions/AgbBg/003037d0_FUN_003037d0.md) at `003037d0`
- … 110 more (see the function index)

## Supervisor calls used

| svc | call sites |
|---|---|
| `0x24 (WaitSynchronization1)` | 1 |
| `0x19 (ClearEvent)` | 1 |
| `0x27 (DuplicateHandle)` | 1 |
| `0x23 (CloseHandle)` | 1 |
| `0x17 (CreateEvent)` | 1 |
| `0x3c (Break)` | 1 |
| `0x18 (SignalEvent)` | 1 |
| `0xa (SleepThread)` | 1 |
| `0x50 (BindInterrupt)` | 1 |
| `0x57 (GetDmaState)` | 1 |
| `0x28 (GetSystemTick)` | 1 |
| `0x14 (ReleaseMutex)` | 1 |
| `0x56 (StopDma)` | 1 |
| `0x22 (ArbitrateAddress)` | 1 |
| `0x25 (WaitSynchronizationN)` | 1 |
| `0x54 (FlushProcessDataCache)` | 1 |
| `0xc (SetThreadPriority)` | 1 |

## Function index

All 1013 functions: [index](../functions/AgbBg/index.md).

