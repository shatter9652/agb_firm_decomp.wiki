# `FUN_1ffac264`

| | |
|---|---|
| Module | [`agb_arm11_entry`](../../processes/agb_arm11_entry.md) |
| Address | `1ffac264` |
| Size | `0x2f4` bytes |
| Kind | regular |
| Source | [`1ffac264_FUN_1ffac264.c`](../../../src/agb_arm11_entry/c/1ffac264_FUN_1ffac264.c) |

## Signature

```c
void FUN_1ffac264(int param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `1ffac558 FUN_1ffac558`

## Callees

- `1ffac678 FUN_1ffac678`
- `1ffac6bc FUN_1ffac6bc`
- `1ffac638 FUN_1ffac638`
- `1ffac6fc FUN_1ffac6fc`

## Referenced data

- `1ffac718 undefined4`
- `1ffac714 undefined4`
- `1ffac71c undefined4`
- `1ffac720 undefined4`
- `1ffac724 undefined4`
- `1ffac728 undefined4`
- `1ffac72c undefined4`
- `1ffac730 undefined4`
- `1ffac734 undefined4`
- `1ffac738 undefined4`
- `1ffac73c undefined4`
- `1ffac740 undefined4`
- `1ffac744 undefined4`
- `1ffac748 undefined4`
- `1ffac74c undefined4`
- `1ffac750 undefined4`
- `1ffac754 undefined4`
- `1ffac75c undefined4`
- `1ffac758 undefined4`
- `1ffac764 undefined4`
- `1ffac760 undefined4`
- `1ffac76c undefined4`
- `1ffac768 undefined4`
- `1ffac774 undefined4`
- `1ffac770 undefined4`
- `1ffac77c undefined4`
- `1ffac778 undefined4`
- `1ffac784 undefined4`
- `1ffac780 undefined4`
- `1ffac78c undefined4`
- `1ffac788 undefined4`
- ...

## Decompiled body

```c
void FUN_1ffac264(int param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4)

{
  int iVar1;
  int iVar2;
  uint uVar3;
  uint uVar4;
  uint *puVar5;
  int iVar6;
  int iVar7;
  int iVar8;
  uint uVar9;
  int iVar10;
  int iVar11;
  uint uVar12;
  
  uVar3 = DAT_1ffac718;
  iVar1 = DAT_1ffac714;
  iVar6 = DAT_1ffac714 + -0x4400;
  uVar9 = DAT_1ffac718 | (int)DAT_1ffac718 >> 0xc;
  FUN_1ffac6fc(iVar6,0x4000,param_3,param_4,param_4);
  iVar8 = iVar1 + -0x400;
  if (param_1 == 0) {
    FUN_1ffac6fc(iVar8,0x1000);
  }
  FUN_1ffac6bc(iVar6,iVar6,DAT_1ffac71c,iVar6,uVar3);
  FUN_1ffac6bc(iVar6,iVar6,0x20000000,iVar6,uVar3);
  FUN_1ffac6bc(iVar6,0xe8000000,0xe8600000,0x18000000,uVar9);
  FUN_1ffac6bc(iVar6,0xeff00000,0xf0000000,DAT_1ffac720,uVar9);
  uVar3 = 0xf0000000;
  uVar4 = 0x20000000;
  puVar5 = DAT_1ffac724;
  do {
    if (0xf7fffffe < uVar3) break;
    uVar12 = uVar4 & 0xff000000;
    uVar3 = uVar3 + 0x100000;
    uVar4 = uVar4 + 0x100000;
    *puVar5 = uVar12 | uVar9 + 0x40000;
    puVar5 = puVar5 + 1;
  } while (uVar3 != 0);
  FUN_1ffac678(iVar6,0xff400000,0xff500000,iVar8,0);
  FUN_1ffac678(iVar6,0xfff00000,0,iVar1,0);
  iVar2 = DAT_1ffac728;
  iVar11 = DAT_1ffac728 + -1;
  iVar10 = DAT_1ffac728 + 0x1ff;
  iVar7 = DAT_1ffac728 + -0x100;
  FUN_1ffac638(iVar1,0xfff00000,0xfff02000,DAT_1ffac72c,DAT_1ffac728);
  FUN_1ffac638(iVar1,&LAB_fff40000,DAT_1ffac734,DAT_1ffac730,iVar11);
  FUN_1ffac638(iVar1,0xfffe5000,0xfffe9000,iVar6,iVar2);
  uVar3 = DAT_1ffac738;
  FUN_1ffac638(iVar1,DAT_1ffac73c + -0x1000,DAT_1ffac73c,DAT_1ffac738,iVar2);
  iVar11 = uVar3 - 0x1000;
  FUN_1ffac638(iVar1,DAT_1ffac740 + -0x1000,DAT_1ffac740,iVar11,iVar2);
  FUN_1ffac638(iVar1,DAT_1ffac744 + -0x4000,DAT_1ffac744,iVar6,iVar2);
  FUN_1ffac638(iVar1,DAT_1ffac748 + -0x1000,DAT_1ffac748,uVar3,iVar2);
  FUN_1ffac638(iVar1,DAT_1ffac74c + -0x1000,DAT_1ffac74c,iVar11,iVar2);
  uVar3 = uVar3 | iVar11 * 0x10;
  FUN_1ffac638(iVar1,uVar3 - 0x1000,uVar3,DAT_1ffac750,iVar7);
  FUN_1ffac638(iVar1,DAT_1ffac754 + -0x1000,DAT_1ffac754,0x10400000,iVar7);
  FUN_1ffac638(iVar1,DAT_1ffac75c + -0x1000,DAT_1ffac75c,DAT_1ffac758,iVar7);
  FUN_1ffac638(iVar1,DAT_1ffac764 + -0x1000,DAT_1ffac764,DAT_1ffac760,iVar7);
  FUN_1ffac638(iVar1,DAT_1ffac76c + -0x1000,DAT_1ffac76c,DAT_1ffac768,iVar7);
  FUN_1ffac638(iVar1,DAT_1ffac774 + -0x1000,DAT_1ffac774,DAT_1ffac770,iVar7);
  FUN_1ffac638(iVar1,DAT_1ffac77c + -0x1000,DAT_1ffac77c,DAT_1ffac778,iVar7);
  FUN_1ffac638(iVar1,DAT_1ffac784 + -0x1000,DAT_1ffac784,DAT_1ffac780,iVar7);
  iVar6 = DAT_1ffac78c;
  FUN_1ffac638(iVar1,DAT_1ffac78c + -0x2000,DAT_1ffac78c,DAT_1ffac788,iVar7);
  FUN_1ffac638(iVar1,iVar6,iVar6 + 0x1000,PTR_thunk_FUN_1ffab058_1ffac790,iVar10);
  FUN_1ffac638(iVar1,(iVar6 >> 2) + -0x1000,iVar6 >> 2,iVar8,iVar2);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
