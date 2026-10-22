# `FUN_1ff9a2c0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9a2c0` |
| Size | `0x10` bytes |
| Kind | leaf |
| Source | [`1ff9a2c0_FUN_1ff9a2c0.c`](../../../src/agb_arm11_boot/c/1ff9a2c0_FUN_1ff9a2c0.c) |

## Signature

```c
undefined4 * FUN_1ff9a2c0(undefined4 *param_1);
```

## Callers

- `1ff98180 FUN_1ff98180`
- `1ff987a8 FUN_1ff987a8`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 * FUN_1ff9a2c0(undefined4 *param_1)

{
  (**(code **)(*(int *)*param_1 + 0x10))();
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
