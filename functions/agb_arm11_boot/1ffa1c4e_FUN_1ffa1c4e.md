# `FUN_1ffa1c4e`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa1c4e` |
| Size | `0x1a` bytes |
| Kind | leaf |
| Source | [`1ffa1c4e_FUN_1ffa1c4e.c`](../../../src/agb_arm11_boot/c/1ffa1c4e_FUN_1ffa1c4e.c) |

## Signature

```c
void FUN_1ffa1c4e(int *param_1,int *param_2);
```

## Callers

- `1ffa1c30 FUN_1ffa1c30`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ffa1c4e(int *param_1,int *param_2)

{
  int iVar1;
  int *piVar2;
  
  iVar1 = *param_2;
  piVar2 = (int *)param_2[1];
  *(int **)(iVar1 + 4) = piVar2;
  *piVar2 = iVar1;
  *param_1 = *param_1 + -1;
  *param_2 = 0;
  param_2[1] = 0;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
