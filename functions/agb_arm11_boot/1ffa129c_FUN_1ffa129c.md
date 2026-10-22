# `FUN_1ffa129c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa129c` |
| Size | `0x12` bytes |
| Kind | leaf |
| Source | [`1ffa129c_FUN_1ffa129c.c`](../../../src/agb_arm11_boot/c/1ffa129c_FUN_1ffa129c.c) |

## Signature

```c
undefined4 FUN_1ffa129c(undefined4 param_1,int *param_2);
```

## Callers

- `1ffa56b8 FUN_1ffa56b8`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ffa129c(undefined4 param_1,int *param_2)

{
  if (*param_2 != 1) {
    *param_2 = *param_2 + -1;
    return 1;
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
