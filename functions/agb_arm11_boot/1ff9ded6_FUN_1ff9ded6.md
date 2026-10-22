# `FUN_1ff9ded6`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9ded6` |
| Size | `0x192` bytes |
| Kind | regular |
| Source | [`1ff9ded6_FUN_1ff9ded6.c`](../../../src/agb_arm11_boot/c/1ff9ded6_FUN_1ff9ded6.c) |

## Signature

```c
void FUN_1ff9ded6(int param_1,uint param_2,uint param_3,int param_4);
```

## Callers

- `1ffa01e4 FUN_1ffa01e4`
- `1ffa0048 FUN_1ffa0048`
- `1ffa0314 FUN_1ffa0314`

## Callees

- `1ff9eaee FUN_1ff9eaee`
- `1ff9e60c FUN_1ff9e60c`
- `1ff9e528 FUN_1ff9e528`
- `1ffa143c FUN_1ffa143c`
- `1ff9eb06 FUN_1ff9eb06`
- `1ff9ea56 FUN_1ff9ea56`
- `1ff9ea60 FUN_1ff9ea60`
- `1ff9f4f0 FUN_1ff9f4f0`
- `1ff9e488 FUN_1ff9e488`
- `1ff9e670 FUN_1ff9e670`
- `1ff9ea78 FUN_1ff9ea78`
- `1ff9ea90 FUN_1ff9ea90`

## Decompiled body

```c
void FUN_1ff9ded6(int param_1,uint param_2,uint param_3,int param_4)

{
  int iVar1;
  uint uVar2;
  int iVar3;
  uint uVar4;
  uint local_40;
  uint local_3c;
  int local_38;
  uint local_34;
  undefined1 auStack_30 [12];
  int local_24;
  uint uStack_20;
  uint uStack_1c;
  int local_18;
  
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
  while (param_3 != 0) {
    if (local_40 == 0) {
      uVar2 = local_3c - (local_3c - 1 & param_2);
      if (param_3 < uVar2 >> 0xc) {
        uVar2 = param_3 << 0xc;
      }
      param_3 = param_3 - (uVar2 >> 0xc);
      param_2 = param_2 + uVar2;
    }
    else {
      if (param_3 * 0x1000 < local_3c) {
        FUN_1ff9e528(local_24,param_2);
        FUN_1ff9e60c(local_38,&local_40,auStack_30,param_2);
      }
      if ((local_3c == 0x1000) || (local_3c == 0x10000)) {
        local_34 = param_2;
        uVar2 = FUN_1ff9ea56(local_38,param_2);
        iVar1 = (uVar2 & 0xfffffc00) + 0xd0000000;
        while( true ) {
          FUN_1ff9ea60(param_2,iVar1,0,local_3c >> 0xc);
          if ((local_18 != 0) && (iVar3 = FUN_1ff9ea78(local_40), iVar3 != 0)) {
            FUN_1ff9e488(local_18,local_40 + 0xd0000000,local_3c >> 0xc);
          }
          param_2 = local_3c + param_2;
          param_3 = param_3 - (local_3c >> 0xc);
          if (((param_2 & 0xfffff) == 0) || (param_3 == 0)) break;
          FUN_1ff9e670(local_38,&local_40,auStack_30);
          if (param_3 * 0x1000 < local_3c) {
            FUN_1ff9e528(local_24,param_2);
            FUN_1ff9e60c(local_38,&local_40,auStack_30,param_2);
          }
        }
        uVar2 = param_2 - local_34 >> 0xc;
        FUN_1ff9ea90(local_34,uVar2,iVar1);
        iVar1 = FUN_1ffa143c(iVar1);
        if (iVar1 != 0) {
          for (uVar4 = 0; uVar4 < uVar2; uVar4 = uVar4 + 1) {
            FUN_1ff9f4f0();
          }
        }
      }
      else if ((local_3c == 0x100000) || (local_3c == 0x1000000)) {
        FUN_1ff9eaee(local_38,param_2,0,local_3c >> 0x14);
        FUN_1ff9eb06(local_38,param_2,local_3c >> 0x14);
        if ((local_18 != 0) && (iVar1 = FUN_1ff9ea78(local_40), iVar1 != 0)) {
          FUN_1ff9e488(local_18,local_40 + 0xd0000000,local_3c >> 0xc);
        }
        param_2 = local_3c + param_2;
        param_3 = param_3 - (local_3c >> 0xc);
      }
    }
    FUN_1ff9e670(local_38,&local_40,auStack_30);
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
