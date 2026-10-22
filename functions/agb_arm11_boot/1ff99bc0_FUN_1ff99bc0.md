# `FUN_1ff99bc0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff99bc0` |
| Size | `0x70` bytes |
| Kind | regular |
| Source | [`1ff99bc0_FUN_1ff99bc0.c`](../../../src/agb_arm11_boot/c/1ff99bc0_FUN_1ff99bc0.c) |

## Signature

```c
int FUN_1ff99bc0(int param_1,int param_2,int param_3,undefined4 param_4,undefined4 param_5,undefined4 param_6,undefined4 param_7);
```

## Callers

- `1ff98d24 FUN_1ff98d24`

## Callees

- `1ff9d5a4 FUN_1ff9d5a4`
- `1ff9f3ca FUN_1ff9f3ca`
- `1ff9d410 FUN_1ff9d410`
- `1ff99ad8 FUN_1ff99ad8`
- `1ff9faec FUN_1ff9faec`
- `1ff9f3bc FUN_1ff9f3bc`

## Referenced data

- `1ff99c30 undefined4`

## Decompiled body

```c
int FUN_1ff99bc0(int param_1,int param_2,int param_3,undefined4 param_4,undefined4 param_5,
                undefined4 param_6,undefined4 param_7)

{
  int iVar1;
  undefined1 auStack_2c [8];
  int iStack_24;
  int iStack_20;
  int iStack_1c;
  undefined4 local_18;
  
  iStack_24 = param_1;
  iStack_20 = param_2;
  iStack_1c = param_3;
  local_18 = param_4;
  FUN_1ff9faec(auStack_2c,param_1 + 0x400);
  if (param_3 - 0x20U < 0x60) {
    FUN_1ff9d410(param_2);
    *(int *)(param_2 + 0x1c) = param_3;
    if (param_2 == 0) {
      iVar1 = 0;
    }
    else {
      iVar1 = param_2 + 0x14;
    }
    iVar1 = FUN_1ff99ad8(param_1,iVar1,param_3,local_18,param_5,param_6,param_7);
    if (iVar1 < 0) {
      FUN_1ff9d5a4(param_2);
    }
    FUN_1ff9f3bc(auStack_2c);
  }
  else {
    iVar1 = FUN_1ff9f3ca(DAT_1ff99c30);
    FUN_1ff9f3bc(auStack_2c);
  }
  return iVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
