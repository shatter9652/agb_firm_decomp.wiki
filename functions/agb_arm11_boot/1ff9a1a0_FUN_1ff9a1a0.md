# `FUN_1ff9a1a0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9a1a0` |
| Size | `0x10` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9a1a0_FUN_1ff9a1a0.c`](../../../src/agb_arm11_boot/c/1ff9a1a0_FUN_1ff9a1a0.c) |

## Signature

```c
void FUN_1ff9a1a0(undefined4 param_1,undefined1 param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `1ff9cd00 FUN_1ff9cd00`
- `1ff98c5c FUN_1ff98c5c`

## Callees

- `1ffa50c8 FUN_1ffa50c8`

## Decompiled body

```c
void FUN_1ff9a1a0(undefined4 param_1,undefined1 param_2,undefined4 param_3,undefined4 param_4)

{
  undefined1 local_8;
  undefined3 uStack_7;
  
  _local_8 = CONCAT31((int3)((uint)param_4 >> 8),param_2);
  FUN_1ffa50c8(param_1,&local_8,0);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
