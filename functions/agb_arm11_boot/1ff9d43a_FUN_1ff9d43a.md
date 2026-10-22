# `FUN_1ff9d43a`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9d43a` |
| Size | `0x146` bytes |
| Kind | regular |
| Source | [`1ff9d43a_FUN_1ff9d43a.c`](../../../src/agb_arm11_boot/c/1ff9d43a_FUN_1ff9d43a.c) |

## Signature

```c
void FUN_1ff9d43a(undefined4 *param_1,int param_2,int param_3);
```

## Callers

- `1ff99654 FUN_1ff99654`
- `1ff9a434 FUN_1ff9a434`

## Callees

- `1ff9e7e8 FUN_1ff9e7e8`
- `1ff9f718 FUN_1ff9f718`
- `1ff9f678 FUN_1ff9f678`
- `1ff9f50c FUN_1ff9f50c`
- `1ff9f95c FUN_1ff9f95c`
- `1ff9f6fe FUN_1ff9f6fe`
- `1ff9f696 FUN_1ff9f696`

## Decompiled body

```c
void FUN_1ff9d43a(undefined4 *param_1,int param_2,int param_3)

{
  int iVar1;
  int iVar2;
  int iVar3;
  undefined1 auStack_4c [4];
  int local_48;
  int local_44;
  int local_40;
  undefined4 local_3c;
  undefined4 local_38;
  undefined4 local_34;
  undefined1 auStack_30 [16];
  undefined4 *local_20;
  int iStack_1c;
  int iStack_18;
  
  iVar2 = (int)*(short *)(param_3 + 2);
  iVar3 = (int)*(short *)(param_3 + 4);
  local_48 = *(short *)(param_3 + 6) - iVar2;
  local_44 = *(short *)(param_3 + 8) - iVar3;
  local_20 = param_1;
  iStack_1c = param_2;
  iStack_18 = param_3;
  FUN_1ff9e7e8(param_1,0);
  if (((0 < iVar2) || (0 < iVar3)) && (local_48 != 0 || local_44 != 0)) {
    if ((iVar2 < 1) || (iVar2 == iVar3)) {
      iVar2 = FUN_1ff9f95c(param_2,iVar3);
      if (0 < iVar2) {
        FUN_1ff9f6fe(local_20,iVar3);
        FUN_1ff9f6fe(local_20,local_44);
        FUN_1ff9f50c(local_20,iVar2 + -1);
        FUN_1ff9f6fe(local_20,iVar3);
        param_2 = param_2 - iVar2 * iVar3;
      }
    }
    else {
      if (iVar3 < 1) {
        iVar3 = FUN_1ff9f95c(param_2,iVar2);
        if (iVar3 < 1) goto LAB_1ff9d56e;
        FUN_1ff9f6fe(local_20,iVar2);
        FUN_1ff9f6fe(local_20,local_48);
        FUN_1ff9f50c(local_20,iVar3 + -1);
        FUN_1ff9f6fe(local_20,iVar2);
      }
      else {
        iVar1 = FUN_1ff9f95c(param_2,iVar3);
        local_40 = FUN_1ff9f95c(iVar3,iVar2);
        local_3c = 0;
        local_38 = 0;
        local_34 = 0;
        FUN_1ff9f6fe(&local_3c,iVar2);
        FUN_1ff9f6fe(&local_3c,local_48);
        FUN_1ff9f50c(&local_3c,local_40 + -1);
        FUN_1ff9f6fe(&local_3c,iVar2);
        if (0 < iVar1) {
          FUN_1ff9f718(local_20,&local_3c);
          FUN_1ff9f6fe(local_20,local_44);
          FUN_1ff9f50c(local_20,iVar1 + -1);
          FUN_1ff9f718(local_20,&local_3c);
          param_2 = param_2 - iVar1 * iVar3;
        }
        iVar3 = FUN_1ff9f95c(param_2,iVar2);
        if (iVar3 < 1) goto LAB_1ff9d56e;
        FUN_1ff9f696(auStack_30,&local_3c,iVar3 + -1);
        FUN_1ff9f678(auStack_4c,auStack_30,iVar2);
        FUN_1ff9f718(local_20,auStack_4c);
      }
      param_2 = param_2 - iVar3 * iVar2;
    }
  }
LAB_1ff9d56e:
  FUN_1ff9f6fe(local_20,param_2);
  *local_20 = 0;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
