# `FUN_1ffa143c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa143c` |
| Size | `0x14` bytes |
| Kind | leaf |
| Source | [`1ffa143c_FUN_1ffa143c.c`](../../../src/agb_arm11_boot/c/1ffa143c_FUN_1ffa143c.c) |

## Signature

```c
undefined4 FUN_1ffa143c(int param_1);
```

## Callers

- `1ff9dd28 FUN_1ff9dd28`
- `1ff9ded6 FUN_1ff9ded6`

## Callees

_Leaf: no resolved direct calls._

## Referenced data

- `1ffa1450 undefined4`

## Decompiled body

```c
undefined4 FUN_1ffa143c(int param_1)

{
  if ((uint)(param_1 + DAT_1ffa1450) < 0xd000) {
    return 1;
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
