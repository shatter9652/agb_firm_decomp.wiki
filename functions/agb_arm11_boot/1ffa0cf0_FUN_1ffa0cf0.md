# `FUN_1ffa0cf0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa0cf0` |
| Size | `0x144` bytes |
| Kind | regular |
| Source | [`1ffa0cf0_FUN_1ffa0cf0.c`](../../../src/agb_arm11_boot/c/1ffa0cf0_FUN_1ffa0cf0.c) |

## Signature

```c
void FUN_1ffa0cf0(undefined4 param_1,int *param_2,int param_3);
```

## Callers

- `1ff9f538 FUN_1ff9f538`

## Callees

- `1ff9f55c FUN_1ff9f55c`
- `1ff9ed48 FUN_1ff9ed48`
- `1ffa1378 FUN_1ffa1378`
- `1ffa10d0 FUN_1ffa10d0`
- `1ff9ed40 FUN_1ff9ed40`
- `1ff9ed52 FUN_1ff9ed52`
- `1ff9f4b0 FUN_1ff9f4b0`
- `1ff9f5c4 FUN_1ff9f5c4`

## Referenced data

- `1ffa0e34 undefined4`

## Decompiled body

```c
void FUN_1ffa0cf0(undefined4 param_1,int *param_2,int param_3)

{
  int iVar1;
  int iVar2;
  int *piVar3;
  int iVar4;
  undefined4 *puVar5;
  int iVar6;
  int iVar7;
  int local_38;
  int local_34;
  int *local_30;
  undefined4 *local_2c;
  int *local_28;
  int *local_24;
  undefined4 uStack_20;
  int *local_1c;
  int local_18;
  
  uStack_20 = param_1;
  local_1c = param_2;
  local_18 = param_3;
  FUN_1ff9f55c(DAT_1ffa0e34);
  local_34 = 0;
  do {
    local_38 = 0;
LAB_1ffa0cfe:
    iVar6 = 0;
    local_30 = (int *)local_1c[3];
    FUN_1ff9ed48(&local_2c,local_1c);
    iVar7 = 0;
    iVar4 = 0x80;
    while (iVar2 = FUN_1ff9ed52(&local_30,&local_2c), iVar2 != 0) {
      iVar2 = local_30[2];
      if ((*(byte *)(iVar2 + 0x34) & 0xf) == 1) {
        local_24 = local_30;
        FUN_1ffa1378(&local_28,local_1c,&local_24);
        local_30 = local_28;
      }
      else {
        iVar1 = (**(code **)(*local_1c + 0x30))(local_1c,iVar2);
        if ((iVar1 != 0) && (iVar1 = *(int *)(iVar2 + 0x6c), local_34 <= iVar1)) {
          if (iVar1 < iVar4) {
            iVar6 = 0;
            iVar4 = iVar1;
            iVar7 = iVar2;
          }
          else if ((iVar1 == iVar4) && (iVar6 < local_38)) {
            iVar6 = iVar6 + 1;
            iVar7 = iVar2;
          }
        }
        local_30 = (int *)*local_30;
      }
    }
    if (iVar7 == 0) {
      if (local_18 != 0) {
        (**(code **)(*local_1c + 0x38))(local_1c);
      }
      FUN_1ff9f5c4(DAT_1ffa0e34);
      return;
    }
    if (*(int *)(iVar7 + 0x50) == 0) {
      (**(code **)(*local_1c + 0x34))(local_1c,iVar7);
      piVar3 = local_1c;
      goto LAB_1ffa0e24;
    }
    if (local_38 <= iVar6) break;
    local_34 = local_34 + 1;
  } while( true );
  puVar5 = *(undefined4 **)(iVar7 + 0x54);
  local_30 = (int *)(iVar7 + 0x54);
  local_2c = puVar5;
  while (iVar4 = FUN_1ffa10d0(&local_2c,&local_30), iVar4 != 0) {
    iVar4 = (**(code **)(*(int *)local_2c[2] + 0x30))((int *)local_2c[2],iVar7);
    if (iVar4 == 0) {
      local_34 = *(int *)(iVar7 + 0x6c);
      local_38 = local_38 + 1;
      goto LAB_1ffa0cfe;
    }
    local_2c = (undefined4 *)*local_2c;
  }
  while (local_2c = puVar5, iVar4 = FUN_1ffa10d0(&local_2c,&local_30), iVar4 != 0) {
    (**(code **)(*(int *)local_2c[2] + 0x34))((int *)local_2c[2],iVar7);
    puVar5 = (undefined4 *)*local_2c;
  }
  piVar3 = (int *)0x0;
LAB_1ffa0e24:
  FUN_1ff9ed40(iVar7,piVar3,0);
  FUN_1ff9f4b0(iVar7,1);
  goto LAB_1ffa0cfe;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
