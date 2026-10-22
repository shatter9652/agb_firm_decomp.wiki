# `FUN_1ff9ca2c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9ca2c` |
| Size | `0xa8` bytes |
| Kind | regular |
| Source | [`1ff9ca2c_FUN_1ff9ca2c.c`](../../../src/agb_arm11_boot/c/1ff9ca2c_FUN_1ff9ca2c.c) |

## Signature

```c
undefined8 FUN_1ff9ca2c(int param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `1ff97cec FUN_1ff97cec`

## Callees

- `1ff9cec4 FUN_1ff9cec4`
- `1ff9f2d0 FUN_1ff9f2d0`
- `1ff9ce88 FUN_1ff9ce88`
- `1ff9a414 FUN_1ff9a414`
- `1ffa5018 FUN_1ffa5018`
- `1ff9faec FUN_1ff9faec`
- `1ff9ce9c FUN_1ff9ce9c`
- `1ff99cd4 FUN_1ff99cd4`
- `1ff9f3bc FUN_1ff9f3bc`

## Referenced data

- `1ff9cad4 undefined4`
- `1ff9cad8 undefined4`
- `1ff9cadc undefined4`
- `1ff9cae0 undefined4`

## Decompiled body

```c
undefined8 FUN_1ff9ca2c(int param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4)

{
  int iVar1;
  undefined4 uVar2;
  undefined4 uVar3;
  undefined4 uStack_1c;
  undefined4 uStack_18;
  
  uVar3 = param_2;
  uStack_1c = param_3;
  uStack_18 = param_4;
  FUN_1ff9faec(&uStack_1c,DAT_1ff9cad4);
  uVar2 = DAT_1ff9cae0;
  iVar1 = DAT_1ff9cad4;
  if (param_1 != 1) {
    if (param_1 == 2) {
      *(undefined4 *)(DAT_1ff9cad4 + -0x14) = 2;
      uVar2 = FUN_1ff9f2d0();
      *(undefined4 *)(iVar1 + -0x10) = uVar2;
      FUN_1ff9a414(DAT_1ff9cadc);
      FUN_1ff9ce88(6);
    }
    else {
      if (param_1 == 4) {
        FUN_1ff9ce9c(DAT_1ff9cae0,0x300000,0x4300000,0x80000000,0);
        FUN_1ff9ce9c(uVar2,0x8000000,0xfe00000,0x80000000,0);
        uVar3 = 0;
        FUN_1ff9ce9c(uVar2,0xf0000000,0xf8000000,0x80000000);
        FUN_1ff9cec4();
        FUN_1ff99cd4();
        FUN_1ffa5018();
        uVar2 = 0;
        goto LAB_1ff9caca;
      }
      uVar2 = DAT_1ff9cad8;
      if (param_1 != 5) goto LAB_1ff9caca;
      *(undefined4 *)(DAT_1ff9cad4 + -0xc) = param_2;
      *(undefined4 *)(iVar1 + -0x14) = 5;
      uVar2 = FUN_1ff9f2d0();
      *(undefined4 *)(iVar1 + -0x10) = uVar2;
      FUN_1ff9ce88(6);
    }
  }
  uVar2 = 0;
LAB_1ff9caca:
  FUN_1ff9f3bc(&uStack_1c);
  return CONCAT44(uVar3,uVar2);
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
