# `FUN_1ff9ea78`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9ea78` |
| Size | `0x14` bytes |
| Kind | leaf |
| Source | [`1ff9ea78_FUN_1ff9ea78.c`](../../../src/agb_arm11_boot/c/1ff9ea78_FUN_1ff9ea78.c) |

## Signature

```c
undefined4 FUN_1ff9ea78(int param_1);
```

## Callers

- `1ffa1454 FUN_1ffa1454`
- `1ffa01e4 FUN_1ffa01e4`
- `1ffa0048 FUN_1ffa0048`
- `1ff9ded6 FUN_1ff9ded6`

## Callees

_Leaf: no resolved direct calls._

## Referenced data

- `1ff9ea8c undefined4`

## Decompiled body

```c
undefined4 FUN_1ff9ea78(int param_1)

{
  if ((uint)(param_1 + DAT_1ff9ea8c) < 0xd000) {
    return 1;
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
