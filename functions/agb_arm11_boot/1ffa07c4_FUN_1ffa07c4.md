# `FUN_1ffa07c4`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa07c4` |
| Size | `0x10` bytes |
| Kind | leaf |
| Source | [`1ffa07c4_FUN_1ffa07c4.c`](../../../src/agb_arm11_boot/c/1ffa07c4_FUN_1ffa07c4.c) |

## Signature

```c
undefined4 FUN_1ffa07c4(undefined4 param_1,int param_2);
```

## Callers

- `1ff9be2c FUN_1ff9be2c`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ffa07c4(undefined4 param_1,int param_2)

{
  *(undefined4 *)(*(int *)(param_2 + 0x8c) + -0xec) = 1;
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
