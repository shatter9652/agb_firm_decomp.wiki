# `FUN_1ff9ea56`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9ea56` |
| Size | `0xa` bytes |
| Kind | leaf |
| Source | [`1ff9ea56_FUN_1ff9ea56.c`](../../../src/agb_arm11_boot/c/1ff9ea56_FUN_1ff9ea56.c) |

## Signature

```c
undefined4 FUN_1ff9ea56(int *param_1,uint param_2);
```

## Callers

- `1ffa1454 FUN_1ffa1454`
- `1ff9dd28 FUN_1ff9dd28`
- `1ff9e528 FUN_1ff9e528`
- `1ff9fe7c FUN_1ff9fe7c`
- `1ff9ded6 FUN_1ff9ded6`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ff9ea56(int *param_1,uint param_2)

{
  return *(undefined4 *)(*param_1 + (param_2 >> 0x14) * 4);
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
