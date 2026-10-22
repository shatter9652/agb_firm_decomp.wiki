# `FUN_1ff9e9d8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9e9d8` |
| Size | `0x1c` bytes |
| Kind | regular |
| Source | [`1ff9e9d8_FUN_1ff9e9d8.c`](../../../src/agb_arm11_boot/c/1ff9e9d8_FUN_1ff9e9d8.c) |

## Signature

```c
void FUN_1ff9e9d8(undefined4 *param_1,undefined4 param_2,undefined4 *param_3);
```

## Callers

- `1ffa1378 FUN_1ffa1378`
- `1ff9b6dc FUN_1ff9b6dc`
- `1ffa0a90 FUN_1ffa0a90`

## Callees

- `1ff9fb90 FUN_1ff9fb90`
- `1ff9f468 FUN_1ff9f468`

## Referenced data

- `1ff9e9f4 undefined4`

## Decompiled body

```c
void FUN_1ff9e9d8(undefined4 *param_1,undefined4 param_2,undefined4 *param_3)

{
  undefined4 uVar1;
  undefined4 uVar2;
  
  uVar2 = *param_3;
  uVar1 = FUN_1ff9f468(param_2,param_3);
  *param_1 = uVar1;
  FUN_1ff9fb90(DAT_1ff9e9f4,uVar2);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
