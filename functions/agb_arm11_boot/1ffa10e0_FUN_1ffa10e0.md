# `FUN_1ffa10e0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa10e0` |
| Size | `0x1e` bytes |
| Kind | leaf |
| Source | [`1ffa10e0_FUN_1ffa10e0.c`](../../../src/agb_arm11_boot/c/1ffa10e0_FUN_1ffa10e0.c) |

## Signature

```c
undefined4 FUN_1ffa10e0(uint *param_1,uint param_2,int param_3);
```

## Callers

- `1ffa03cc FUN_1ffa03cc`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ffa10e0(uint *param_1,uint param_2,int param_3)

{
  if ((param_2 <= *param_1) &&
     (*param_1 + param_1[1] * 0x1000 + -1 <= (param_3 * 0x1000 + param_2) - 1)) {
    return 1;
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
