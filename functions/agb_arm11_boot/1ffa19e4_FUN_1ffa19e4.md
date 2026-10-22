# `FUN_1ffa19e4`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa19e4` |
| Size | `0x1a` bytes |
| Kind | leaf |
| Source | [`1ffa19e4_FUN_1ffa19e4.c`](../../../src/agb_arm11_boot/c/1ffa19e4_FUN_1ffa19e4.c) |

## Signature

```c
undefined4 FUN_1ffa19e4(int *param_1,int *param_2);
```

## Callers

- `1ffa1812 FUN_1ffa1812`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ffa19e4(int *param_1,int *param_2)

{
  if (((param_1 != (int *)0x0) && (param_2 != (int *)0x0)) &&
     (param_1 + *param_1 * 0x400 == param_2)) {
    return 1;
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
