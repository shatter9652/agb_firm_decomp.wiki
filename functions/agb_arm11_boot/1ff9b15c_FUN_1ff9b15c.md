# `FUN_1ff9b15c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9b15c` |
| Size | `0x3c` bytes |
| Kind | regular |
| Source | [`1ff9b15c_FUN_1ff9b15c.c`](../../../src/agb_arm11_boot/c/1ff9b15c_FUN_1ff9b15c.c) |

## Signature

```c
undefined4 FUN_1ff9b15c(undefined4 param_1,int param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `1ff98ef0 FUN_1ff98ef0`

## Callees

- `1ff9c3ba FUN_1ff9c3ba`
- `1ff9f4f0 FUN_1ff9f4f0`

## Decompiled body

```c
undefined4 FUN_1ff9b15c(undefined4 param_1,int param_2,undefined4 param_3,undefined4 param_4)

{
  int iVar1;
  undefined1 local_10;
  undefined3 uStack_f;
  
  _local_10 = CONCAT31((int3)((uint)param_4 >> 8),*(undefined1 *)(param_2 + 0x7e));
  if ((-1 < *(int *)(param_2 + 0x90)) && (iVar1 = FUN_1ff9c3ba(&local_10), iVar1 != 0)) {
    return *(undefined4 *)(param_2 + 0x90);
  }
  iVar1 = FUN_1ff9c3ba(&local_10,0);
  if (iVar1 != 0) {
    return 0;
  }
  FUN_1ff9f4f0();
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
