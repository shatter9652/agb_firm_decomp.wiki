# `FUN_1ffa1bac`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa1bac` |
| Size | `0x28` bytes |
| Kind | wrapper (single call) |
| Source | [`1ffa1bac_FUN_1ffa1bac.c`](../../../src/agb_arm11_boot/c/1ffa1bac_FUN_1ffa1bac.c) |

## Signature

```c
int * FUN_1ffa1bac(undefined4 param_1,int *param_2,int *param_3);
```

## Callers

- `1ffa1812 FUN_1ffa1812`

## Callees

- `1ff9ec3c FUN_1ff9ec3c`

## Decompiled body

```c
int * FUN_1ffa1bac(undefined4 param_1,int *param_2,int *param_3)

{
  param_2[1] = param_3[1];
  *param_2 = *param_2 + *param_3;
  if (param_3[1] == 0) {
    FUN_1ff9ec3c(param_1,param_2);
  }
  else {
    *(int **)(param_3[1] + 8) = param_2;
  }
  return param_2;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
