# `FUN_1ff9c92c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9c92c` |
| Size | `0xc` bytes |
| Kind | leaf |
| Source | [`1ff9c92c_FUN_1ff9c92c.c`](../../../src/agb_arm11_boot/c/1ff9c92c_FUN_1ff9c92c.c) |

## Signature

```c
void FUN_1ff9c92c(undefined4 *param_1);
```

## Callers

- `1ff9cae4 FUN_1ff9cae4`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ff9c92c(undefined4 *param_1)

{
  param_1[2] = param_1 + 1;
  param_1[1] = param_1 + 1;
  *param_1 = 0;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
