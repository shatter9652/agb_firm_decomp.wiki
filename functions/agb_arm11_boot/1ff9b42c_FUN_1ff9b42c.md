# `FUN_1ff9b42c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9b42c` |
| Size | `0x194` bytes |
| Kind | regular |
| Source | [`1ff9b42c_FUN_1ff9b42c.c`](../../../src/agb_arm11_boot/c/1ff9b42c_FUN_1ff9b42c.c) |

## Signature

```c
undefined4 FUN_1ff9b42c(undefined4 param_1,int *param_2,int param_3,int param_4,int param_5,int param_6,int param_7,int param_8);
```

## Callers

- `1ff9c250 FUN_1ff9c250`

## Callees

- `1ff9f454 FUN_1ff9f454`
- `1ff9f55c FUN_1ff9f55c`
- `1ff9b6dc FUN_1ff9b6dc`
- `1ff9b68c FUN_1ff9b68c`
- `1ffa0974 FUN_1ffa0974`
- `1ff9d700 FUN_1ff9d700`
- `1ff9f41e FUN_1ff9f41e`
- `1ff9f446 FUN_1ff9f446`
- `1ff9d708 FUN_1ff9d708`
- `1ff9b724 FUN_1ff9b724`
- `1ff9d72c FUN_1ff9d72c`
- `1ff9d680 FUN_1ff9d680`
- `1ff9ed40 FUN_1ff9ed40`
- `1ff9f4b0 FUN_1ff9f4b0`
- `1ff9f5c4 FUN_1ff9f5c4`

## Referenced data

- `1ff9b5c0 undefined4`
- `1ff9b5c4 undefined4`
- `1ff9b5c8 undefined4`

## Decompiled body

```c
undefined4
FUN_1ff9b42c(undefined4 param_1,int *param_2,int param_3,int param_4,int param_5,int param_6,
            int param_7,int param_8)

{
  int iVar1;
  int *piVar2;
  undefined4 uVar3;
  int iVar4;
  undefined1 auStack_58 [4];
  int local_54;
  undefined4 local_50;
  int local_4c;
  int local_48;
  int local_44;
  undefined4 *local_40;
  undefined4 local_3c;
  int local_38;
  undefined4 uStack_24;
  int *local_20;
  int iStack_1c;
  int iStack_18;
  
  local_38 = -1;
  uStack_24 = param_1;
  local_20 = param_2;
  iStack_1c = param_3;
  iStack_18 = param_4;
  FUN_1ff9d680(auStack_58,param_3,param_7,param_8);
  if (param_6 == 0) {
    for (iVar4 = 0; iVar4 < param_5; iVar4 = iVar4 + 1) {
      piVar2 = *(int **)(param_4 + iVar4 * 4);
      iVar1 = (**(code **)(*piVar2 + 0x34))(piVar2,param_3);
      if (iVar1 != 0) {
        *local_20 = iVar4;
        goto LAB_1ff9b47e;
      }
    }
LAB_1ff9b4a8:
    if (param_7 == 0 && param_8 == 0) {
      uVar3 = FUN_1ff9d700();
    }
    else {
      uVar3 = FUN_1ff9d700();
      FUN_1ff9ed40(param_3,0,uVar3);
      FUN_1ff9f4b0(param_3,0);
      if (*(char *)(param_3 + 0x36) == '\0') {
        FUN_1ffa0974(param_3);
        for (iVar4 = 0; iVar4 < param_5; iVar4 = iVar4 + 1) {
          local_48 = iVar4 * 4;
          FUN_1ff9b68c(*(undefined4 *)(param_4 + local_48),param_3);
          if (param_6 != 0) {
            local_3c = *(undefined4 *)(param_4 + local_48);
            local_48 = param_3 + 0x50;
            local_44 = param_3 + 0x54;
            local_40 = (undefined4 *)FUN_1ff9f446(DAT_1ff9b5c0);
            if ((local_40 != (undefined4 *)0x0) && (local_40 != (undefined4 *)0x0)) {
              *local_40 = 0;
              local_40[1] = 0;
              local_40[2] = 0;
            }
            local_40[2] = local_3c;
            FUN_1ff9f454(local_48,local_44);
          }
        }
        FUN_1ff9d72c(auStack_58);
        if ((int)(-(uint)(param_7 != 0) - param_8) < 0 !=
            (SBORROW4(0,param_8) != SBORROW4(-param_8,(uint)(param_7 != 0)))) {
          if (param_3 == 0) {
            iVar4 = 0;
          }
          else {
            iVar4 = param_3 + 0x14;
          }
          FUN_1ff9f41e(DAT_1ff9b5c4,iVar4);
        }
        local_54 = *(int *)(param_3 + 0x40);
        local_50 = *(undefined4 *)(param_3 + 0x44);
        FUN_1ff9f55c(DAT_1ff9b5c8);
        for (iVar4 = 0; iVar4 < param_5; iVar4 = iVar4 + 1) {
          local_4c = iVar4 * 4;
          FUN_1ff9b6dc(*(undefined4 *)(param_4 + local_4c),param_3);
          if (*(int *)(param_4 + local_4c) == local_54) {
            local_38 = iVar4;
          }
        }
        FUN_1ffa0974(param_3);
        FUN_1ff9f5c4(DAT_1ff9b5c8);
        *local_20 = local_38;
        return local_50;
      }
      FUN_1ff9d708(auStack_58);
      FUN_1ff9f4b0(param_3,1);
      uVar3 = FUN_1ff9b724();
    }
  }
  else {
    for (iVar4 = 0; iVar4 < param_5; iVar4 = iVar4 + 1) {
      piVar2 = *(int **)(param_4 + iVar4 * 4);
      iVar1 = (**(code **)(*piVar2 + 0x30))(piVar2,param_3);
      if (iVar1 == 0) goto LAB_1ff9b4a8;
    }
    for (iVar4 = 0; iVar4 < param_5; iVar4 = iVar4 + 1) {
      piVar2 = *(int **)(param_4 + iVar4 * 4);
      (**(code **)(*piVar2 + 0x34))(piVar2,param_3);
    }
LAB_1ff9b47e:
    FUN_1ff9d708(auStack_58);
    uVar3 = 0;
  }
  FUN_1ff9d72c(auStack_58);
  return uVar3;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
