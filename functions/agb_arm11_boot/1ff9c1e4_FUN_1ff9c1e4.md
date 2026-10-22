# `FUN_1ff9c1e4`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9c1e4` |
| Size | `0x18` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9c1e4_FUN_1ff9c1e4.c`](../../../src/agb_arm11_boot/c/1ff9c1e4_FUN_1ff9c1e4.c) |

## Signature

```c
void FUN_1ff9c1e4(int param_1,byte param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `1ff9b068 FUN_1ff9b068`

## Callees

- `1ffa54bc FUN_1ffa54bc`

## Decompiled body

```c
void FUN_1ff9c1e4(int param_1,byte param_2,undefined4 param_3,undefined4 param_4)

{
  byte local_8;
  undefined3 uStack_7;
  
  _local_8 = CONCAT31((int3)((uint)param_4 >> 8),~param_2);
  FUN_1ffa54bc(*(int *)(param_1 + 0x8c) + -0xb8,&local_8,0);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
