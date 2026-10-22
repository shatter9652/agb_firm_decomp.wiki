# `FUN_1ff9c5a6`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9c5a6` |
| Size | `0x12` bytes |
| Kind | leaf |
| Source | [`1ff9c5a6_FUN_1ff9c5a6.c`](../../../src/agb_arm11_boot/c/1ff9c5a6_FUN_1ff9c5a6.c) |

## Signature

```c
undefined4 FUN_1ff9c5a6(int *param_1,int *param_2);
```

## Callers

- `1ffa532c FUN_1ffa532c`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ff9c5a6(int *param_1,int *param_2)

{
  *param_1 = *param_2;
  if ((int *)*param_2 != (int *)0x0) {
    *param_2 = *(int *)*param_2;
  }
  return 1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
