# `FUN_1ff9b1ec`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9b1ec` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`1ff9b1ec_FUN_1ff9b1ec.c`](../../../src/agb_arm11_boot/c/1ff9b1ec_FUN_1ff9b1ec.c) |

## Signature

```c
undefined4 FUN_1ff9b1ec(char *param_1,char *param_2);
```

## Callers

- `1ffa507c FUN_1ffa507c`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ff9b1ec(char *param_1,char *param_2)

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
