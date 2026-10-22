# `FUN_1ff9e6ec`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9e6ec` |
| Size | `0x1c` bytes |
| Kind | regular |
| Source | [`1ff9e6ec_FUN_1ff9e6ec.c`](../../../src/agb_arm11_boot/c/1ff9e6ec_FUN_1ff9e6ec.c) |

## Signature

```c
void FUN_1ff9e6ec(undefined4 *param_1,undefined4 param_2,undefined4 *param_3);
```

## Callers

- `1ffa0f44 FUN_1ffa0f44`
- `1ffa03cc FUN_1ffa03cc`

## Callees

- `1ff9fb90 FUN_1ff9fb90`
- `1ff9f468 FUN_1ff9f468`

## Referenced data

- `1ff9e708 undefined4`

## Decompiled body

```c
void FUN_1ff9e6ec(undefined4 *param_1,undefined4 param_2,undefined4 *param_3)

{
  undefined4 uVar1;
  undefined4 uVar2;
  
  uVar2 = *param_3;
  uVar1 = FUN_1ff9f468(param_2,param_3);
  *param_1 = uVar1;
  FUN_1ff9fb90(DAT_1ff9e708,uVar2);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
