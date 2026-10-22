# `FUN_1ff9cf30`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9cf30` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`1ff9cf30_FUN_1ff9cf30.c`](../../../src/agb_arm11_boot/c/1ff9cf30_FUN_1ff9cf30.c) |

## Signature

```c
undefined8 FUN_1ff9cf30(undefined4 *param_1,undefined4 *param_2);
```

## Callers

- `1ff990bc FUN_1ff990bc`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined8 FUN_1ff9cf30(undefined4 *param_1,undefined4 *param_2)

{
  *param_1 = *param_2;
  return CONCAT44(param_2,1);
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
