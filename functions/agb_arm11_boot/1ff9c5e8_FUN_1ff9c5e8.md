# `FUN_1ff9c5e8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9c5e8` |
| Size | `0xe` bytes |
| Kind | leaf |
| Source | [`1ff9c5e8_FUN_1ff9c5e8.c`](../../../src/agb_arm11_boot/c/1ff9c5e8_FUN_1ff9c5e8.c) |

## Signature

```c
int * FUN_1ff9c5e8(int *param_1);
```

## Callers

- `1ff9f000 FUN_1ff9f000`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
int * FUN_1ff9c5e8(int *param_1)

{
  int iVar1;
  
  iVar1 = *param_1;
  *param_1 = 0;
  param_1[1] = param_1[1] - iVar1;
  param_1[2] = param_1[2] - iVar1;
  return param_1 + 3;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
