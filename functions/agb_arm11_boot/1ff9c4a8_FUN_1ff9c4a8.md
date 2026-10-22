# `FUN_1ff9c4a8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9c4a8` |
| Size | `0x8` bytes |
| Kind | leaf |
| Source | [`1ff9c4a8_FUN_1ff9c4a8.c`](../../../src/agb_arm11_boot/c/1ff9c4a8_FUN_1ff9c4a8.c) |

## Signature

```c
undefined4 FUN_1ff9c4a8(undefined4 *param_1,undefined4 *param_2);
```

## Callers

- `1ffa51bc FUN_1ffa51bc`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ff9c4a8(undefined4 *param_1,undefined4 *param_2)

{
  *param_2 = *param_1;
  return 1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
