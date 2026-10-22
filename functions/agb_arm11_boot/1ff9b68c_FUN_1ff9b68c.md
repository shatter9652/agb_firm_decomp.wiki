# `FUN_1ff9b68c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9b68c` |
| Size | `0x4c` bytes |
| Kind | regular |
| Source | [`1ff9b68c_FUN_1ff9b68c.c`](../../../src/agb_arm11_boot/c/1ff9b68c_FUN_1ff9b68c.c) |

## Signature

```c
undefined8 FUN_1ff9b68c(int *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `1ff9b42c FUN_1ff9b42c`

## Callees

- `1ff9e9f8 FUN_1ff9e9f8`
- `1ff9f454 FUN_1ff9f454`
- `1ff9f446 FUN_1ff9f446`

## Referenced data

- `1ff9b6d8 undefined4`

## Decompiled body

```c
undefined8 FUN_1ff9b68c(int *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4)

{
  undefined4 *puVar1;
  undefined4 local_20;
  int *local_1c;
  undefined4 uStack_18;
  
  local_1c = param_1 + 2;
  local_20 = param_2;
  uStack_18 = param_4;
  FUN_1ff9e9f8(&local_20);
  puVar1 = (undefined4 *)FUN_1ff9f446(DAT_1ff9b6d8);
  if ((puVar1 != (undefined4 *)0x0) && (puVar1 != (undefined4 *)0x0)) {
    *puVar1 = 0;
    puVar1[1] = 0;
    puVar1[2] = 0;
  }
  puVar1[2] = param_2;
  FUN_1ff9f454(local_1c,local_20,puVar1);
  (**(code **)(*param_1 + 0x24))(param_1,param_2);
  return CONCAT44(local_20,1);
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
