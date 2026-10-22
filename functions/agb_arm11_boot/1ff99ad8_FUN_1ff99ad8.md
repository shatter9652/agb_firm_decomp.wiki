# `FUN_1ff99ad8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff99ad8` |
| Size | `0x54` bytes |
| Kind | regular |
| Source | [`1ff99ad8_FUN_1ff99ad8.c`](../../../src/agb_arm11_boot/c/1ff99ad8_FUN_1ff99ad8.c) |

## Signature

```c
undefined4 FUN_1ff99ad8(int param_1,int param_2,int param_3,undefined4 param_4,uint param_5,undefined4 param_6,undefined4 param_7);
```

## Callers

- `1ff99bc0 FUN_1ff99bc0`
- `1ff9c85c FUN_1ff9c85c`

## Callees

- `1ff9af42 FUN_1ff9af42`
- `1ff9f3ca FUN_1ff9f3ca`
- `1ff9af16 FUN_1ff9af16`
- `1ff9f3d8 FUN_1ff9f3d8`

## Referenced data

- `1ff99b2c undefined4`

## Decompiled body

```c
undefined4
FUN_1ff99ad8(int param_1,int param_2,int param_3,undefined4 param_4,uint param_5,undefined4 param_6,
            undefined4 param_7)

{
  undefined4 uVar1;
  
  param_1 = param_3 * 8 + -0x100 + param_1;
  uVar1 = DAT_1ff99b2c;
  if (param_5 < 0xf) {
    if (*(int *)(param_1 + 0x100) == 0) {
      *(char *)(param_1 + 0x104) = (char)param_6;
      *(int *)(param_1 + 0x100) = param_2;
      *(undefined1 *)(param_1 + 0x105) = 0;
      FUN_1ff9af42(param_3,param_7,param_6,param_7,param_4);
      FUN_1ff9f3d8(param_3);
      FUN_1ff9af16(param_3,param_4,param_5);
      return 0;
    }
    uVar1 = 0x3f0;
  }
  uVar1 = FUN_1ff9f3ca(uVar1);
  return uVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
