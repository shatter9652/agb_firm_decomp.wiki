# `FUN_1ff9fc2c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9fc2c` |
| Size | `0xa` bytes |
| Kind | leaf |
| Source | [`1ff9fc2c_FUN_1ff9fc2c.c`](../../../src/agb_arm11_boot/c/1ff9fc2c_FUN_1ff9fc2c.c) |

## Signature

```c
undefined4 FUN_1ff9fc2c(int param_1);
```

## Callers

- `1ff9fd8e FUN_1ff9fd8e`
- `1ff9a0c6 FUN_1ff9a0c6`

## Callees

_Leaf: no resolved direct calls._

## Referenced data

- `1ff9fc38 undefined4`

## Decompiled body

```c
undefined4 FUN_1ff9fc2c(int param_1)

{
  return *(undefined4 *)(param_1 * 8 + DAT_1ff9fc38 + 4);
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
