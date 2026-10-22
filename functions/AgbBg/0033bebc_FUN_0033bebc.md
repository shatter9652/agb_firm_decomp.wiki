# `FUN_0033bebc`

| | |
|---|---|
| Module | [`AgbBg`](../../processes/AgbBg.md) |
| Address | `0033bebc` |
| Size | `0x3b8` bytes |
| Kind | regular |
| Source | [`0033bebc_FUN_0033bebc.c`](../../../src/AgbBg/c/0033bebc_FUN_0033bebc.c) |

## Signature

```c
int FUN_0033bebc(undefined4 *param_1,int param_2,int *param_3);
```

## Callers

- `00333e40 FUN_00333e40`
- `0032c86c FUN_0032c86c`

## Callees

- `00334314 FUN_00334314`
- `00335154 FUN_00335154`
- `003351ac FUN_003351ac`
- `00334322 FUN_00334322`
- `00334142 FUN_00334142`
- `0033513e FUN_0033513e`
- `00334298 FUN_00334298`
- `00335194 FUN_00335194`
- `003342d2 FUN_003342d2`
- `0032dec4 FUN_0032dec4`
- `00335178 FUN_00335178`
- `003344e8 FUN_003344e8`
- `0033439e FUN_0033439e`
- `00333b32 FUN_00333b32`
- `0033440a FUN_0033440a`
- `0033516a FUN_0033516a`
- `00334448 FUN_00334448`
- `00335a3e FUN_00335a3e`
- `00335136 FUN_00335136`
- `003343fc FUN_003343fc`
- `0032c81e FUN_0032c81e`
- `00335146 FUN_00335146`
- `00335180 FUN_00335180`
- `0033519c FUN_0033519c`
- `00335162 FUN_00335162`
- `0033438e FUN_0033438e`
- `00333b12 FUN_00333b12`
- `0032bdd8 FUN_0032bdd8`
- `003351a4 FUN_003351a4`
- `00333b64 FUN_00333b64`
- `0033446c FUN_0033446c`

## Referenced data

- `0033c274 undefined4`
- `0033c278 undefined4`

## Decompiled body

```c
int FUN_0033bebc(undefined4 *param_1,int param_2,int *param_3)

{
  int iVar1;
  int iVar2;
  undefined4 uVar3;
  uint uVar4;
  int iVar5;
  int iVar6;
  undefined4 *puVar7;
  undefined4 *puVar8;
  uint uVar9;
  int iVar10;
  int iVar11;
  int iVar12;
  uint uVar13;
  undefined4 uVar14;
  int local_94;
  int local_90;
  int local_7c;
  undefined4 local_78;
  int local_70;
  undefined4 local_6c;
  int local_68;
  int local_64;
  int local_60;
  int local_5c;
  undefined4 local_58;
  undefined4 *local_54;
  undefined4 *local_50;
  undefined1 auStack_4c [20];
  ushort *local_38;
  undefined4 *puStack_30;
  int iStack_2c;
  int *local_28;
  
  *param_1 = DAT_0033c274;
  puStack_30 = param_1;
  iStack_2c = param_2;
  local_28 = param_3;
  iVar1 = FUN_00335a3e(param_1 + 1);
  iVar1 = FUN_0032dec4(iVar1 + 0xc,DAT_0033c278,4,7);
  iVar12 = iVar1 + -0x10;
  FUN_0033446c(iVar12);
  FUN_003344e8(iVar12,param_2);
  iVar10 = 0;
  do {
    FUN_00335180(&local_94,param_2 + iVar10 * 4 + 0x14);
    iVar2 = iVar10 * 4;
    iVar10 = iVar10 + 1;
    *(int *)(iVar12 + iVar2 + 0x10) = local_94;
  } while (iVar10 < 7);
  local_5c = param_2 + 0x34;
  iVar10 = FUN_00335136(param_2 + 0x30);
  iVar11 = iVar10 * 4 + 0x34;
  local_60 = param_2 + iVar11;
  iVar10 = FUN_0033513e(param_2 + 0x30);
  iVar11 = iVar11 + iVar10 * 0x14;
  local_68 = param_2 + iVar11;
  iVar10 = FUN_00335178(param_2 + 0x30);
  iVar11 = iVar11 + iVar10 * 4;
  local_64 = param_2 + iVar11;
  iVar10 = FUN_00335162(param_2 + 0x30);
  iVar11 = iVar11 + iVar10 * 0xc;
  local_54 = (undefined4 *)(param_2 + iVar11);
  iVar2 = FUN_0033516a(param_2 + 0x30);
  iVar10 = 0;
  if (iVar2 != 0) {
    iVar10 = 8;
  }
  local_50 = (undefined4 *)(iVar10 + iVar11 + param_2);
  FUN_00335146(param_2 + 0x30);
  uVar3 = FUN_00335136(param_2 + 0x30);
  uVar4 = FUN_0032bdd8(uVar3,3);
  uVar3 = FUN_0033513e(param_2 + 0x30);
  iVar10 = FUN_0032bdd8(uVar3,3);
  uVar3 = FUN_00335178(param_2 + 0x30);
  local_78 = FUN_0032bdd8(uVar3,3);
  uVar3 = FUN_00335162(param_2 + 0x30);
  iVar2 = FUN_0032bdd8(uVar3,6);
  iVar11 = FUN_0033516a(param_2 + 0x30);
  local_90 = FUN_00335146(param_2 + 0x30);
  local_94 = iVar11;
  local_7c = local_90;
  FUN_00334142(iVar12,uVar4,iVar10,local_78,iVar2);
  uVar3 = FUN_00335154(param_2 + 0x30);
  FUN_0033438e(iVar12,uVar3);
  if (*(int *)(iVar1 + 0x24) != 0) {
    FUN_00334298(iVar12,uVar4);
    if (uVar4 != 0) {
      iVar5 = *local_28;
      local_70 = *(int *)(iVar1 + 0x24);
      uVar13 = 0;
      for (uVar9 = 0; uVar9 < uVar4; uVar9 = uVar9 + 1 & 0xff) {
        local_38 = (ushort *)(local_5c + uVar9 * 4);
        (**(code **)(*(int *)local_28[3] + 0x10))
                  (auStack_4c,(int *)local_28[3],
                   *(int *)(iVar5 + 0xc + (uint)*local_38 * 4) + iVar5 + 0xc);
        local_94 = local_70 + uVar13 * 0x20;
        FUN_00333b32(local_94,auStack_4c);
        local_58 = FUN_003351ac(local_38);
        uVar3 = FUN_003351a4(local_38);
        FUN_00333b12(local_94,uVar3,local_58);
        local_6c = FUN_00335194(local_38);
        uVar3 = FUN_0033519c(local_38);
        FUN_00333b64(local_94,uVar3,local_6c);
        uVar13 = uVar13 + 1 & 0xff;
      }
    }
    iVar5 = FUN_0032c81e(iVar12);
    FUN_003342d2(iVar12,iVar10);
    for (iVar6 = 0; iVar6 < iVar10; iVar6 = iVar6 + 1) {
      puVar8 = (undefined4 *)(local_60 + iVar6 * 0x14);
      puVar7 = (undefined4 *)(iVar5 + iVar6 * 0x14);
      uVar3 = puVar8[1];
      *puVar7 = *puVar8;
      puVar7[1] = uVar3;
      puVar7[2] = puVar8[2];
      uVar3 = puVar8[4];
      puVar7[3] = puVar8[3];
      puVar7[4] = uVar3;
    }
    iVar10 = FUN_003343fc(iVar12);
    FUN_0033440a(iVar12,local_78);
    for (uVar4 = 0; uVar4 < (*(uint *)(iVar1 + 0x20) & 0x3f) >> 4; uVar4 = uVar4 + 1) {
      *(undefined4 *)(iVar10 + uVar4 * 4) = *(undefined4 *)(local_68 + uVar4 * 4);
    }
    if (iVar2 != 0) {
      FUN_00334322(iVar12,iVar2);
      iVar1 = FUN_00334314(iVar12);
      for (iVar10 = 0; iVar10 < iVar2; iVar10 = iVar10 + 1) {
        puVar8 = (undefined4 *)(local_64 + iVar10 * 0xc);
        puVar7 = (undefined4 *)(iVar1 + iVar10 * 0xc);
        uVar3 = *puVar8;
        uVar14 = puVar8[1];
        puVar7[2] = puVar8[2];
        *puVar7 = uVar3;
        puVar7[1] = uVar14;
      }
    }
    if (iVar11 != 0) {
      puVar7 = (undefined4 *)FUN_00334448(iVar12);
      uVar3 = local_54[1];
      *puVar7 = *local_54;
      puVar7[1] = uVar3;
    }
    if (local_7c != 0) {
      puVar7 = (undefined4 *)FUN_0033439e(iVar12);
      *puVar7 = *local_50;
    }
  }
  return iVar12;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
