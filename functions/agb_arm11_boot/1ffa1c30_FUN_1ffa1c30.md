# `FUN_1ffa1c30`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa1c30` |
| Size | `0x1e` bytes |
| Kind | wrapper (single call) |
| Source | [`1ffa1c30_FUN_1ffa1c30.c`](../../../src/agb_arm11_boot/c/1ffa1c30_FUN_1ffa1c30.c) |

## Signature

```c
int FUN_1ffa1c30(undefined4 param_1,int *param_2,int *param_3);
```

## Callers

- `1ff9f468 FUN_1ff9f468`
- `1ffa1b98 FUN_1ffa1b98`

## Callees

- `1ffa1c4e FUN_1ffa1c4e`

## Decompiled body

```c
int FUN_1ffa1c30(undefined4 param_1,int *param_2,int *param_3)

{
  int iVar1;
  
  param_2 = (int *)*param_2;
  iVar1 = *param_3;
  while (param_2 != (int *)iVar1) {
    param_2 = (int *)*param_2;
    FUN_1ffa1c4e(param_1);
  }
  return *param_3;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
