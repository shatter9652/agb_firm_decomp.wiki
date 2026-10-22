# `FUN_1ff9be2c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9be2c` |
| Size | `0x1d0` bytes |
| Kind | regular |
| Source | [`1ff9be2c_FUN_1ff9be2c.c`](../../../src/agb_arm11_boot/c/1ff9be2c_FUN_1ff9be2c.c) |

## Signature

```c
int FUN_1ff9be2c(int param_1,int param_2,int param_3,uint param_4);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `1ff9db22 FUN_1ff9db22`
- `1ff9f55c FUN_1ff9f55c`
- `1ffa07fc FUN_1ffa07fc`
- `1ff9f4f0 FUN_1ff9f4f0`
- `1ffa0790 FUN_1ffa0790`
- `1ffa0690 FUN_1ffa0690`
- `1ffa07c4 FUN_1ffa07c4`
- `1ffa0700 FUN_1ffa0700`
- `1ff9d8a8 FUN_1ff9d8a8`
- `1ffa51a4 FUN_1ffa51a4`
- `1ff9e18c FUN_1ff9e18c`
- `1ffa51b4 FUN_1ffa51b4`
- `1ffa51ac FUN_1ffa51ac`
- `1ff9f5c4 FUN_1ff9f5c4`

## Referenced data

- `1ff9bffc undefined4`
- `1ff9c000 undefined4`
- `1ff9c004 undefined4`

## Decompiled body

```c
int FUN_1ff9be2c(int param_1,int param_2,int param_3,uint param_4)

{
  int *piVar1;
  int iVar2;
  undefined4 uVar3;
  uint uVar4;
  int *piVar5;
  undefined4 uVar6;
  undefined1 auStack_3c [8];
  int local_34;
  int local_30;
  int iStack_24;
  int local_20;
  int iStack_1c;
  uint uStack_18;
  
  local_30 = param_1 + 0x74;
  iStack_24 = param_1;
  local_20 = param_2;
  iStack_1c = param_3;
  uStack_18 = param_4;
  FUN_1ff9f55c();
  piVar5 = DAT_1ff9bffc;
  while (piVar1 = DAT_1ff9bffc, (int)((uint)*(byte *)(*piVar5 + 0x34) << 0x18) < 0) {
    FUN_1ff9f5c4(local_30);
    FUN_1ff9f55c(local_30);
  }
  if (*(char *)(param_1 + 0x1e) != '\0') {
    FUN_1ff9f4f0();
    return 0;
  }
  uVar6 = 2;
  FUN_1ff9d8a8(param_1,*DAT_1ff9bffc);
  iVar2 = *piVar1;
  *(int *)(param_1 + 0x50) = iVar2;
  *(undefined1 *)(param_1 + 0x1e) = 1;
  *(int *)(param_1 + 0x20) = local_20;
  local_34 = local_20;
  if (local_20 == 2) {
    *(int *)(*(int *)(iVar2 + 0x38) + 0xc) = param_3;
    goto LAB_1ff9bf9c;
  }
  if (local_20 < 3) {
    if (local_20 == 0) {
      *(undefined1 *)(param_1 + 0x1c) = 1;
      *(undefined1 *)(*(int *)(iVar2 + 0x38) + 7) = 1;
    }
    else if (local_20 == 1) {
      *(undefined1 *)(*(int *)(iVar2 + 0x38) + 7) = 1;
    }
    goto LAB_1ff9bf9c;
  }
  if (local_20 != 4) {
    if (local_20 == 0xb) {
      *(int *)(param_1 + 0x98) = param_3;
      *(byte *)(param_1 + 0x1d) = (byte)(param_4 >> 0x1f);
      *(uint *)(param_1 + 0x9c) = param_4 & 0x7fffffff;
    }
    goto LAB_1ff9bf9c;
  }
  if ((-1 < *(int *)(param_1 + 0x2c) << 0x1e) && (param_3 != 5)) {
    FUN_1ff9f55c(DAT_1ff9c000);
    *(undefined1 *)(param_1 + 0x1e) = 0;
    FUN_1ff9e18c(param_1);
    FUN_1ff9f5c4(local_30);
    FUN_1ff9f5c4(DAT_1ff9c000);
    return 0;
  }
  uVar3 = FUN_1ffa51ac();
  *(undefined4 *)(*(int *)(*(int *)(param_1 + 0x50) + 0x38) + 0x14) = uVar3;
  if (*(ushort *)(param_1 + 0x90) < 2) {
    *(ushort *)(param_1 + 0x90) = *(ushort *)(param_1 + 0x90) + 1;
  }
  if (param_3 == 1) {
    uVar4 = FUN_1ffa51b4();
    if ((uVar4 & DAT_1ff9c004) == 2) {
      uVar4 = 1;
LAB_1ff9bf50:
      *(uint *)(param_1 + 0x30) = uVar4;
    }
LAB_1ff9bf24:
    *(uint *)(param_1 + 0x88) = param_4;
  }
  else {
    if (param_3 == 2) {
      uVar4 = FUN_1ffa51a4();
      uVar4 = uVar4 & DAT_1ff9c004;
      if (uVar4 == 1) {
        param_3 = 3;
      }
      else if (uVar4 == 2) goto LAB_1ff9bf50;
      goto LAB_1ff9bf24;
    }
    if (param_3 == 5) {
      uVar4 = 0;
      goto LAB_1ff9bf50;
    }
    if (param_3 != 8) goto LAB_1ff9bf24;
    *(undefined4 *)(param_1 + 0x88) = 0;
    *(short *)(param_1 + 0x92) = (short)param_4;
  }
  FUN_1ffa07fc(param_1,param_3);
  if ((-1 < *(int *)(param_1 + 0x2c) << 0x1e) && (param_3 == 5)) {
    FUN_1ff9f55c(DAT_1ff9c000);
    *(undefined1 *)(param_1 + 0x1e) = 0;
    *(undefined1 *)(param_1 + 0x81) = 0;
    *(undefined4 *)(param_1 + 0x88) = 0;
    *(undefined4 *)(*(int *)(*(int *)(param_1 + 0x50) + 0x38) + 0x14) = 0;
    *(undefined1 *)(param_1 + 0x80) = 0;
    FUN_1ff9e18c(param_1);
    FUN_1ff9f5c4(local_30);
    FUN_1ff9f5c4(DAT_1ff9c000);
    return 0;
  }
  if (*(int *)(param_1 + 0x88) == 0) {
    FUN_1ffa07c4(param_1,*(undefined4 *)(param_1 + 0x50));
  }
LAB_1ff9bf9c:
  FUN_1ffa0790(param_1,local_20);
  iVar2 = FUN_1ffa0690(param_1,*(undefined4 *)(param_1 + 0x50),uVar6);
  if (-1 < iVar2) {
    if (local_34 == 1) {
      *(undefined1 *)(*(int *)(*DAT_1ff9bffc + 0x38) + 8) = 1;
    }
    else if (local_34 == 2) {
      FUN_1ffa0700(param_1,*DAT_1ff9bffc);
    }
    else if ((local_34 == 4) &&
            (*(undefined1 *)(param_1 + 0x80) = 0, (*(uint *)(param_1 + 0x2c) & 1) != 0)) {
      piVar5 = (int *)FUN_1ff9db22(auStack_3c,1,0xb,1,DAT_1ff9c004 - 0x16);
      iVar2 = *piVar5;
    }
  }
  return iVar2;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
