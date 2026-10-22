# `FUN_0032eafc`

| | |
|---|---|
| Module | [`AgbBg`](../../processes/AgbBg.md) |
| Address | `0032eafc` |
| Size | `0xae` bytes |
| Kind | wrapper (single call) |
| Source | [`0032eafc_FUN_0032eafc.c`](../../../src/AgbBg/c/0032eafc_FUN_0032eafc.c) |

## Signature

```c
void FUN_0032eafc(int *param_1,int *param_2,int *param_3,int param_4);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `0032f844 FUN_0032f844`

## Referenced data

- `0032ebb4 undefined4`
- `0032ebac undefined4`
- `0032ebb0 undefined4`

## Decompiled body

```c
void FUN_0032eafc(int *param_1,int *param_2,int *param_3,int param_4)

{
  undefined4 uVar1;
  undefined4 uVar2;
  int iVar3;
  int iVar4;
  int iVar5;
  int iVar6;
  int iVar7;
  longlong lVar8;
  undefined8 uVar9;
  undefined8 uVar10;
  undefined8 uVar11;
  
  iVar3 = DAT_0032ebb4;
  uVar2 = DAT_0032ebb0;
  uVar1 = DAT_0032ebac;
  lVar8 = FUN_0032f844(param_4 + -0x3c,DAT_0032ebb4);
  if (lVar8 < 0) {
    lVar8 = CONCAT44((int)((ulonglong)lVar8 >> 0x20) + iVar3,(int)lVar8 + -1);
  }
  uVar9 = FUN_0032f844((int)((ulonglong)lVar8 >> 0x20),uVar1);
  uVar10 = FUN_0032f844((int)((ulonglong)uVar9 >> 0x20),uVar2);
  uVar11 = FUN_0032f844((int)((ulonglong)uVar10 >> 0x20),0x16d);
  iVar6 = (int)((ulonglong)uVar11 >> 0x20);
  iVar3 = (int)lVar8 * 400 + (int)uVar9 * 100 + (int)uVar10 * 4 + (int)uVar11;
  iVar7 = iVar3 + 2000;
  iVar4 = FUN_0032f844(iVar6 * 5 + 2,0x99);
  iVar5 = FUN_0032f844(iVar4 * 0x99 + 2,5);
  iVar5 = (iVar6 - iVar5) + 1;
  if (((int)uVar11 == 4) || ((int)uVar9 == 4)) {
    iVar4 = 0xb;
    iVar5 = 0x1d;
    iVar7 = iVar3 + 1999;
  }
  else if (iVar4 < 10) {
    iVar4 = iVar4 + 3;
    goto LAB_0032eb8e;
  }
  iVar4 = iVar4 + -9;
  iVar7 = iVar7 + 1;
LAB_0032eb8e:
  if (param_1 != (int *)0x0) {
    *param_1 = iVar7;
  }
  if (param_2 != (int *)0x0) {
    *param_2 = iVar4;
  }
  if (param_3 != (int *)0x0) {
    *param_3 = iVar5;
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
