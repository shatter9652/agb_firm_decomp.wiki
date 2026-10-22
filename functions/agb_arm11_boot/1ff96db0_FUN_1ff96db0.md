# `FUN_1ff96db0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff96db0` |
| Size | `0xf4` bytes |
| Kind | regular |
| Source | [`1ff96db0_FUN_1ff96db0.c`](../../../src/agb_arm11_boot/c/1ff96db0_FUN_1ff96db0.c) |

## Signature

```c
undefined4 FUN_1ff96db0(int *param_1,undefined4 param_2);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `1ff98ca8 FUN_1ff98ca8`
- `1ff9c83c FUN_1ff9c83c`
- `1ff98d88 FUN_1ff98d88`
- `1ff9e2b8 FUN_1ff9e2b8`
- `1ffa4d24 FUN_1ffa4d24`
- `1ff9c7e8 FUN_1ff9c7e8`

## Referenced data

- `1ff96ea4 undefined4`

## Decompiled body

```c
undefined4 FUN_1ff96db0(int *param_1,undefined4 param_2)

{
  int iVar1;
  int iVar2;
  int iVar3;
  int iVar4;
  undefined4 local_ac [2];
  int local_a4;
  undefined4 uStack_a0;
  int local_9c;
  undefined4 local_98;
  undefined4 uStack_94;
  int local_90;
  undefined4 local_8c;
  undefined4 uStack_88;
  undefined4 uStack_84;
  undefined4 local_80;
  undefined4 local_7c;
  undefined1 auStack_70 [4];
  undefined4 local_6c;
  undefined1 auStack_68 [4];
  undefined4 local_64;
  undefined1 auStack_60 [4];
  int local_5c;
  undefined4 local_58;
  undefined4 local_54;
  int local_50;
  undefined4 local_40 [2];
  undefined1 *local_38;
  undefined1 *local_34;
  undefined1 *local_30;
  undefined4 local_2c [3];
  uint local_20;
  int *piStack_1c;
  undefined4 local_18;
  
  piStack_1c = param_1;
  local_18 = param_2;
  FUN_1ff9c7e8(&local_80,0x40);
  local_80 = *(undefined4 *)*param_1;
  local_7c = ((undefined4 *)*param_1)[1];
  local_20 = (uint)(*(int *)(*param_1 + 0x3c) + DAT_1ff96ea4) >> 0xc;
  iVar2 = FUN_1ff98d88(param_1[2]);
  iVar4 = *param_1;
  local_a4 = *(int *)(iVar4 + 0x10);
  uStack_a0 = *(undefined4 *)(iVar4 + 0x14);
  local_9c = *(int *)(iVar4 + 0x18);
  iVar4 = *param_1;
  local_98 = *(undefined4 *)(iVar4 + 0x20);
  uStack_94 = *(undefined4 *)(iVar4 + 0x24);
  local_90 = *(int *)(iVar4 + 0x28);
  iVar4 = *param_1;
  local_8c = *(undefined4 *)(iVar4 + 0x30);
  uStack_88 = *(undefined4 *)(iVar4 + 0x34);
  uStack_84 = *(undefined4 *)(iVar4 + 0x38);
  iVar4 = *param_1;
  iVar2 = iVar2 + 0x200 + param_1[1];
  local_38 = auStack_70;
  local_34 = auStack_68;
  local_30 = auStack_60;
  if ((*(byte *)(iVar4 + 0xd) & 1) == 0) {
    iVar3 = *(int *)(iVar4 + 0x18) + iVar2;
    iVar4 = *(int *)(iVar4 + 0x28) + iVar3;
    FUN_1ff9c83c(param_1,local_ac,local_38,&local_a4,iVar2);
  }
  else {
    iVar4 = FUN_1ff98d88(param_1[2]);
    iVar1 = local_a4;
    iVar3 = param_1[1];
    FUN_1ff9e2b8(local_a4,iVar2,*(undefined4 *)(iVar4 + iVar3 + 0xc));
    FUN_1ffa4d24(*(int *)(iVar4 + iVar3 + 0xc) + iVar1);
    iVar3 = local_9c + iVar1;
    iVar4 = local_90 + iVar3;
    FUN_1ff9c83c(param_1,local_ac,local_38,&local_a4,iVar1);
  }
  FUN_1ff9c83c(param_1,local_40,local_34,&local_98,iVar3);
  FUN_1ff9c83c(param_1,local_2c,local_30,&local_8c,iVar4);
  local_58 = local_6c;
  local_54 = local_64;
  local_50 = local_5c + local_20;
  FUN_1ff98ca8(local_18,&local_80,local_ac[0],local_40[0],local_2c[0]);
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
