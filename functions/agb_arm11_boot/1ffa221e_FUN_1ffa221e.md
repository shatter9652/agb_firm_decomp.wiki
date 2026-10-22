# `FUN_1ffa221e`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa221e` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`1ffa221e_FUN_1ffa221e.c`](../../../src/agb_arm11_boot/c/1ffa221e_FUN_1ffa221e.c) |

## Signature

```c
undefined4 FUN_1ffa221e(uint *param_1,uint param_2);
```

## Callers

- `1ffa3408 FUN_1ffa3408`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ffa221e(uint *param_1,uint param_2)

{
  if ((*param_1 <= param_2) && (param_2 < *param_1 + 0x1000)) {
    return 1;
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
