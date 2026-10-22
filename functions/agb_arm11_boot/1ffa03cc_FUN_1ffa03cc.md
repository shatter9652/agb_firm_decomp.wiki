# `FUN_1ffa03cc`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa03cc` |
| Size | `0x2bc` bytes |
| Kind | regular |
| Source | [`1ffa03cc_FUN_1ffa03cc.c`](../../../src/agb_arm11_boot/c/1ffa03cc_FUN_1ffa03cc.c) |

## Signature

```c
undefined4 FUN_1ffa03cc(int param_1,uint param_2,int param_3,undefined4 param_4,int *param_5,int param_6);
```

## Callers

- `1ff9b920 FUN_1ff9b920`

## Callees

- `1ff9e832 FUN_1ff9e832`
- `1ff9e068 FUN_1ff9e068`
- `1ff9e6ec FUN_1ff9e6ec`
- `1ff9e720 FUN_1ff9e720`
- `1ffa0f44 FUN_1ffa0f44`
- `1ff9e0fc FUN_1ff9e0fc`
- `1ff9e80c FUN_1ff9e80c`
- `1ff9e6bc FUN_1ff9e6bc`
- `1ff9e118 FUN_1ff9e118`
- `1ffa10e0 FUN_1ffa10e0`
- `1ff9e70c FUN_1ff9e70c`
- `1ff9e0c4 FUN_1ff9e0c4`
- `1ff9e0a8 FUN_1ff9e0a8`

## Decompiled body

```c
undefined4
FUN_1ffa03cc(int param_1,uint param_2,int param_3,undefined4 param_4,int *param_5,int param_6)

{
  int iVar1;
  int *piVar2;
  uint uVar3;
  int **ppiVar4;
  uint *puVar5;
  int **ppiVar6;
  undefined4 uVar7;
  int iVar8;
  int *local_58;
  int local_54;
  int local_50;
  int local_4c;
  int *local_48;
  int *local_44;
  int *local_40;
  uint local_3c;
  int local_38;
  int *local_34;
  undefined4 local_30;
  int *local_2c [2];
  int local_24;
  uint uStack_20;
  int local_1c;
  undefined4 local_18;
  
  ppiVar6 = &local_58;
  iVar8 = 0;
  local_40 = (int *)0x0;
  local_4c = param_3 * 0x1000;
  local_58 = (int *)(local_4c + param_2 + -1);
  local_44 = *(int **)(param_1 + 4);
  local_24 = param_1;
  uStack_20 = param_2;
  local_1c = param_3;
  local_18 = param_4;
  while( true ) {
    local_50 = local_24 + 4;
    iVar1 = FUN_1ff9e720(&local_44,&local_50);
    piVar2 = local_44;
    if ((iVar1 == 0) || (iVar1 = FUN_1ff9e80c(local_44[2],param_2), piVar2 = local_44, iVar1 != 0))
    break;
    local_44 = (int *)*local_44;
  }
  while( true ) {
    local_50 = local_24 + 4;
    local_40 = piVar2;
    iVar1 = FUN_1ff9e720(&local_40,&local_50);
    if (iVar1 == 0) break;
    iVar8 = iVar8 + 1;
    iVar1 = FUN_1ff9e80c(local_40[2],local_58);
    if (iVar1 != 0) break;
    piVar2 = (int *)*local_40;
  }
  if (iVar8 == 1) {
    iVar8 = FUN_1ff9e0a8(local_44[2],local_18,param_5,param_6);
    if (iVar8 != 0) goto LAB_1ffa05ec;
    FUN_1ff9e832(&local_3c,local_44[2]);
    if (local_3c == param_2) {
      if (local_38 == local_4c) {
        local_54 = param_6;
        local_58 = param_5;
        FUN_1ff9e118(local_44[2],param_2,local_1c,local_18);
        goto LAB_1ffa05ec;
      }
      FUN_1ff9e0c4(local_44[2],param_2,local_1c);
LAB_1ffa04ca:
      uVar7 = FUN_1ff9e0fc();
      local_54 = param_6;
      local_58 = param_5;
      FUN_1ff9e118(uVar7,param_2,local_1c,local_18);
      ppiVar6 = &local_44;
      goto LAB_1ffa0682;
    }
    if (local_3c + local_38 == (int)local_58 + 1) {
      FUN_1ff9e0c4(local_44[2],param_2,local_1c);
      local_44 = (int *)*local_44;
      goto LAB_1ffa04ca;
    }
    uVar3 = param_2 - local_3c;
    FUN_1ff9e0c4(local_44[2],0,(param_2 >> 0xc) + local_1c);
    local_48 = (int *)FUN_1ff9e0fc();
    local_54 = param_6;
    local_58 = param_5;
    FUN_1ff9e118(local_48,param_2,local_1c,local_18);
    FUN_1ff9e068(local_2c,local_24,&local_44,local_48);
    local_44 = local_2c[0];
    uVar7 = FUN_1ff9e0fc();
    local_58 = local_34;
    local_54 = 0;
    FUN_1ff9e118(uVar7,local_3c,uVar3 >> 0xc,local_30);
    ppiVar6 = &local_44;
    ppiVar4 = local_2c;
LAB_1ffa0540:
    FUN_1ff9e068(ppiVar4,local_24,ppiVar6,uVar7);
  }
  else {
    if (2 < iVar8) {
      local_4c = *local_44;
      while (iVar8 = FUN_1ff9e720(&local_4c,&local_40), iVar8 != 0) {
        uVar7 = *(undefined4 *)(local_4c + 8);
        FUN_1ff9e6ec(&local_54,local_24,&local_4c);
        local_4c = local_54;
        FUN_1ff9e70c(uVar7);
      }
    }
    iVar8 = FUN_1ff9e0a8(local_44[2],local_18,param_5,param_6);
    if (iVar8 == 0) {
      iVar8 = FUN_1ff9e0a8(local_40[2],local_18,param_5,param_6);
      if (iVar8 == 0) {
        iVar8 = FUN_1ffa10e0(local_44[2],param_2,local_1c);
        if (iVar8 == 0) {
          FUN_1ff9e0c4(local_44[2],param_2,local_1c);
        }
        else {
          iVar8 = local_44[2];
          FUN_1ff9e6ec(&local_58,local_24,&local_44);
          local_44 = local_58;
          FUN_1ff9e70c(iVar8);
          local_44 = (int *)local_44[1];
        }
        iVar8 = FUN_1ffa10e0(local_40[2],param_2,local_1c);
        if (iVar8 == 0) {
          FUN_1ff9e0c4(local_40[2],param_2,local_1c);
        }
        else {
          iVar8 = local_40[2];
          FUN_1ff9e6ec(&local_58,local_24,&local_40);
          local_40 = local_58;
          FUN_1ff9e70c(iVar8);
        }
        uVar7 = FUN_1ff9e0fc();
        local_54 = 0;
        local_58 = param_5;
        FUN_1ff9e118(uVar7,param_2,local_1c,local_18);
        ppiVar6 = &local_40;
LAB_1ffa0682:
        ppiVar4 = &local_48;
        goto LAB_1ffa0540;
      }
      FUN_1ff9e6bc(local_40[2],param_2,local_1c);
      puVar5 = (uint *)local_44[2];
      if (*puVar5 != param_2) goto LAB_1ffa05e4;
      ppiVar4 = &local_44;
      ppiVar6 = (int **)&local_54;
    }
    else {
      FUN_1ff9e6bc(local_44[2],param_2,local_1c);
      puVar5 = (uint *)local_40[2];
      if ((int *)(*puVar5 + puVar5[1] * 0x1000 + -1) != local_58) {
LAB_1ffa05e4:
        FUN_1ff9e0c4(puVar5,param_2,local_1c);
        goto LAB_1ffa05ec;
      }
      ppiVar4 = &local_40;
    }
    FUN_1ff9e6ec(ppiVar6,local_24,ppiVar4);
    FUN_1ff9e70c(puVar5);
  }
LAB_1ffa05ec:
  FUN_1ffa0f44(local_24);
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
