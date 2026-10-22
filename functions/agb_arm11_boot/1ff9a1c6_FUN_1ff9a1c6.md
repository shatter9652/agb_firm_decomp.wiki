# `FUN_1ff9a1c6`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9a1c6` |
| Size | `0x8` bytes |
| Kind | leaf |
| Source | [`1ff9a1c6_FUN_1ff9a1c6.c`](../../../src/agb_arm11_boot/c/1ff9a1c6_FUN_1ff9a1c6.c) |

## Signature

```c
undefined4 FUN_1ff9a1c6(undefined2 *param_1,undefined2 *param_2);
```

## Callers

- `1ffa4e84 FUN_1ffa4e84`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ff9a1c6(undefined2 *param_1,undefined2 *param_2)

{
  *param_2 = *param_1;
  return 1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
