# `FUN_1ff9bd2c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9bd2c` |
| Size | `0x7e` bytes |
| Kind | regular |
| Source | [`1ff9bd2c_FUN_1ff9bd2c.c`](../../../src/agb_arm11_boot/c/1ff9bd2c_FUN_1ff9bd2c.c) |

## Signature

```c
undefined8 FUN_1ff9bd2c(int param_1,int param_2,undefined4 param_3);
```

## Callers

- `1ff9aff8 FUN_1ff9aff8`

## Callees

- `1ff9f55c FUN_1ff9f55c`
- `1ffa0830 FUN_1ffa0830`
- `1ff9d9a6 FUN_1ff9d9a6`
- `1ff9f4f0 FUN_1ff9f4f0`
- `1ff9f538 FUN_1ff9f538`
- `1ff9f5c4 FUN_1ff9f5c4`
- `1ff9da08 FUN_1ff9da08`

## Referenced data

- `1ff9bdb0 undefined4`
- `1ff9bdac undefined4`
- `1ff9bdb4 undefined4`

## Decompiled body

```c
undefined8 FUN_1ff9bd2c(int param_1,int param_2,undefined4 param_3)

{
  undefined4 uVar1;
  int iVar2;
  undefined4 uVar3;
  
  uVar1 = DAT_1ff9bdac;
  iVar2 = *DAT_1ff9bdb0;
  if (param_2 == 7) {
    param_2 = 0;
    uVar1 = FUN_1ff9d9a6(param_1,7,0,0,0,0,0);
    *(undefined1 *)(*(int *)(iVar2 + 0x38) + 7) = 0;
  }
  else {
    if (param_2 == 8) {
      uVar3 = 0;
      uVar1 = FUN_1ff9d9a6(param_1,8,0,param_3,0,0,0);
      *(undefined1 *)(*(int *)(iVar2 + 0x38) + 7) = 1;
      return CONCAT44(uVar3,uVar1);
    }
    FUN_1ff9f4f0();
  }
  if (0x10 < *(uint *)(param_1 + 0x34)) {
    FUN_1ff9f55c(DAT_1ff9bdb4);
    FUN_1ff9f538(param_1,0);
    iVar2 = FUN_1ffa0830(param_1);
    if (iVar2 == 0) {
      FUN_1ff9da08(param_1,*(undefined4 *)(param_1 + 0x58));
    }
    FUN_1ff9f5c4(DAT_1ff9bdb4);
  }
  return CONCAT44(param_2,uVar1);
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
