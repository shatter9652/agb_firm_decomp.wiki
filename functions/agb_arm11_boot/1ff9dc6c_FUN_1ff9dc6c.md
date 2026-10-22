# `FUN_1ff9dc6c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9dc6c` |
| Size | `0x6c` bytes |
| Kind | leaf |
| Source | [`1ff9dc6c_FUN_1ff9dc6c.c`](../../../src/agb_arm11_boot/c/1ff9dc6c_FUN_1ff9dc6c.c) |

## Signature

```c
void FUN_1ff9dc6c(int *param_1,int *param_2,uint *param_3);
```

## Callers

- `1ffa0048 FUN_1ffa0048`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ff9dc6c(int *param_1,int *param_2,uint *param_3)

{
  uint uVar1;
  int iVar2;
  
  uVar1 = param_1[4];
  if (uVar1 <= (uint)(param_1[3] - param_1[2])) {
    *param_2 = param_1[2] << 0xc;
    uVar1 = (param_1[3] & ~(param_1[4] - 1U)) - param_1[2];
    if ((uVar1 < *param_3) || (*param_3 == 0)) {
      *param_3 = uVar1;
    }
    param_1[2] = param_1[2] + *param_3;
    return;
  }
  iVar2 = param_1[1];
  if (uVar1 <= (uint)(iVar2 - *param_1)) {
    uVar1 = (*param_1 + uVar1) - 1 & ~(uVar1 - 1);
    if ((iVar2 - uVar1 < *param_3) || (*param_3 == 0)) {
      *param_3 = iVar2 - uVar1;
    }
    iVar2 = param_1[1];
    uVar1 = *param_3;
    param_1[1] = iVar2 - uVar1;
    *param_2 = (iVar2 - uVar1) * 0x1000;
    return;
  }
  *param_2 = 0;
  *param_3 = 0;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
