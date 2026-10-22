# `FUN_1ffa177c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa177c` |
| Size | `0x1a` bytes |
| Kind | leaf |
| Source | [`1ffa177c_FUN_1ffa177c.c`](../../../src/agb_arm11_boot/c/1ffa177c_FUN_1ffa177c.c) |

## Signature

```c
undefined4 FUN_1ffa177c(undefined4 *param_1,int param_2);
```

## Callers

- `1ffa1050 FUN_1ffa1050`

## Callees

_Leaf: no resolved direct calls._

## Referenced data

- `1ffa1798 undefined4`

## Decompiled body

```c
undefined4 FUN_1ffa177c(undefined4 *param_1,int param_2)

{
  if (*DAT_1ffa1798 == param_2) {
    *param_1 = 0;
    return 1;
  }
  *param_1 = 0xffffffff;
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
