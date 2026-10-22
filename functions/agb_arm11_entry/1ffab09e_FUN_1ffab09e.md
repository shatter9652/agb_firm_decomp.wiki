# `FUN_1ffab09e`

| | |
|---|---|
| Module | [`agb_arm11_entry`](../../processes/agb_arm11_entry.md) |
| Address | `1ffab09e` |
| Size | `0x78` bytes |
| Kind | wrapper (single call) |
| Source | [`1ffab09e_FUN_1ffab09e.c`](../../../src/agb_arm11_entry/c/1ffab09e_FUN_1ffab09e.c) |

## Signature

```c
undefined4 FUN_1ffab09e(int *param_1,undefined4 param_2);
```

## Callers

- `1ffab116 FUN_1ffab116`

## Callees

- `1ffab2ec FUN_1ffab2ec`

## Referenced data

- `1ffab398 undefined4`

## Decompiled body

```c
undefined4 FUN_1ffab09e(int *param_1,undefined4 param_2)

{
  int iVar1;
  uint uVar2;
  uint uVar3;
  undefined4 uVar4;
  int local_68 [13];
  int local_34;
  int local_30;
  int local_2c;
  int local_28;
  int local_24;
  uint local_20;
  int local_1c;
  
  iVar1 = FUN_1ffab2ec(&local_24,param_1[0xe] & 0xfffffffc);
  uVar4 = 0;
  if (iVar1 != 0) {
    uVar2 = 0;
    do {
      uVar3 = uVar2 + 1;
      local_68[uVar2] = param_1[uVar2];
      uVar2 = uVar3;
    } while (uVar3 < 0xd);
    local_34 = param_1[0xe];
    local_30 = param_1[0xf];
    local_2c = param_1[0x12];
    local_28 = param_1[0x13];
    iVar1 = func_0x1ff01fb8(local_1c + 0x18,local_68,0x44);
    uVar4 = 0;
    if ((iVar1 != 0) &&
       (iVar1 = func_0x1ff01fb8(local_1c,param_2,0x18), uVar2 = DAT_1ffab398, uVar4 = 0, iVar1 != 0)
       ) {
      param_1[0x12] = local_24;
      param_1[1] = local_1c + 0x18;
      *param_1 = local_1c;
      param_1[0x13] = param_1[0x13] & uVar2;
      param_1[0xe] = local_20 & 0xfffffff8;
      uVar4 = 1;
    }
  }
  return uVar4;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
