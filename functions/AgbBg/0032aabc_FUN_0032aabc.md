# `FUN_0032aabc`

| | |
|---|---|
| Module | [`AgbBg`](../../processes/AgbBg.md) |
| Address | `0032aabc` |
| Size | `0xea` bytes |
| Kind | regular |
| Source | [`0032aabc_FUN_0032aabc.c`](../../../src/AgbBg/c/0032aabc_FUN_0032aabc.c) |

## Signature

```c
void FUN_0032aabc(byte *param_1,int param_2,undefined4 param_3,undefined4 param_4,undefined4 param_5);
```

## Callers

- `0032991c FUN_0032991c`

## Callees

- `0032cf30 FUN_0032cf30`
- `0032cf14 FUN_0032cf14`
- `00331d3a FUN_00331d3a`
- `00331c80 FUN_00331c80`
- `00331d68 FUN_00331d68`
- `0032cf22 FUN_0032cf22`
- `0032cf08 FUN_0032cf08`

## Referenced data

- `0032aba8 undefined4`

## Decompiled body

```c
void FUN_0032aabc(byte *param_1,int param_2,undefined4 param_3,undefined4 param_4,undefined4 param_5
                 )

{
  short sVar1;
  int iVar2;
  uint uVar3;
  undefined4 uVar4;
  int iVar5;
  undefined1 auStack_38 [20];
  byte *pbStack_24;
  int iStack_20;
  undefined4 uStack_1c;
  undefined4 local_18;
  
  pbStack_24 = param_1;
  iStack_20 = param_2;
  uStack_1c = param_3;
  local_18 = param_4;
  if (((int)((uint)*param_1 << 0x1c) < 0) && (iVar5 = *(int *)(param_1 + 0x3c), iVar5 != 0)) {
    *(char *)(iVar5 + 8) = (char)param_3;
    *(char *)(iVar5 + 9) = (char)param_4;
  }
  else {
    iVar5 = FUN_00331d3a(*(undefined4 *)(param_2 + 0x20),*(undefined2 *)(param_1 + 2),param_3,
                         auStack_38);
    if (iVar5 == 0) {
      return;
    }
    iVar5 = FUN_00331d68((uint)*(byte *)(param_2 + 4) + (uint)param_1[0x12],DAT_0032aba8,param_1);
    if (iVar5 == 0) {
      return;
    }
    uVar4 = param_5;
    if ((int)((uint)*param_1 << 0x1c) < 0) {
      uVar4 = 0xffffffff;
    }
    iVar2 = FUN_00331c80(iVar5,param_3,local_18,uVar4,*(undefined4 *)(param_2 + 0x20),auStack_38);
    if (iVar2 == 0) {
      *(undefined1 *)(iVar5 + 0x22) = 0;
      FUN_0032cf08(iVar5);
      return;
    }
    *(undefined4 *)(iVar5 + 0x44) = *(undefined4 *)(param_1 + 0x3c);
    *(int *)(param_1 + 0x3c) = iVar5;
  }
  if (param_1[0xe] != 0xff) {
    FUN_0032cf30(iVar5);
  }
  if (param_1[0xf] != 0xff) {
    FUN_0032cf22(iVar5);
  }
  if (param_1[0x10] != 0xff) {
    *(byte *)(iVar5 + 0x1d) = param_1[0x10];
  }
  if (param_1[0x11] != 0xff) {
    FUN_0032cf14(iVar5);
  }
  sVar1 = *(short *)(param_1 + 0x16);
  *(short *)(iVar5 + 0x32) = sVar1;
  if ((int)((uint)*param_1 << 0x1a) < 0) {
    *(ushort *)(iVar5 + 0x32) = sVar1 + ((ushort)param_1[0x14] - (short)param_3) * 0x40;
  }
  uVar3 = (uint)param_1[0x15];
  if (uVar3 == 0) {
    *(undefined4 *)(iVar5 + 0x18) = param_5;
    *(byte *)(iVar5 + 3) = *(byte *)(iVar5 + 3) & 0xfb;
  }
  else {
    iVar2 = (int)*(short *)(iVar5 + 0x32);
    if (iVar2 < 0) {
      iVar2 = -iVar2;
    }
    *(int *)(iVar5 + 0x18) = (int)(uVar3 * uVar3 * iVar2) >> 0xb;
  }
  *(undefined4 *)(iVar5 + 0x14) = 0;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
