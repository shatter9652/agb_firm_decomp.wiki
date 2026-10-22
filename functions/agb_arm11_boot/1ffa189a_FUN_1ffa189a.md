# `FUN_1ffa189a`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa189a` |
| Size | `0x10` bytes |
| Kind | leaf |
| Source | [`1ffa189a_FUN_1ffa189a.c`](../../../src/agb_arm11_boot/c/1ffa189a_FUN_1ffa189a.c) |

## Signature

```c
undefined4 FUN_1ffa189a(int *param_1,int *param_2);
```

## Callers

- `1ffa0b24 FUN_1ffa0b24`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ffa189a(int *param_1,int *param_2)

{
  if (*param_1 != *param_2) {
    return 1;
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
