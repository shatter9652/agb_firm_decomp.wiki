# `FUN_1ff9b14c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9b14c` |
| Size | `0x10` bytes |
| Kind | leaf |
| Source | [`1ff9b14c_FUN_1ff9b14c.c`](../../../src/agb_arm11_boot/c/1ff9b14c_FUN_1ff9b14c.c) |

## Signature

```c
undefined4 FUN_1ff9b14c(int *param_1,int *param_2);
```

## Callers

- `1ff99fac FUN_1ff99fac`
- `1ffa3408 FUN_1ffa3408`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ff9b14c(int *param_1,int *param_2)

{
  if (*param_1 != *param_2) {
    return 1;
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
