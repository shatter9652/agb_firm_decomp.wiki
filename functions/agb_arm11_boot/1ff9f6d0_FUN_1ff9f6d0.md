# `FUN_1ff9f6d0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9f6d0` |
| Size | `0x24` bytes |
| Kind | leaf |
| Source | [`1ff9f6d0_FUN_1ff9f6d0.c`](../../../src/agb_arm11_boot/c/1ff9f6d0_FUN_1ff9f6d0.c) |

## Signature

```c
int * FUN_1ff9f6d0(int *param_1,int *param_2,int *param_3);
```

## Callers

- `1ffa3944 FUN_1ffa3944`
- `1ffa3916 FUN_1ffa3916`
- `1ff9f000 FUN_1ff9f000`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
int * FUN_1ff9f6d0(int *param_1,int *param_2,int *param_3)

{
  int iVar1;
  int iVar2;
  int iVar3;
  
  iVar2 = *param_2;
  iVar3 = iVar2 + param_3[2];
  if (iVar2 + param_3[2] <= param_2[2]) {
    iVar3 = param_2[2];
  }
  iVar1 = iVar2 + param_3[1];
  if (param_2[1] <= iVar2 + param_3[1]) {
    iVar1 = param_2[1];
  }
  *param_1 = iVar2 + *param_3;
  param_1[1] = iVar1;
  param_1[2] = iVar3;
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
