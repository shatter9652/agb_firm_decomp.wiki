# `FUN_1ff9b20c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9b20c` |
| Size | `0x8` bytes |
| Kind | leaf |
| Source | [`1ff9b20c_FUN_1ff9b20c.c`](../../../src/agb_arm11_boot/c/1ff9b20c_FUN_1ff9b20c.c) |

## Signature

```c
undefined4 FUN_1ff9b20c(undefined1 *param_1,undefined1 *param_2);
```

## Callers

- `1ffa50c8 FUN_1ffa50c8`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ff9b20c(undefined1 *param_1,undefined1 *param_2)

{
  *param_2 = *param_1;
  return 1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
