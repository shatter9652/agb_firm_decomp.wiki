# `FUN_1ff9fe7c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9fe7c` |
| Size | `0x1ca` bytes |
| Kind | regular |
| Source | [`1ff9fe7c_FUN_1ff9fe7c.c`](../../../src/agb_arm11_boot/c/1ff9fe7c_FUN_1ff9fe7c.c) |

## Signature

```c
undefined4 FUN_1ff9fe7c(int param_1,uint param_2,uint param_3,uint *param_4);
```

## Callers

- `1ff9b920 FUN_1ff9b920`

## Callees

- `1ff9eaee FUN_1ff9eaee`
- `1ff9e528 FUN_1ff9e528`
- `1ff9eaa4 FUN_1ff9eaa4`
- `1ff9ea56 FUN_1ff9ea56`
- `1ff9ea60 FUN_1ff9ea60`
- `1ff9f4f0 FUN_1ff9f4f0`
- `1ff9e670 FUN_1ff9e670`
- `1ff9e60c FUN_1ff9e60c`
- `1ff9dd28 FUN_1ff9dd28`
- `1ff9eacc FUN_1ff9eacc`
- `1ff9eb06 FUN_1ff9eb06`
- `1ff9ea32 FUN_1ff9ea32`
- `1ff9ea90 FUN_1ff9ea90`

## Decompiled body

```c
undefined4 FUN_1ff9fe7c(int param_1,uint param_2,uint param_3,uint *param_4)

{
  uint uVar1;
  int iVar2;
  int iVar3;
  uint local_40;
  uint local_3c;
  int local_38;
  uint local_34;
  undefined1 auStack_30 [12];
  int local_24;
  uint uStack_20;
  uint uStack_1c;
  uint *local_18;
  
  local_38 = param_1 + 0x38;
  local_24 = param_1;
  uStack_20 = param_2;
  uStack_1c = param_3;
  local_18 = param_4;
  FUN_1ff9e60c(local_38,&local_40,auStack_30,param_2);
  if ((local_40 & local_3c - 1) != 0) {
    FUN_1ff9e528(local_24,param_2,-local_40 & local_40);
    FUN_1ff9e60c(local_38,&local_40,auStack_30,param_2);
  }
LAB_1ffa0018:
  if (param_3 == 0) {
    return 0;
  }
  if (local_40 == 0) {
    FUN_1ff9f4f0();
  }
  if (param_3 * 0x1000 < local_3c) {
    FUN_1ff9e528(local_24,param_2);
    FUN_1ff9e60c(local_38,&local_40,auStack_30,param_2);
  }
  if ((local_3c == 0x1000) || (local_3c == 0x10000)) {
    local_34 = param_2;
    uVar1 = FUN_1ff9ea56(local_38,param_2);
    iVar2 = (uVar1 & 0xfffffc00) + 0xd0000000;
    do {
      if (local_3c == 0x10000) {
        uVar1 = FUN_1ff9ea32();
      }
      else {
        uVar1 = *local_18 | 2;
      }
      FUN_1ff9ea60(param_2,iVar2,local_40 | uVar1,local_3c >> 0xc);
      iVar3 = FUN_1ff9dd28(local_24,param_2);
      if (iVar3 < 0) {
        param_2 = local_3c + param_2;
        uVar1 = local_3c >> 0xc;
LAB_1ff9ffdc:
        param_3 = param_3 - uVar1;
      }
      else {
        FUN_1ff9e60c(local_38,&local_40,auStack_30,param_2);
        uVar1 = local_3c - (local_40 & local_3c - 1);
        param_2 = param_2 + uVar1;
        uVar1 = uVar1 >> 0xc;
        if (uVar1 < param_3) goto LAB_1ff9ffdc;
        param_3 = 0;
      }
      if (((param_2 & 0xfffff) == 0) || (param_3 == 0)) goto LAB_1ffa0000;
      FUN_1ff9e670(local_38,&local_40,auStack_30);
      if (local_40 == 0) {
        FUN_1ff9f4f0();
      }
      if (param_3 * 0x1000 < local_3c) {
        FUN_1ff9e528(local_24,param_2);
        FUN_1ff9e60c(local_38,&local_40,auStack_30,param_2);
      }
    } while( true );
  }
  if ((local_3c == 0x100000) || (local_3c == 0x1000000)) {
    if (local_3c == 0x1000000) {
      uVar1 = FUN_1ff9eaa4();
    }
    else {
      uVar1 = FUN_1ff9eacc(local_18);
    }
    FUN_1ff9eaee(local_38,param_2,local_40 | uVar1,local_3c >> 0x14);
    FUN_1ff9eb06(local_38,param_2,local_3c >> 0x14);
    iVar2 = FUN_1ff9dd28(local_24,param_2);
    if (iVar2 < 0) {
      param_2 = local_3c + param_2;
      uVar1 = local_3c >> 0xc;
    }
    else {
      FUN_1ff9e60c(local_38,&local_40,auStack_30,param_2);
      uVar1 = local_3c - (local_40 & local_3c - 1);
      param_2 = param_2 + uVar1;
      uVar1 = uVar1 >> 0xc;
      if (param_3 <= uVar1) {
        param_3 = 0;
        goto LAB_1ffa000e;
      }
    }
    param_3 = param_3 - uVar1;
  }
  goto LAB_1ffa000e;
LAB_1ffa0000:
  FUN_1ff9ea90(local_34,param_2 - local_34 >> 0xc,iVar2);
LAB_1ffa000e:
  FUN_1ff9e670(local_38,&local_40,auStack_30);
  goto LAB_1ffa0018;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
