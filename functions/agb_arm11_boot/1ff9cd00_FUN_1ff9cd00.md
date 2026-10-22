# `FUN_1ff9cd00`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9cd00` |
| Size | `0x168` bytes |
| Kind | regular |
| Source | [`1ff9cd00_FUN_1ff9cd00.c`](../../../src/agb_arm11_boot/c/1ff9cd00_FUN_1ff9cd00.c) |

## Signature

```c
undefined4 FUN_1ff9cd00(int param_1,undefined4 param_2,uint param_3,undefined4 param_4,undefined4 param_5,undefined4 param_6,int param_7,int param_8,int param_9);
```

## Callers

- `1ff9696c FUN_1ff9696c`
- `1ff992e4 FUN_1ff992e4`

## Callees

- `1ff9db22 FUN_1ff9db22`
- `1ff9f2d0 FUN_1ff9f2d0`
- `1ff99f98 FUN_1ff99f98`
- `1ff9f4f0 FUN_1ff9f4f0`
- `1ff99fac FUN_1ff99fac`
- `1ff993bc FUN_1ff993bc`
- `1ff9e2b8 FUN_1ff9e2b8`
- `1ff9a1a0 FUN_1ff9a1a0`
- `1ff9c94c FUN_1ff9c94c`
- `1ff97b5e FUN_1ff97b5e`
- `1ffa4e38 FUN_1ffa4e38`
- `1ff9d410 FUN_1ff9d410`
- `1ff9ec28 FUN_1ff9ec28`

## Referenced data

- `1ff9ce68 undefined4`
- `1ff9ce6c undefined4`
- `1ff9ce70 undefined4`
- `1ff9ce74 undefined4`

## Decompiled body

```c
undefined4
FUN_1ff9cd00(int param_1,undefined4 param_2,uint param_3,undefined4 param_4,undefined4 param_5,
            undefined4 param_6,int param_7,int param_8,int param_9)

{
  undefined1 *puVar1;
  undefined4 uVar2;
  undefined4 *puVar3;
  int iVar4;
  int *piVar5;
  uint local_30;
  uint local_2c [2];
  int iStack_24;
  undefined4 local_20;
  uint local_1c;
  undefined4 local_18;
  
  piVar5 = (int *)(param_1 + 0x80);
  puVar1 = (undefined1 *)(param_1 + 0x7e);
  *(undefined4 *)(param_1 + 0x94) = 0;
  iStack_24 = param_1;
  local_20 = param_2;
  local_1c = param_3;
  local_18 = param_4;
  if (((param_9 != 0) && (param_9 != 1)) && (param_9 != 2)) {
    if (param_9 != 3) {
      FUN_1ff9f4f0();
      goto LAB_1ff9cd2a;
    }
    if (param_7 == -2) {
      *(undefined4 *)(param_1 + 0x90) = *(undefined4 *)(param_8 + 0x34);
      *puVar1 = *(undefined1 *)(param_8 + 0x41);
      goto LAB_1ff9cd2a;
    }
    if (param_7 == -1) {
      *(undefined4 *)(param_1 + 0x90) = 0xffffffff;
      *puVar1 = 1;
      goto LAB_1ff9cd2a;
    }
  }
  *(int *)(param_1 + 0x90) = param_7;
  FUN_1ff97b5e(puVar1,param_7,1);
LAB_1ff9cd2a:
  *(undefined4 *)(param_1 + 0x94) = 0;
  *piVar5 = 0;
  *(undefined4 *)(param_1 + 0x88) = 0;
  *(undefined1 *)(param_1 + 0x34) = 1;
  *(undefined1 *)(param_1 + 0x7c) = 0;
  *(undefined1 *)(param_1 + 0x7d) = 0;
  *(undefined1 *)(param_1 + 0x35) = 0;
  *(undefined4 *)(param_1 + 0x38) = 0;
  local_30 = local_30 & 0xffffff00;
  FUN_1ffa4e38(param_1 + 0x36,&local_30,0);
  *(undefined4 *)(param_1 + 0x8c) = local_18;
  *(undefined4 *)(param_1 + 0x6c) = param_6;
  *(undefined4 *)(param_1 + 0x3c) = param_6;
  if (param_9 == 2) {
    uVar2 = FUN_1ff9f2d0();
  }
  else {
    uVar2 = 0xffffffff;
  }
  *(undefined4 *)(param_1 + 0x40) = 0;
  *(undefined4 *)(param_1 + 0x70) = uVar2;
  local_30 = DAT_1ff9ce68;
  puVar3 = (undefined4 *)FUN_1ff9db22(local_2c,0xffffffff,0xb);
  uVar2 = *puVar3;
  *(undefined4 *)(param_1 + 0x48) = 0;
  *(undefined4 *)(param_1 + 0x74) = 0;
  *(undefined4 *)(param_1 + 0x44) = uVar2;
  *(undefined4 *)(param_1 + 0xa0) = 0;
  *(undefined4 *)(param_1 + 0xa4) = 0;
  *(undefined4 *)(param_1 + 0xa8) = 0;
  *(undefined4 *)(param_1 + 0xac) = DAT_1ff9ce6c;
  if (param_9 == 3) {
    iVar4 = FUN_1ff99fac(param_8,param_1 + 0x94);
    if (iVar4 < 0) {
      uVar2 = FUN_1ff9ec28(3,DAT_1ff9ce70);
      return uVar2;
    }
    *(undefined4 *)(param_1 + 0x98) = 0;
  }
  if (param_8 != 0) {
    FUN_1ff99f98(param_8);
    FUN_1ff9d410(param_8);
    *piVar5 = param_8;
  }
  iVar4 = *(int *)(param_1 + 0x8c) + -0xb0;
  *(int *)(param_1 + 0x88) = iVar4;
  local_2c[0] = (uint)(param_9 == 3);
  local_30 = local_1c;
  FUN_1ff993bc(iVar4,local_20,*(int *)(param_1 + 0x8c) + -200,param_5);
  iVar4 = *(int *)(param_1 + 0x8c);
  if (*piVar5 == 0) {
    *(undefined1 *)(iVar4 + -0xb7) = 0;
    *(undefined4 *)(iVar4 + -200) = 0;
    *(undefined4 *)(iVar4 + -0xc4) = 0;
    *(undefined4 *)(iVar4 + -0xc0) = 0;
    *(undefined4 *)(iVar4 + -0xbc) = 0;
  }
  else {
    FUN_1ff9e2b8((undefined4 *)(iVar4 + -200),*piVar5 + 0x48,0x10);
    *(byte *)(iVar4 + -0xb7) = (byte)*(undefined4 *)(*piVar5 + 0x68) & 1;
  }
  FUN_1ff9a1a0(iVar4 + -0xb8,0);
  uVar2 = DAT_1ff9ce74;
  *(undefined1 *)(iVar4 + -0xb6) = 0;
  FUN_1ff9c94c(uVar2,local_2c,0);
  *(uint *)(param_1 + 0x84) = local_2c[0];
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
