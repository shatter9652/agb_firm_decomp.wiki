# `Process9`

ARM9 system module: the AGB save-bus proxy, ARM7 stub install, title/media services and FIRM checking.

## Facts

| | |
|---|---|
| First function (symbol order) | `08020000` |
| Functions | 1960 |
| Data objects | 1682 |
| `.text` bytes | 257000 |
| Language | `ARM:LE:32:v5t` |
| Decompiled | 1960/1960 |
| Source | [`src/Process9/c`](../../src/Process9/c) |
| Symbols | [`symbols/Process9.csv`](../../symbols/Process9.csv) |

## Memory blocks

| block | start | end | size | flags |
|---|---|---|---|---|
| `ram` | `08020000` | `0805ebe7` | 257000 | `rwx` |

## Most called functions

- `FUN_08039b40` — 91 call sites
- `FUN_08039660` — 59 call sites
- `FUN_08039b78` — 53 call sites
- `FUN_08039932` — 53 call sites
- `thunk_FUN_0803970c` — 52 call sites
- `FUN_08039900` — 50 call sites
- `FUN_08039e10` — 49 call sites
- `FUN_0803900c` — 44 call sites
- `FUN_080395a4` — 42 call sites
- `FUN_08039d0c` — 41 call sites
- `FUN_08039c18` — 34 call sites
- `FUN_08039c22` — 34 call sites
- `FUN_08039c34` — 34 call sites
- `FUN_08039f04` — 30 call sites
- `FUN_08039b4c` — 29 call sites

## Functions with no direct callers

- [`FUN_08020000`](../functions/Process9/08020000_FUN_08020000.md) at `08020000`
- [`FUN_08020598`](../functions/Process9/08020598_FUN_08020598.md) at `08020598`
- [`FUN_08020714`](../functions/Process9/08020714_FUN_08020714.md) at `08020714`
- [`FUN_08020c96`](../functions/Process9/08020c96_FUN_08020c96.md) at `08020c96`
- [`FUN_08020d00`](../functions/Process9/08020d00_FUN_08020d00.md) at `08020d00`
- [`FUN_080214b0`](../functions/Process9/080214b0_FUN_080214b0.md) at `080214b0`
- [`FUN_08022744`](../functions/Process9/08022744_FUN_08022744.md) at `08022744`
- [`FUN_08022ca6`](../functions/Process9/08022ca6_FUN_08022ca6.md) at `08022ca6`
- [`FUN_08025696`](../functions/Process9/08025696_FUN_08025696.md) at `08025696`
- [`FUN_08025720`](../functions/Process9/08025720_FUN_08025720.md) at `08025720`
- [`FUN_08025ed8`](../functions/Process9/08025ed8_FUN_08025ed8.md) at `08025ed8`
- [`FUN_08025f34`](../functions/Process9/08025f34_FUN_08025f34.md) at `08025f34`
- [`FUN_08026d5c`](../functions/Process9/08026d5c_FUN_08026d5c.md) at `08026d5c`
- [`FUN_08026d74`](../functions/Process9/08026d74_FUN_08026d74.md) at `08026d74`
- [`FUN_08026d82`](../functions/Process9/08026d82_FUN_08026d82.md) at `08026d82`
- … 165 more (see the function index)

## Supervisor calls used

| svc | call sites |
|---|---|
| `0x1a (CreateTimer)` | 1 |
| `0x54 (FlushProcessDataCache)` | 1 |
| `0x18 (SignalEvent)` | 1 |
| `0x13 (CreateMutex)` | 1 |
| `0x28 (GetSystemTick)` | 1 |
| `0x14 (ReleaseMutex)` | 1 |
| `0x24 (WaitSynchronization1)` | 1 |
| `0x17 (CreateEvent)` | 1 |
| `0x23 (CloseHandle)` | 1 |
| `0x21 (CreateAddressArbiter)` | 1 |
| `0xa (SleepThread)` | 1 |
| `0x3c (Break)` | 1 |
| `0x8 (CreateThread)` | 1 |
| `0x51 (UnbindInterrupt)` | 1 |
| `0x25 (WaitSynchronizationN)` | 1 |
| `0x50 (BindInterrupt)` | 1 |
| `0x7b (Backdoor)` | 1 |
| `0x7c (KernelSetState)` | 1 |
| `0x9 (ExitThread)` | 1 |
| `0x22 (ArbitrateAddress)` | 1 |
| `0x1c (CancelTimer)` | 1 |
| `0x37 (GetThreadId)` | 1 |
| `0x1b (SetTimer)` | 1 |
| `0xb (GetThreadPriority)` | 1 |
| `0xc (SetThreadPriority)` | 1 |
| `0x19 (ClearEvent)` | 1 |
| `0x52 (InvalidateProcessDataCache)` | 1 |
| `0x53 (StoreProcessDataCache)` | 1 |

## Function index

All 1960 functions: [index](../functions/Process9/index.md).

