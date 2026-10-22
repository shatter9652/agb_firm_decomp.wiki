# `FUN_1ff990bc`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff990bc` |
| Size | `0x6a` bytes |
| Kind | regular |
| Source | [`1ff990bc_FUN_1ff990bc.c`](../../../src/agb_arm11_boot/c/1ff990bc_FUN_1ff990bc.c) |

## Signature

```c
undefined4 FUN_1ff990bc(int param_1,int param_2,undefined4 param_3,int param_4,int param_5);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `1ff9f55c FUN_1ff9f55c`
- `1ff9cf30 FUN_1ff9cf30`
- `1ff9a794 FUN_1ff9a794`
- `1ff9ab5c FUN_1ff9ab5c`
- `1ff9f47a FUN_1ff9f47a`
- `1ff9f5c4 FUN_1ff9f5c4`

## Referenced data

- `1ff99128 undefined4`
- `1ff9912c undefined4`

## Decompiled body

```c
undefined4 FUN_1ff990bc(int param_1,int param_2,undefined4 param_3,int param_4,int param_5)

{
  int iVar1;
  undefined4 uVar2;
  int local_28;
  int iStack_24;
  int local_20;
  undefined4 uStack_1c;
  int iStack_18;
  
  uVar2 = 0;
  iStack_24 = param_1;
  local_20 = param_2;
  uStack_1c = param_3;
  iStack_18 = param_4;
  FUN_1ff9f55c(DAT_1ff99128);
  *(undefined4 *)(local_20 + 0x4c) = param_3;
  param_1 = param_1 + 8;
  iVar1 = FUN_1ff9a794(param_1,local_20);
  if (iVar1 != 0) {
    if (param_5 == 0) {
      iVar1 = FUN_1ff9cf30(&local_28,param_3);
    }
    else {
      iVar1 = FUN_1ff9ab5c(&local_28,param_3,param_4);
    }
    if (iVar1 == 0) {
      FUN_1ff9f47a(param_1,local_20);
      uVar2 = DAT_1ff9912c;
    }
    else if (param_4 <= local_28) {
      FUN_1ff9f47a(param_1,local_20);
    }
  }
  FUN_1ff9f5c4(DAT_1ff99128);
  return uVar2;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
