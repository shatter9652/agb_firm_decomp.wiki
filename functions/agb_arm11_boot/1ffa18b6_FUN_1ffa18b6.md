# `FUN_1ffa18b6`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa18b6` |
| Size | `0xc` bytes |
| Kind | leaf |
| Source | [`1ffa18b6_FUN_1ffa18b6.c`](../../../src/agb_arm11_boot/c/1ffa18b6_FUN_1ffa18b6.c) |

## Signature

```c
undefined4 FUN_1ffa18b6(int *param_1,int *param_2);
```

## Callers

- `1ffa5704 FUN_1ffa5704`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ffa18b6(int *param_1,int *param_2)

{
  *param_2 = *param_2 - *param_1;
  return 1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
