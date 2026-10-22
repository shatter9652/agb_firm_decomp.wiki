# `FUN_1ffab2ec`

| | |
|---|---|
| Module | [`agb_arm11_entry`](../../processes/agb_arm11_entry.md) |
| Address | `1ffab2ec` |
| Size | `0xaa` bytes |
| Kind | wrapper (single call) |
| Source | [`1ffab2ec_FUN_1ffab2ec.c`](../../../src/agb_arm11_entry/c/1ffab2ec_FUN_1ffab2ec.c) |

## Signature

```c
undefined4 FUN_1ffab2ec(int *param_1,int param_2);
```

## Callers

- `1ffab09e FUN_1ffab09e`

## Callees

- `1ffab074 FUN_1ffab074`

## Referenced data

- `1ffab3a4 undefined4`
- `1ffab3a8 undefined4`
- `1ffab3ac undefined4`

## Decompiled body

```c
undefined4 FUN_1ffab2ec(int *param_1,int param_2)

{
  uint uVar1;
  int iVar2;
  int iVar3;
  int iVar4;
  int iVar5;
  int iVar6;
  undefined1 auStack_2c [8];
  uint local_24;
  int local_20;
  undefined1 auStack_1c [8];
  
  iVar3 = *(int *)(DAT_1ffab3a4[-1] + 0x94);
  iVar6 = *(int *)(iVar3 + 0x40);
  iVar2 = *(int *)(*(int *)(*DAT_1ffab3a4 + 0x80) + 0x94);
  if (iVar6 == 0) {
    iVar6 = *(int *)(iVar2 + 0x40);
    iVar4 = *(int *)(iVar2 + 0x44);
    iVar2 = *(int *)(iVar2 + 0x48);
  }
  else {
    iVar4 = *(int *)(iVar3 + 0x44);
    iVar2 = *(int *)(iVar3 + 0x48);
  }
  iVar3 = param_2 + -0x5c;
  if ((iVar4 != 1) || (iVar4 = param_2, iVar5 = iVar3, iVar2 != 1)) {
    if (iVar2 == 0) {
      iVar3 = iVar4 + -0x5c;
      iVar5 = iVar3;
    }
    else {
      iVar5 = iVar4;
      if (iVar2 != 1) {
        iVar3 = iVar2;
      }
    }
  }
  iVar2 = *DAT_1ffab3a4 + 0x1c;
  iVar4 = func_0x1fefdd80(iVar2,auStack_2c,auStack_1c,iVar6);
  if (-1 < iVar4) {
    if ((local_20 == DAT_1ffab3a8) || (local_20 == DAT_1ffab3ac)) {
      uVar1 = 1;
    }
    else {
      uVar1 = 0;
    }
    if ((uVar1 & (local_24 & 7) >> 2) != 0) {
      iVar4 = FUN_1ffab074(iVar2,iVar5);
      if (iVar4 == 0) {
        return 0;
      }
      iVar2 = FUN_1ffab074(iVar2,iVar3);
      if (iVar2 == 0) {
        return 0;
      }
      *param_1 = iVar6;
      param_1[1] = iVar5;
      param_1[2] = iVar3;
      return 1;
    }
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
