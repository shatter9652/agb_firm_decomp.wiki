# `FUN_1ffa22ca`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa22ca` |
| Size | `0x1ea` bytes |
| Kind | regular |
| Source | [`1ffa22ca_FUN_1ffa22ca.c`](../../../src/agb_arm11_boot/c/1ffa22ca_FUN_1ffa22ca.c) |

## Signature

```c
void FUN_1ffa22ca(int param_1,int param_2);
```

## Callers

- `1ffa24b4 FUN_1ffa24b4`

## Callees

- `1ff9ed62 FUN_1ff9ed62`
- `1ff9f95c FUN_1ff9f95c`

## Decompiled body

```c
void FUN_1ffa22ca(int param_1,int param_2)

{
  int iVar1;
  int iVar2;
  int extraout_r1;
  int iVar3;
  int iVar4;
  int iVar5;
  int iVar6;
  int iVar7;
  int iVar8;
  int iVar9;
  int iVar10;
  int iVar11;
  int iVar12;
  int iVar13;
  int iVar14;
  int iVar15;
  
  iVar11 = *(int *)(param_1 + 0x430);
  if (param_2 == 0) {
    iVar3 = 0;
  }
  else {
    FUN_1ff9f95c(*(undefined4 *)(param_2 + 0x1c),iVar11);
    iVar3 = extraout_r1;
  }
  iVar11 = iVar11 - iVar3;
  iVar1 = param_1 + 0x150;
  iVar4 = param_1 + 0x3f0;
  iVar5 = param_1 + 0x40;
  iVar2 = param_1 + 0x3b0;
  iVar6 = param_1 + 0x330;
  iVar7 = param_1 + 0x110;
  iVar8 = param_1 + 0xd0;
  iVar9 = param_1 + 0x230;
  iVar10 = param_1 + 0x90;
  iVar12 = param_1 + 0x370;
  iVar13 = param_1 + 0x2b0;
  iVar14 = param_1 + 0x2f0;
  iVar15 = param_1 + 0x270;
  if ((iVar3 == 0) || ((iVar11 <= *(int *)(param_2 + 0xc) && (iVar11 <= *(int *)(param_2 + 0x18)))))
  {
    FUN_1ff9ed62(iVar10,0,iVar5);
    FUN_1ff9ed62(iVar9,param_1 + 400,iVar5,0);
    FUN_1ff9ed62(iVar15,0,iVar5,param_1 + 0x1e0);
    FUN_1ff9ed62(iVar8,0,iVar10);
    FUN_1ff9ed62(iVar13,iVar9,iVar10,0);
    FUN_1ff9ed62(iVar14,0,iVar10,iVar15);
    FUN_1ff9ed62(iVar7,0,iVar8);
    FUN_1ff9ed62(iVar6,iVar13,iVar8,0);
    FUN_1ff9ed62(iVar12,0,iVar8,iVar14);
    FUN_1ff9ed62(iVar1,0,iVar7);
    FUN_1ff9ed62(iVar2,iVar6,iVar7,0);
    FUN_1ff9ed62(iVar4,0,iVar7,iVar12);
  }
  else {
    FUN_1ff9ed62(iVar10,0,0);
    FUN_1ff9ed62(iVar9,param_1 + 400,iVar5,param_1 + 0x1e0);
    FUN_1ff9ed62(iVar15,0,0);
    FUN_1ff9ed62(iVar8,0,0);
    FUN_1ff9ed62(iVar13,iVar9,iVar10,iVar15);
    FUN_1ff9ed62(iVar14,0,0);
    FUN_1ff9ed62(iVar7,0,0);
    FUN_1ff9ed62(iVar6,iVar13,iVar8,iVar14);
    FUN_1ff9ed62(iVar12,0,0);
    FUN_1ff9ed62(iVar1,0,0);
    FUN_1ff9ed62(iVar2,iVar6,iVar7,iVar12);
    FUN_1ff9ed62(iVar4,0,0);
    iVar4 = 0;
    iVar1 = 0;
  }
  FUN_1ff9ed62(param_1,iVar2,iVar1,iVar4);
  *(undefined4 *)(param_1 + 0x10) = *(undefined4 *)(*(int *)(param_1 + 4) + 0x10);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
