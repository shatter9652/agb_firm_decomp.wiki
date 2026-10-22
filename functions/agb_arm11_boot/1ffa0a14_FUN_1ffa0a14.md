# `FUN_1ffa0a14`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa0a14` |
| Size | `0x10` bytes |
| Kind | leaf |
| Source | [`1ffa0a14_FUN_1ffa0a14.c`](../../../src/agb_arm11_boot/c/1ffa0a14_FUN_1ffa0a14.c) |

## Signature

```c
undefined4 FUN_1ffa0a14(int *param_1,int *param_2);
```

## Callers

- `1ff9da50 FUN_1ff9da50`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ffa0a14(int *param_1,int *param_2)

{
  if (*param_1 != *param_2) {
    return 1;
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
