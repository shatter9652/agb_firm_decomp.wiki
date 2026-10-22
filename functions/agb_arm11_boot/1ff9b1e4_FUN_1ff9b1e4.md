# `FUN_1ff9b1e4`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9b1e4` |
| Size | `0x8` bytes |
| Kind | leaf |
| Source | [`1ff9b1e4_FUN_1ff9b1e4.c`](../../../src/agb_arm11_boot/c/1ff9b1e4_FUN_1ff9b1e4.c) |

## Signature

```c
undefined4 FUN_1ff9b1e4(undefined1 *param_1,undefined1 *param_2);
```

## Callers

- `1ffa5030 FUN_1ffa5030`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ff9b1e4(undefined1 *param_1,undefined1 *param_2)

{
  *param_2 = *param_1;
  return 1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
