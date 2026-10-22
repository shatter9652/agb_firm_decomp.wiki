# `FUN_1ff9f76c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9f76c` |
| Size | `0x8` bytes |
| Kind | leaf |
| Source | [`1ff9f76c_FUN_1ff9f76c.c`](../../../src/agb_arm11_boot/c/1ff9f76c_FUN_1ff9f76c.c) |

## Signature

```c
undefined4 FUN_1ff9f76c(int param_1);
```

## Callers

- `1ff9f8d0 FUN_1ff9f8d0`

## Callees

_Leaf: no resolved direct calls._

## Referenced data

- `1ff9f774 undefined4`

## Decompiled body

```c
undefined4 FUN_1ff9f76c(int param_1)

{
  return *(undefined4 *)(DAT_1ff9f774 + param_1 * 4);
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
