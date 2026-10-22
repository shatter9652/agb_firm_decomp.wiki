# `FUN_1ff9e0a8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9e0a8` |
| Size | `0x1c` bytes |
| Kind | leaf |
| Source | [`1ff9e0a8_FUN_1ff9e0a8.c`](../../../src/agb_arm11_boot/c/1ff9e0a8_FUN_1ff9e0a8.c) |

## Signature

```c
undefined4 FUN_1ff9e0a8(int param_1,int param_2,int param_3,int param_4);
```

## Callers

- `1ffa03cc FUN_1ffa03cc`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ff9e0a8(int param_1,int param_2,int param_3,int param_4)

{
  if (((*(int *)(param_1 + 8) == param_3) && (*(int *)(param_1 + 0xc) == param_2)) &&
     (*(int *)(param_1 + 0x10) == param_4)) {
    return 1;
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
