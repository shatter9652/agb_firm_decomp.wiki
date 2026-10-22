# `FUN_1ff9dd28`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9dd28` |
| Size | `0x166` bytes |
| Kind | regular |
| Source | [`1ff9dd28_FUN_1ff9dd28.c`](../../../src/agb_arm11_boot/c/1ff9dd28_FUN_1ff9dd28.c) |

## Signature

```c
undefined4 FUN_1ff9dd28(int param_1,uint param_2);
```

## Callers

- `1ffa01e4 FUN_1ffa01e4`
- `1ffa0048 FUN_1ffa0048`
- `1ff9fe7c FUN_1ff9fe7c`

## Callees

- `1ff9eaee FUN_1ff9eaee`
- `1ff9eaa4 FUN_1ff9eaa4`
- `1ff9ea56 FUN_1ff9ea56`
- `1ff9ea60 FUN_1ff9ea60`
- `1ff9f4f0 FUN_1ff9f4f0`
- `1ffa15d4 FUN_1ffa15d4`
- `1ffa143c FUN_1ffa143c`
- `1ff9eacc FUN_1ff9eacc`
- `1ff9eb06 FUN_1ff9eb06`
- `1ff9ea32 FUN_1ff9ea32`
- `1ffa175c FUN_1ffa175c`
- `1ff9ea90 FUN_1ff9ea90`
- `1ffa173c FUN_1ffa173c`

## Referenced data

- `1ff9de90 undefined4`
- `1ff9de94 undefined4`
- `1ff9de98 undefined4`
- `1ff9de9c undefined4`

## Decompiled body

```c
undefined4 FUN_1ff9dd28(int param_1,uint param_2)

{
  undefined4 uVar1;
  int iVar2;
  uint uVar3;
  uint uVar4;
  uint uVar5;
  int iVar6;
  undefined4 local_30;
  int local_28;
  uint local_24 [2];
  int local_1c;
  uint local_18;
  
  uVar1 = DAT_1ff9de90;
  local_30 = DAT_1ff9de90;
  if (*(char *)(param_1 + 0x2a) != '\0') {
    return DAT_1ff9de90;
  }
  iVar2 = param_1 + 0x38;
  local_1c = param_1;
  local_18 = param_2;
  uVar3 = FUN_1ff9ea56(iVar2,param_2);
  uVar4 = DAT_1ff9de94 & uVar3;
  if (uVar4 != 1) {
    uVar5 = param_2;
    if (uVar4 == 2) goto LAB_1ff9de2a;
    if (uVar4 + DAT_1ff9de98 != 0) {
      return uVar1;
    }
  }
  iVar6 = (uVar3 & 0xfffffc00) + 0xd0000000;
  uVar4 = *(uint *)(iVar6 + ((param_2 & 0xfffff) >> 0xc) * 4);
  uVar3 = uVar4 & 3;
  local_28 = iVar6;
  if (uVar3 != 1) {
    if ((uVar3 != 2) && (uVar3 != 3)) {
      return uVar1;
    }
    param_2 = param_2 & 0xffff0000;
    uVar3 = 0;
    do {
      if ((uVar3 * 0x1000 + (uVar4 & 0xffff0000) | uVar4 & 0xfff) !=
          *(uint *)(iVar6 + ((uVar3 * 0x1000 + param_2 & 0xfffff) >> 0xc) * 4)) {
        return uVar1;
      }
      uVar3 = uVar3 + 1;
    } while (uVar3 < 0x10);
    local_24[0] = uVar4 & DAT_1ff9de9c;
    uVar3 = FUN_1ff9ea32(local_24);
    uVar4 = uVar4 & 0xffff0000 | uVar3;
    FUN_1ff9ea60(param_2,iVar6,uVar4,0x10);
    FUN_1ff9ea90(param_2,0x10,iVar6);
    local_30 = 0;
  }
  uVar5 = param_2 & 0xfff00000;
  uVar3 = 0;
  do {
    if ((uVar3 * 0x10000 + (uVar4 & 0xfff00000) | uVar4 & 0xffff) !=
        *(uint *)(iVar6 + (uVar3 & 0xf) * 0x40)) {
      return local_30;
    }
    uVar3 = uVar3 + 1;
  } while (uVar3 < 0x10);
  local_24[0] = FUN_1ffa175c();
  uVar3 = FUN_1ff9eacc(local_24);
  uVar3 = uVar4 & 0xfff00000 | uVar3;
  *(uint *)(*(int *)(local_1c + 0x38) + (param_2 >> 0x14) * 4) = uVar3;
  FUN_1ffa15d4(iVar2,uVar5);
  iVar6 = FUN_1ffa143c(local_28);
  if (iVar6 != 0) {
    FUN_1ff9f4f0();
  }
  local_30 = 0;
LAB_1ff9de2a:
  local_24[0] = uVar3 & 0xfffff;
  local_18 = uVar5 & 0xff000000;
  uVar4 = 0;
  do {
    uVar5 = FUN_1ff9ea56(iVar2,uVar4 * 0x100000 + local_18);
    if ((uVar4 * 0x100000 + (uVar3 & 0xff000000) | local_24[0]) != uVar5) {
      return local_30;
    }
    uVar4 = uVar4 + 1;
  } while (uVar4 < 0x10);
  local_28 = FUN_1ffa173c(uVar3);
  uVar4 = FUN_1ff9eaa4(&local_28);
  FUN_1ff9eaee(iVar2,local_18,uVar3 & 0xff000000 | uVar4,0x10);
  FUN_1ff9eb06(iVar2,local_18,0x10);
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
