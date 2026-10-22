# `FUN_1ff9e80c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9e80c` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`1ff9e80c_FUN_1ff9e80c.c`](../../../src/agb_arm11_boot/c/1ff9e80c_FUN_1ff9e80c.c) |

## Signature

```c
undefined4 FUN_1ff9e80c(uint *param_1,uint param_2);
```

## Callers

- `1ffa03cc FUN_1ffa03cc`
- `1ffa10fe FUN_1ffa10fe`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ff9e80c(uint *param_1,uint param_2)

{
  if ((*param_1 <= param_2) && (param_2 <= *param_1 + param_1[1] * 0x1000 + -1)) {
    return 1;
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
