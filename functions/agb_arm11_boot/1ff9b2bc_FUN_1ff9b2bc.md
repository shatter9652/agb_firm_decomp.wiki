# `FUN_1ff9b2bc`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9b2bc` |
| Size | `0xcc` bytes |
| Kind | regular |
| Source | [`1ff9b2bc_FUN_1ff9b2bc.c`](../../../src/agb_arm11_boot/c/1ff9b2bc_FUN_1ff9b2bc.c) |

## Signature

```c
undefined4 FUN_1ff9b2bc(undefined4 *param_1,byte *param_2,int param_3,int param_4);
```

## Callers

- `1ff9a434 FUN_1ff9a434`

## Callees

- `1ff9fc0c FUN_1ff9fc0c`
- `1ff9f3ca FUN_1ff9f3ca`
- `1ff9f95c FUN_1ff9f95c`

## Referenced data

- `1ff9b388 undefined4`

## Decompiled body

```c
undefined4 FUN_1ff9b2bc(undefined4 *param_1,byte *param_2,int param_3,int param_4)

{
  byte bVar1;
  short sVar2;
  undefined4 uVar3;
  int iVar4;
  int iVar5;
  int iVar6;
  undefined8 uVar7;
  
  if ((param_4 != 0) && (0xe < *param_2)) {
LAB_1ff9b2e4:
    uVar3 = FUN_1ff9f3ca();
    return uVar3;
  }
  bVar1 = param_2[1];
  if (bVar1 == 4) {
    uVar3 = 4;
    iVar6 = 4;
  }
  else {
    if (bVar1 == 8) {
      uVar3 = 8;
    }
    else if (bVar1 == 0xc) {
      uVar3 = 4;
    }
    else {
      if (bVar1 != 0xf) goto LAB_1ff9b2e4;
      uVar3 = 1;
    }
    iVar6 = 8;
  }
  iVar5 = (int)*(short *)(param_2 + 2);
  if (iVar5 != 0) {
    iVar4 = DAT_1ff9b388;
    if (iVar5 < 0) goto LAB_1ff9b37a;
    uVar7 = FUN_1ff9f95c(iVar5,uVar3);
    iVar4 = (int)uVar7;
    if ((int)((ulonglong)uVar7 >> 0x20) != 0) goto LAB_1ff9b37a;
  }
  iVar4 = param_3;
  if (((param_3 == 0) || (param_3 <= iVar6)) && (iVar6 = (int)*(short *)(param_2 + 4), -1 < iVar6))
  {
    uVar7 = FUN_1ff9f95c(iVar6,uVar3);
    iVar4 = (int)uVar7;
    if (((int)((ulonglong)uVar7 >> 0x20) == 0) &&
       ((iVar4 = (char)*param_2 + 1, iVar4 == 0 || (iVar6 != 0)))) {
      if ((iVar5 != 0) && (iVar6 != 0)) {
        uVar7 = FUN_1ff9f95c(iVar6,iVar5);
        iVar4 = (int)uVar7;
        if ((int)((ulonglong)uVar7 >> 0x20) != 0) goto LAB_1ff9b37a;
      }
      sVar2 = *(short *)(param_2 + 8);
      if (*(short *)(param_2 + 6) != iVar5) {
        uVar7 = FUN_1ff9f95c(*(short *)(param_2 + 6) - iVar5,uVar3);
        iVar4 = (int)uVar7;
        if ((int)((ulonglong)uVar7 >> 0x20) != 0) goto LAB_1ff9b37a;
      }
      if (sVar2 != iVar6) {
        uVar7 = FUN_1ff9f95c(sVar2 - iVar6,uVar3);
        iVar4 = (int)uVar7;
        if ((int)((ulonglong)uVar7 >> 0x20) != 0) goto LAB_1ff9b37a;
      }
      *param_1 = uVar3;
      return 0;
    }
  }
LAB_1ff9b37a:
  uVar3 = FUN_1ff9fc0c(iVar4);
  return uVar3;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
