# `FUN_1ff9ce88`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9ce88` |
| Size | `0x10` bytes |
| Kind | leaf |
| Source | [`1ff9ce88_FUN_1ff9ce88.c`](../../../src/agb_arm11_boot/c/1ff9ce88_FUN_1ff9ce88.c) |

## Signature

```c
void FUN_1ff9ce88(uint param_1);
```

## Callers

- `1ff9ca2c FUN_1ff9ca2c`

## Callees

_Leaf: no resolved direct calls._

## Referenced data

- `1ff9ce98 undefined4`

## Decompiled body

```c
void FUN_1ff9ce88(uint param_1)

{
  *DAT_1ff9ce98 = (param_1 & 0x3ff) + 0xf0000;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
