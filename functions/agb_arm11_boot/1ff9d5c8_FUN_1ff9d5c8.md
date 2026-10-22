# `FUN_1ff9d5c8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9d5c8` |
| Size | `0x8a` bytes |
| Kind | regular |
| Source | [`1ff9d5c8_FUN_1ff9d5c8.c`](../../../src/agb_arm11_boot/c/1ff9d5c8_FUN_1ff9d5c8.c) |

## Signature

```c
undefined4 FUN_1ff9d5c8(int param_1,undefined4 param_2,uint param_3,int param_4);
```

## Callers

- `1ff9b290 FUN_1ff9b290`

## Callees

- `1ff9e8d8 FUN_1ff9e8d8`
- `1ff9d680 FUN_1ff9d680`
- `1ff9f4b0 FUN_1ff9f4b0`
- `1ff9d768 FUN_1ff9d768`
- `1ff9f5c4 FUN_1ff9f5c4`

## Referenced data

- `1ff9d654 undefined4`
- `1ff9d658 undefined4`
- `1ff9d65c undefined4`

## Decompiled body

```c
undefined4 FUN_1ff9d5c8(int param_1,undefined4 param_2,uint param_3,int param_4)

{
  uint uVar1;
  int iVar2;
  int extraout_r1;
  uint uVar3;
  int iVar4;
  int local_20;
  undefined4 uStack_1c;
  uint local_18;
  int local_14;
  
  if (-1 < param_4) {
    uVar3 = param_3;
    iVar4 = param_4;
    if ((int)(-(uint)(DAT_1ff9d654 < param_3) - param_4) < 0 !=
        (SBORROW4(0,param_4) != SBORROW4(-param_4,(uint)(DAT_1ff9d654 < param_3)))) {
      uVar1 = -DAT_1ff9d654;
      uVar3 = param_3 + uVar1;
      iVar4 = param_4 + ((int)uVar1 >> 0xe) + (uint)CARRY4(param_3,uVar1);
    }
    local_20 = param_1;
    uStack_1c = param_2;
    local_18 = param_3;
    local_14 = param_4;
    FUN_1ff9d680(&local_20,param_1,uVar3,iVar4);
    FUN_1ff9f4b0(param_1,0);
    iVar4 = DAT_1ff9d658;
    if (*(char *)(param_1 + 0x36) != '\0') {
      FUN_1ff9f4b0(param_1,1);
      if ((int)(-(uint)(local_18 != 0) - local_14) < 0 !=
          (SBORROW4(0,local_14) != SBORROW4(-local_14,(uint)(local_18 != 0)))) {
        FUN_1ff9e8d8(iVar4,-local_18);
        local_18 = 0;
        local_14 = 0;
      }
    }
    iVar2 = -local_18;
    if ((int)(-(uint)(local_18 != 0) - local_14) < 0 !=
        (SBORROW4(0,local_14) != SBORROW4(-local_14,(uint)(local_18 != 0)))) {
      iVar2 = local_20;
      if (local_20 != 0) {
        iVar2 = local_20 + 0x14;
      }
      FUN_1ff9d768(DAT_1ff9d658 + -0x20,iVar2);
      FUN_1ff9e8d8(iVar4);
      iVar2 = extraout_r1;
    }
    FUN_1ff9f5c4(DAT_1ff9d65c,iVar2);
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
