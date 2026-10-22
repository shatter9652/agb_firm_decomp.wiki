# `FUN_1ffa119c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa119c` |
| Size | `0x1c` bytes |
| Kind | leaf |
| Source | [`1ffa119c_FUN_1ffa119c.c`](../../../src/agb_arm11_boot/c/1ffa119c_FUN_1ffa119c.c) |

## Signature

```c
undefined4 FUN_1ffa119c(char *param_1,char *param_2);
```

## Callers

- `1ffa5620 FUN_1ffa5620`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ffa119c(char *param_1,char *param_2)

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
