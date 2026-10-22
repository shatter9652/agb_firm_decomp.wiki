# `FUN_1ff9fcda`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9fcda` |
| Size | `0x1e` bytes |
| Kind | leaf |
| Source | [`1ff9fcda_FUN_1ff9fcda.c`](../../../src/agb_arm11_boot/c/1ff9fcda_FUN_1ff9fcda.c) |

## Signature

```c
undefined4 FUN_1ff9fcda(int *param_1,int *param_2);
```

## Callers

- `1ffa53c4 FUN_1ffa53c4`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ff9fcda(int *param_1,int *param_2)

{
  if (param_1[2] < *param_2 + param_1[1]) {
    return 0;
  }
  *param_1 = *param_2;
  *param_2 = *param_2 + param_1[1];
  return 1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
