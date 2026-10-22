# `FUN_1ffa01e4`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa01e4` |
| Size | `0x12a` bytes |
| Kind | regular |
| Source | [`1ffa01e4_FUN_1ffa01e4.c`](../../../src/agb_arm11_boot/c/1ffa01e4_FUN_1ffa01e4.c) |

## Signature

```c
int FUN_1ffa01e4(int param_1,uint param_2,uint param_3,uint param_4,undefined4 param_5);
```

## Callers

- `1ff9b920 FUN_1ff9b920`

## Callees

- `1ff9dcd8 FUN_1ff9dcd8`
- `1ff9dd28 FUN_1ff9dd28`
- `1ff9deb0 FUN_1ff9deb0`
- `1ff9ea78 FUN_1ff9ea78`
- `1ff9ded6 FUN_1ff9ded6`

## Referenced data

- `1ffa0310 undefined4`

## Decompiled body

```c
int FUN_1ffa01e4(int param_1,uint param_2,uint param_3,uint param_4,undefined4 param_5)

{
  int iVar1;
  uint uVar2;
  uint uVar3;
  uint uVar4;
  uint uVar5;
  uint uVar6;
  uint local_1c;
  
  if ((*(char *)(param_1 + 0x2a) == '\0') && (0xf < param_4)) {
    uVar5 = 0x10000;
    uVar4 = param_4;
    uVar6 = param_2;
    local_1c = param_3;
    do {
      uVar2 = uVar5 - 1;
      if (((uVar6 & uVar2) != (local_1c & uVar2)) ||
         (uVar2 = (uVar5 - uVar6 & uVar2) >> 0xc, uVar4 < (uVar5 >> 0xc) + uVar2)) break;
      if (uVar2 != 0) {
        iVar1 = FUN_1ff9dcd8(param_1,uVar6,local_1c,uVar2,param_5,uVar5 >> 4);
        if (iVar1 < 0) goto LAB_1ffa02fa;
        uVar4 = uVar4 - uVar2;
        uVar6 = uVar2 * 0x1000 + uVar6;
        local_1c = uVar2 * 0x1000 + local_1c;
      }
      uVar5 = uVar5 * 0x10;
    } while (uVar5 < 0x1000001);
    while ((uVar2 = uVar5 >> 4, uVar4 != 0 && (0xfff < uVar2))) {
      uVar3 = uVar4 & ~((uVar5 >> 0x10) - 1);
      uVar5 = uVar2;
      if (uVar3 != 0) {
        iVar1 = FUN_1ff9dcd8(param_1,uVar6,local_1c,uVar3,param_5,uVar2);
        if (iVar1 < 0) {
LAB_1ffa02fa:
          if (param_4 != uVar4) {
            FUN_1ff9ded6(param_1,param_2,param_4 - uVar4,0);
            return iVar1;
          }
          return iVar1;
        }
        uVar4 = uVar4 - uVar3;
        uVar6 = uVar3 * 0x1000 + uVar6;
        local_1c = uVar3 * 0x1000 + local_1c;
      }
    }
  }
  else {
    iVar1 = FUN_1ff9dcd8(param_1,param_2,param_3,param_4,param_5,0x1000);
    if (iVar1 < 0) {
      return iVar1;
    }
  }
  FUN_1ff9dd28(param_1,param_2);
  if (1 < param_4) {
    FUN_1ff9dd28(param_1,param_4 * 0x1000 + param_2 + -0x1000);
  }
  iVar1 = FUN_1ff9ea78(param_3);
  if (iVar1 != 0) {
    FUN_1ff9deb0(DAT_1ffa0310,param_3 + 0xd0000000,param_4);
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
