# Supervisor calls

SVC immediates observed in each module, with the number of call sites.
Names come from `3ds-Ghidra-Scripts-Java/LabelSVCFunctions.java`, the
same table the labelling script uses.

## AgbBg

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

## Process9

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

