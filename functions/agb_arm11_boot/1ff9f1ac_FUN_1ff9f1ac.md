# `FUN_1ff9f1ac`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9f1ac` |
| Size | `0x46` bytes |
| Kind | regular |
| Source | [`1ff9f1ac_FUN_1ff9f1ac.c`](../../../src/agb_arm11_boot/c/1ff9f1ac_FUN_1ff9f1ac.c) |

## Signature

```c
void FUN_1ff9f1ac(int param_1,int *param_2);
```

## Callers

- `1ff9f1f8 FUN_1ff9f1f8`
- `1ff9b8ec FUN_1ff9b8ec`

## Callees

- `1ff9f55c FUN_1ff9f55c`
- `1ff9e7b4 FUN_1ff9e7b4`
- `1ff9f5c4 FUN_1ff9f5c4`

## Referenced data

- `1ff9f1f4 undefined4`

## Decompiled body

```c
void FUN_1ff9f1ac(int param_1,int *param_2)

{
  FUN_1ff9f55c(DAT_1ff9f1f4);
  if (param_2 != (int *)0x0) {
    param_2 = param_2 + 5;
  }
  if ((int *)*param_2 == param_2) {
    *(undefined4 *)(param_1 + 0x5c) = 0;
  }
  else {
    if (*(int **)(param_1 + 0x5c) == param_2) {
      *(int *)(param_1 + 0x5c) = (*(int **)(param_1 + 0x5c))[1];
    }
    *(int *)param_2[1] = *param_2;
    *(int *)(*param_2 + 4) = param_2[1];
  }
  param_2[1] = 0;
  *param_2 = 0;
  FUN_1ff9e7b4(param_1);
  FUN_1ff9f5c4(DAT_1ff9f1f4);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
