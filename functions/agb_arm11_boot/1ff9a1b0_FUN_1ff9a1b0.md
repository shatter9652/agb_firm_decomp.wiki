# `FUN_1ff9a1b0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9a1b0` |
| Size | `0x8` bytes |
| Kind | leaf |
| Source | [`1ff9a1b0_FUN_1ff9a1b0.c`](../../../src/agb_arm11_boot/c/1ff9a1b0_FUN_1ff9a1b0.c) |

## Signature

```c
undefined4 FUN_1ff9a1b0(undefined4 *param_1,undefined4 *param_2);
```

## Callers

- `1ff9cc7c FUN_1ff9cc7c`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ff9a1b0(undefined4 *param_1,undefined4 *param_2)

{
  *param_2 = *param_1;
  return 1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
