# `FUN_1ffa0a54`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa0a54` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`1ffa0a54_FUN_1ffa0a54.c`](../../../src/agb_arm11_boot/c/1ffa0a54_FUN_1ffa0a54.c) |

## Signature

```c
undefined4 FUN_1ffa0a54(int *param_1,int *param_2);
```

## Callers

- `1ffa5378 FUN_1ffa5378`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ffa0a54(int *param_1,int *param_2)

{
  param_1[2] = *param_2;
  if (*param_2 == *param_1) {
    *param_2 = param_1[1];
    return 1;
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
