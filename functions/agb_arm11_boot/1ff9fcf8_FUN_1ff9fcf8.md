# `FUN_1ff9fcf8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9fcf8` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`1ff9fcf8_FUN_1ff9fcf8.c`](../../../src/agb_arm11_boot/c/1ff9fcf8_FUN_1ff9fcf8.c) |

## Signature

```c
undefined4 FUN_1ff9fcf8(int *param_1,int *param_2);
```

## Callers

- `1ffa5410 FUN_1ffa5410`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ff9fcf8(int *param_1,int *param_2)

{
  param_1[1] = *param_2;
  if (*param_2 < *param_1) {
    *param_2 = *param_2 + -1;
    return 1;
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
