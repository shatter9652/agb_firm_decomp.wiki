# `FUN_0033cedc`

| | |
|---|---|
| Module | [`AgbBg`](../../processes/AgbBg.md) |
| Address | `0033cedc` |
| Size | `0xda4` bytes |
| Kind | regular |
| Source | [`0033cedc_FUN_0033cedc.c`](../../../src/AgbBg/c/0033cedc_FUN_0033cedc.c) |

## Signature

```c
void FUN_0033cedc(int param_1,undefined4 param_2,undefined4 param_3);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `0032b9f8 FUN_0032b9f8`
- `0032ada4 FUN_0032ada4`
- `0033bab8 FUN_0033bab8`
- `0033ba8c FUN_0033ba8c`
- `0032af14 FUN_0032af14`
- `0032b084 FUN_0032b084`
- `0032c030 FUN_0032c030`
- `0032bc0e FUN_0032bc0e`
- `0032c5c0 FUN_0032c5c0`
- `0032b530 FUN_0032b530`
- `0033bb18 FUN_0033bb18`
- `0033cd84 FUN_0033cd84`
- `0032b32c FUN_0032b32c`
- `0032b2e0 FUN_0032b2e0`
- `0032bc04 FUN_0032bc04`
- `0032b4ec FUN_0032b4ec`
- `0033b8cc FUN_0033b8cc`
- `0032b4f4 FUN_0032b4f4`
- `0033ba3c FUN_0033ba3c`
- `003353bc FUN_003353bc`
- `0033bc08 FUN_0033bc08`
- `0032ca38 FUN_0032ca38`
- `0032b5a4 FUN_0032b5a4`

## Referenced data

- `0033d45c undefined4`

## Decompiled body

```c
void FUN_0033cedc(int param_1,undefined4 param_2,undefined4 param_3)

{
  char cVar1;
  float *pfVar2;
  int iVar3;
  undefined4 uVar4;
  undefined1 uVar5;
  undefined1 *puVar6;
  float in_s0;
  float in_s1;
  float in_s2;
  float in_s3;
  undefined1 auStack_dc [96];
  float local_7c;
  float local_78;
  float local_74;
  float local_70;
  float local_6c;
  float local_68;
  float local_64;
  float local_60;
  float local_5c;
  float fStack_58;
  undefined1 auStack_54 [32];
  float local_34;
  float local_30;
  float local_2c;
  float local_28;
  float fStack_24;
  
  FUN_0033cd84(param_1,*(undefined1 *)(param_1 + 0x168),*(undefined4 *)(param_1 + 0x164));
  local_74 = in_s0;
  local_70 = in_s1;
  local_6c = in_s2;
  local_68 = in_s3;
  FUN_0032c5c0(param_1);
  local_7c = in_s0;
  local_78 = in_s1;
  FUN_0032b9f8(param_3,*(undefined4 *)(param_1 + 0x16c));
  FUN_0032ca38(param_3,*(undefined4 *)(param_1 + 0x16c),1);
  if ((*(char *)(param_1 + 0xd4) == '\0') ||
     (iVar3 = FUN_003353bc(*(undefined4 *)(param_1 + 0x16c)), iVar3 != 0)) {
    uVar4 = FUN_0032b5a4(param_3,*(undefined4 *)(param_1 + 0x16c),*(undefined4 *)(param_1 + 0x160),
                         param_1 + 0xdc);
    *(undefined4 *)(param_1 + 0xd8) = uVar4;
    *(undefined1 *)(param_1 + 0xd4) = 1;
  }
  FUN_0032b530(param_3,param_1 + 0xdc,*(undefined4 *)(param_1 + 0xd8));
  FUN_0033bc08(param_3,param_1 + 0x80);
  local_30 = (((*(float *)(param_1 + 0x4c) - local_6c) + *(float *)(param_1 + 0x144)) - local_68) +
             *(float *)(param_1 + 0x148);
  local_34 = (((*(float *)(param_1 + 0x48) - local_74) + *(float *)(param_1 + 0x13c)) - local_70) +
             *(float *)(param_1 + 0x140);
  local_28 = (local_78 - local_6c) + *(float *)(param_1 + 0x144);
  local_2c = (local_7c + local_74) - *(float *)(param_1 + 0x13c);
  FUN_0032b4f4(param_3,&local_34,&local_2c);
  uVar4 = FUN_0032b4ec(param_1);
  FUN_0032b32c(param_3,param_1 + 0x14c,uVar4);
  FUN_0032b2e0(param_3);
  FUN_0032c030(&local_34,0xffffffff);
  FUN_0032c030(&local_30,0xffffffff);
  FUN_0032c030(&local_2c,0xffffffff);
  FUN_0032c030(&local_28,0xffffffff);
  uVar4 = FUN_0032b4ec(param_1);
  FUN_0032b32c(param_3,&local_34,uVar4);
  local_64 = DAT_0033d45c;
  local_60 = DAT_0033d45c;
  cVar1 = *(char *)(param_1 + 0x168);
  if (cVar1 == '\x01') {
    puVar6 = *(undefined1 **)(param_1 + 0x164);
    if ((*(uint *)(*(int *)(puVar6 + 4) + 0x30) & 3) == 0) {
      return;
    }
    FUN_0032b9f8(param_3);
    FUN_0032ca38(param_3,*(undefined4 *)(puVar6 + 4),1);
    uVar4 = FUN_0032bc0e(*(undefined4 *)(puVar6 + 4),0);
    FUN_0032bc04(&local_30,uVar4);
    FUN_0033ba8c(&local_5c,&local_64,&local_7c,param_1 + 0x48,&local_74);
    FUN_0032b084(auStack_54,&local_64,&local_30,0);
    uVar4 = FUN_0032b5a4(param_3,*(undefined4 *)(puVar6 + 4),auStack_54,auStack_dc);
    FUN_0032b530(param_3,auStack_dc,uVar4);
    FUN_0032b4f4(param_3,&local_64,&local_5c);
    FUN_0032b2e0(param_3);
    FUN_0033bb18(&local_5c,&local_64,&local_7c,param_1 + 0x48,&local_74);
    FUN_0032af14(auStack_54,&local_64,&local_30,1);
    uVar4 = FUN_0032b5a4(param_3,*(undefined4 *)(puVar6 + 4),auStack_54,auStack_dc);
    FUN_0032b530(param_3,auStack_dc,uVar4);
    FUN_0032b4f4(param_3,&local_64,&local_5c);
    FUN_0032b2e0(param_3);
    FUN_0033bab8(&local_5c,&local_64,&local_7c,param_1 + 0x48,&local_74);
    FUN_0032ada4(auStack_54,&local_64,&local_30,4);
    uVar4 = FUN_0032b5a4(param_3,*(undefined4 *)(puVar6 + 4),auStack_54,auStack_dc);
    FUN_0032b530(param_3,auStack_dc,uVar4);
    FUN_0032b4f4(param_3,&local_64,&local_5c);
    FUN_0032b2e0(param_3);
    FUN_0033ba3c(&local_5c,&local_64,&local_7c,param_1 + 0x48,&local_74);
    uVar5 = 2;
  }
  else {
    if (cVar1 != '\x04') {
      if (cVar1 != '\b') {
        return;
      }
      puVar6 = *(undefined1 **)(param_1 + 0x164);
      if ((*(uint *)(*(int *)(puVar6 + 4) + 0x30) & 3) != 0) {
        FUN_0032b9f8(param_3);
        FUN_0032ca38(param_3,*(undefined4 *)(puVar6 + 4),1);
        local_30 = local_74;
        local_2c = local_6c;
        local_64 = local_74;
        local_60 = local_6c;
        local_5c = local_7c;
        fStack_58 = local_78;
        uVar4 = FUN_0032bc0e(*(undefined4 *)(puVar6 + 4),0);
        FUN_0032bc04(&local_34,uVar4);
        FUN_0032b084(auStack_54,&local_64,&local_34,*puVar6);
        uVar4 = FUN_0032b5a4(param_3,*(undefined4 *)(puVar6 + 4),auStack_54,auStack_dc);
        FUN_0032b530(param_3,auStack_dc,uVar4);
        FUN_0032b4f4(param_3,&local_64,&local_5c);
        FUN_0032b2e0(param_3);
      }
      iVar3 = *(int *)(param_1 + 0x164);
      if ((*(uint *)(*(int *)(iVar3 + 0x34) + 0x30) & 3) != 0) {
        FUN_0032b9f8(param_3);
        FUN_0032ca38(param_3,*(undefined4 *)(iVar3 + 0x34),1);
        local_64 = (*(float *)(param_1 + 0x48) - local_74) - local_70;
        local_2c = local_6c;
        local_60 = local_6c;
        local_5c = local_7c + local_74;
        fStack_24 = local_78;
        fStack_58 = local_78;
        local_30 = local_64;
        local_28 = local_5c;
        uVar4 = FUN_0032bc0e(*(undefined4 *)(iVar3 + 0x34),0);
        FUN_0032bc04(&local_34,uVar4);
        FUN_0032b084(auStack_54,&local_64,&local_34,*(undefined1 *)(iVar3 + 0x30));
        uVar4 = FUN_0032b5a4(param_3,*(undefined4 *)(iVar3 + 0x34),auStack_54,auStack_dc);
        FUN_0032b530(param_3,auStack_dc,uVar4);
        FUN_0032b4f4(param_3,&local_64,&local_5c);
        FUN_0032b2e0(param_3);
      }
      iVar3 = *(int *)(param_1 + 0x164);
      if ((*(uint *)(*(int *)(iVar3 + 0xc) + 0x30) & 3) != 0) {
        FUN_0032b9f8(param_3);
        FUN_0032ca38(param_3,*(undefined4 *)(iVar3 + 0xc),1);
        local_30 = local_70;
        local_2c = local_6c;
        local_64 = local_70;
        local_60 = local_6c;
        local_5c = (*(float *)(param_1 + 0x48) + local_7c) - local_70;
        fStack_24 = local_78;
        fStack_58 = local_78;
        local_28 = local_5c;
        uVar4 = FUN_0032bc0e(*(undefined4 *)(iVar3 + 0xc),0);
        FUN_0032bc04(&local_34,uVar4);
        FUN_0032af14(auStack_54,&local_64,&local_34,*(undefined1 *)(iVar3 + 8));
        uVar4 = FUN_0032b5a4(param_3,*(undefined4 *)(iVar3 + 0xc),auStack_54,auStack_dc);
        FUN_0032b530(param_3,auStack_dc,uVar4);
        FUN_0032b4f4(param_3,&local_64,&local_5c);
        FUN_0032b2e0(param_3);
      }
      iVar3 = *(int *)(param_1 + 0x164);
      if ((*(uint *)(*(int *)(iVar3 + 0x2c) + 0x30) & 3) != 0) {
        FUN_0032b9f8(param_3);
        FUN_0032ca38(param_3,*(undefined4 *)(iVar3 + 0x2c),1);
        local_60 = (*(float *)(param_1 + 0x4c) - local_6c) - local_68;
        local_30 = local_70;
        local_64 = local_70;
        local_5c = (*(float *)(param_1 + 0x48) + local_7c) - local_70;
        fStack_58 = local_78 - local_6c;
        local_2c = local_60;
        local_28 = local_5c;
        fStack_24 = fStack_58;
        uVar4 = FUN_0032bc0e(*(undefined4 *)(iVar3 + 0x2c),0);
        FUN_0032bc04(&local_34,uVar4);
        FUN_0032af14(auStack_54,&local_64,&local_34,*(undefined1 *)(iVar3 + 0x28));
        uVar4 = FUN_0032b5a4(param_3,*(undefined4 *)(iVar3 + 0x2c),auStack_54,auStack_dc);
        FUN_0032b530(param_3,auStack_dc,uVar4);
        FUN_0032b4f4(param_3,&local_64,&local_5c);
        FUN_0032b2e0(param_3);
      }
      iVar3 = *(int *)(param_1 + 0x164);
      if ((*(uint *)(*(int *)(iVar3 + 0x1c) + 0x30) & 3) != 0) {
        FUN_0032b9f8(param_3);
        FUN_0032ca38(param_3,*(undefined4 *)(iVar3 + 0x1c),1);
        local_30 = local_70;
        local_2c = local_68;
        local_64 = local_70;
        local_60 = local_68;
        fStack_58 = (local_78 - *(float *)(param_1 + 0x4c)) + local_68;
        local_5c = (*(float *)(param_1 + 0x48) + local_7c) - local_70;
        local_28 = local_5c;
        fStack_24 = fStack_58;
        uVar4 = FUN_0032bc0e(*(undefined4 *)(iVar3 + 0x1c),0);
        FUN_0032bc04(&local_34,uVar4);
        FUN_0032ada4(auStack_54,&local_64,&local_34,*(undefined1 *)(iVar3 + 0x18));
        uVar4 = FUN_0032b5a4(param_3,*(undefined4 *)(iVar3 + 0x1c),auStack_54,auStack_dc);
        FUN_0032b530(param_3,auStack_dc,uVar4);
        FUN_0032b4f4(param_3,&local_64,&local_5c);
        FUN_0032b2e0(param_3);
      }
      iVar3 = *(int *)(param_1 + 0x164);
      if ((*(uint *)(*(int *)(iVar3 + 0x3c) + 0x30) & 3) != 0) {
        FUN_0032b9f8(param_3);
        FUN_0032ca38(param_3,*(undefined4 *)(iVar3 + 0x3c),1);
        local_64 = (*(float *)(param_1 + 0x48) - local_74) - local_70;
        local_2c = local_68;
        local_60 = local_68;
        fStack_58 = (local_78 - *(float *)(param_1 + 0x4c)) + local_68;
        local_5c = local_7c + local_74;
        local_30 = local_64;
        local_28 = local_5c;
        fStack_24 = fStack_58;
        uVar4 = FUN_0032bc0e(*(undefined4 *)(iVar3 + 0x3c),0);
        FUN_0032bc04(&local_34,uVar4);
        FUN_0032ada4(auStack_54,&local_64,&local_34,*(undefined1 *)(iVar3 + 0x38));
        uVar4 = FUN_0032b5a4(param_3,*(undefined4 *)(iVar3 + 0x3c),auStack_54,auStack_dc);
        FUN_0032b530(param_3,auStack_dc,uVar4);
        FUN_0032b4f4(param_3,&local_64,&local_5c);
        FUN_0032b2e0(param_3);
      }
      iVar3 = *(int *)(param_1 + 0x164);
      if ((*(uint *)(*(int *)(iVar3 + 0x14) + 0x30) & 3) != 0) {
        FUN_0032b9f8(param_3);
        FUN_0032ca38(param_3,*(undefined4 *)(iVar3 + 0x14),1);
        local_30 = local_74;
        local_2c = local_68;
        local_64 = local_74;
        local_60 = local_68;
        fStack_58 = (local_78 - *(float *)(param_1 + 0x4c)) + local_68;
        local_28 = local_7c;
        local_5c = local_7c;
        fStack_24 = fStack_58;
        uVar4 = FUN_0032bc0e(*(undefined4 *)(iVar3 + 0x14),0);
        FUN_0032bc04(&local_34,uVar4);
        FUN_0033b8cc(auStack_54,&local_64,&local_34,*(undefined1 *)(iVar3 + 0x10));
        uVar4 = FUN_0032b5a4(param_3,*(undefined4 *)(iVar3 + 0x14),auStack_54,auStack_dc);
        FUN_0032b530(param_3,auStack_dc,uVar4);
        FUN_0032b4f4(param_3,&local_64,&local_5c);
        FUN_0032b2e0(param_3);
      }
      iVar3 = *(int *)(param_1 + 0x164);
      puVar6 = (undefined1 *)(iVar3 + 0x20);
      if ((*(uint *)(*(int *)(iVar3 + 0x24) + 0x30) & 3) == 0) {
        return;
      }
      FUN_0032b9f8(param_3);
      FUN_0032ca38(param_3,*(undefined4 *)(iVar3 + 0x24),1);
      local_60 = (*(float *)(param_1 + 0x4c) - local_6c) - local_68;
      local_30 = local_74;
      local_64 = local_74;
      fStack_58 = local_78 - local_6c;
      local_28 = local_7c;
      local_5c = local_7c;
      local_2c = local_60;
      fStack_24 = fStack_58;
      uVar4 = FUN_0032bc0e(*(undefined4 *)(iVar3 + 0x24),0);
      FUN_0032bc04(&local_34,uVar4);
      uVar5 = *puVar6;
      pfVar2 = &local_2c;
      goto LAB_0033dc30;
    }
    puVar6 = *(undefined1 **)(param_1 + 0x164);
    if ((*(uint *)(*(int *)(puVar6 + 4) + 0x30) & 3) != 0) {
      FUN_0032b9f8(param_3);
      FUN_0032ca38(param_3,*(undefined4 *)(puVar6 + 4),1);
      FUN_0033ba8c(&local_5c,&local_64,&local_7c,param_1 + 0x48,&local_74);
      uVar4 = FUN_0032bc0e(*(undefined4 *)(puVar6 + 4),0);
      FUN_0032bc04(&local_30,uVar4);
      FUN_0032b084(auStack_54,&local_64,&local_30,*puVar6);
      uVar4 = FUN_0032b5a4(param_3,*(undefined4 *)(puVar6 + 4),auStack_54,auStack_dc);
      FUN_0032b530(param_3,auStack_dc,uVar4);
      FUN_0032b4f4(param_3,&local_64,&local_5c);
      FUN_0032b2e0(param_3);
    }
    iVar3 = *(int *)(param_1 + 0x164);
    if ((*(uint *)(*(int *)(iVar3 + 0xc) + 0x30) & 3) != 0) {
      FUN_0032b9f8(param_3);
      FUN_0032ca38(param_3,*(undefined4 *)(iVar3 + 0xc),1);
      FUN_0033bb18(&local_5c,&local_64,&local_7c,param_1 + 0x48,&local_74);
      uVar4 = FUN_0032bc0e(*(undefined4 *)(iVar3 + 0xc),0);
      FUN_0032bc04(&local_30,uVar4);
      FUN_0032af14(auStack_54,&local_64,&local_30,*(undefined1 *)(iVar3 + 8));
      uVar4 = FUN_0032b5a4(param_3,*(undefined4 *)(iVar3 + 0xc),auStack_54,auStack_dc);
      FUN_0032b530(param_3,auStack_dc,uVar4);
      FUN_0032b4f4(param_3,&local_64,&local_5c);
      FUN_0032b2e0(param_3);
    }
    iVar3 = *(int *)(param_1 + 0x164);
    if ((*(uint *)(*(int *)(iVar3 + 0x1c) + 0x30) & 3) != 0) {
      FUN_0032b9f8(param_3);
      FUN_0032ca38(param_3,*(undefined4 *)(iVar3 + 0x1c),1);
      FUN_0033bab8(&local_5c,&local_64,&local_7c,param_1 + 0x48,&local_74);
      uVar4 = FUN_0032bc0e(*(undefined4 *)(iVar3 + 0x1c),0);
      FUN_0032bc04(&local_30,uVar4);
      FUN_0032ada4(auStack_54,&local_64,&local_30,*(undefined1 *)(iVar3 + 0x18));
      uVar4 = FUN_0032b5a4(param_3,*(undefined4 *)(iVar3 + 0x1c),auStack_54,auStack_dc);
      FUN_0032b530(param_3,auStack_dc,uVar4);
      FUN_0032b4f4(param_3,&local_64,&local_5c);
      FUN_0032b2e0(param_3);
    }
    iVar3 = *(int *)(param_1 + 0x164);
    puVar6 = (undefined1 *)(iVar3 + 0x10);
    if ((*(uint *)(*(int *)(iVar3 + 0x14) + 0x30) & 3) == 0) {
      return;
    }
    FUN_0032b9f8(param_3);
    FUN_0032ca38(param_3,*(undefined4 *)(iVar3 + 0x14),1);
    FUN_0033ba3c(&local_5c,&local_64,&local_7c,param_1 + 0x48,&local_74);
    uVar4 = FUN_0032bc0e(*(undefined4 *)(iVar3 + 0x14),0);
    FUN_0032bc04(&local_30,uVar4);
    uVar5 = *puVar6;
  }
  pfVar2 = &local_28;
LAB_0033dc30:
  FUN_0033b8cc(auStack_54,&local_64,pfVar2 + -2,uVar5);
  uVar4 = FUN_0032b5a4(param_3,*(undefined4 *)(puVar6 + 4),auStack_54,auStack_dc);
  FUN_0032b530(param_3,auStack_dc,uVar4);
  FUN_0032b4f4(param_3,&local_64,&local_5c);
  FUN_0032b2e0(param_3);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
