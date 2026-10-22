# `FUN_0802eafc`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802eafc` |
| Size | `0xe2` bytes |
| Kind | regular |
| Source | [`0802eafc_FUN_0802eafc.c`](../../../src/Process9/c/0802eafc_FUN_0802eafc.c) |

## Signature

```c
int FUN_0802eafc(int param_1,undefined4 param_2,int param_3,int param_4,int param_5);
```

## Callers

- `0802e948 FUN_0802e948`

## Callees

- `0802eae2 FUN_0802eae2`
- `08031222 FUN_08031222`
- `08036718 FUN_08036718`
- `0803148a FUN_0803148a`
- `0802eac8 FUN_0802eac8`
- `0802ebe4 FUN_0802ebe4`

## Referenced data

- `0802ebe0 undefined4`

## Decompiled body

```c
int FUN_0802eafc(int param_1,undefined4 param_2,int param_3,int param_4,int param_5)

{
  ushort uVar1;
  ushort uVar2;
  ushort uVar3;
  undefined4 uVar4;
  undefined4 uVar5;
  int iVar6;
  int local_4c;
  int local_48;
  int local_44;
  int local_40;
  int local_3c;
  int local_38;
  int local_34;
  int iStack_24;
  undefined4 local_20;
  int iStack_1c;
  int iStack_18;
  
  iStack_24 = param_1;
  local_20 = param_2;
  iStack_1c = param_3;
  iStack_18 = param_4;
  FUN_0802eae2(&local_4c,param_2);
  local_40 = local_48;
  local_44 = param_3 + param_4;
  local_48 = param_3 + -0x10;
  local_34 = local_48;
  uVar4 = FUN_0803148a(param_1,local_20);
  iVar6 = local_4c;
  if ((0x13 < (uint)(local_48 - local_4c)) &&
     ((param_5 != 0 || (*(char *)(param_1 + 0x14) != '\0')))) {
    uVar5 = FUN_08036718(&local_4c);
    uVar4 = FUN_08031222(param_1,uVar5,uVar4);
    iVar6 = local_48;
  }
  local_48 = iVar6;
  iVar6 = local_40;
  if ((0x13 < (uint)(local_40 - local_44)) &&
     ((param_5 != 1 || (*(char *)(param_1 + 0x14) != '\0')))) {
    uVar5 = FUN_08036718(&local_44);
    FUN_08031222(param_1,uVar5,uVar4);
    iVar6 = local_44;
  }
  local_44 = iVar6;
  FUN_0802ebe4(param_1 + -0x24,local_48,local_44 - local_48);
  local_3c = local_34;
  local_38 = local_44;
  iVar6 = FUN_0802eac8(&local_3c,DAT_0802ebe0);
  uVar1 = *(ushort *)(iVar6 + 2);
  uVar3 = (ushort)(param_5 << 0xf);
  *(ushort *)(iVar6 + 2) = uVar1 & 0x7fff | uVar3;
  uVar2 = (ushort)((iVar6 - local_48 & 0x7fU) << 8);
  *(ushort *)(iVar6 + 2) = uVar1 & 0xff | uVar3 | uVar2;
  *(ushort *)(iVar6 + 2) = uVar3 | uVar2 | *(ushort *)(param_1 + 0x10) & 0xff;
  FUN_08031222(param_1 + 8,iVar6,*(undefined4 *)(param_1 + 0xc));
  return param_3;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
