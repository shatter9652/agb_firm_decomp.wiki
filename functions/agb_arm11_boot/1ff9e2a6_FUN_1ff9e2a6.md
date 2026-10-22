# `FUN_1ff9e2a6`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9e2a6` |
| Size | `0x10` bytes |
| Kind | leaf |
| Source | [`1ff9e2a6_FUN_1ff9e2a6.c`](../../../src/agb_arm11_boot/c/1ff9e2a6_FUN_1ff9e2a6.c) |

## Signature

```c
undefined4 FUN_1ff9e2a6(int *param_1,int *param_2);
```

## Callers

- `1ffa0700 FUN_1ffa0700`
- `1ff9d8a8 FUN_1ff9d8a8`
- `1ff9e18c FUN_1ff9e18c`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ff9e2a6(int *param_1,int *param_2)

{
  if (*param_1 != *param_2) {
    return 1;
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
