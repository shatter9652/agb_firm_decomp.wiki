# `FUN_1ff9b6dc`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9b6dc` |
| Size | `0x48` bytes |
| Kind | regular |
| Source | [`1ff9b6dc_FUN_1ff9b6dc.c`](../../../src/agb_arm11_boot/c/1ff9b6dc_FUN_1ff9b6dc.c) |

## Signature

```c
undefined8 FUN_1ff9b6dc(int *param_1,undefined4 *param_2,undefined4 *param_3,undefined4 param_4);
```

## Callers

- `1ff9b42c FUN_1ff9b42c`

## Callees

- `1ff9e9f8 FUN_1ff9e9f8`
- `1ff9e9d8 FUN_1ff9e9d8`

## Decompiled body

```c
undefined8 FUN_1ff9b6dc(int *param_1,undefined4 *param_2,undefined4 *param_3,undefined4 param_4)

{
  undefined4 uVar1;
  undefined4 *local_20;
  undefined4 *local_1c;
  undefined4 uStack_18;
  
  local_20 = param_2;
  local_1c = param_3;
  uStack_18 = param_4;
  FUN_1ff9e9f8(&local_1c,param_1 + 2);
  local_20 = (undefined4 *)param_1[3];
  uVar1 = 0;
  do {
    if (local_20 == local_1c) {
LAB_1ff9b720:
      return CONCAT44(local_20,uVar1);
    }
    if ((undefined4 *)local_20[2] == param_2) {
      FUN_1ff9e9d8(&uStack_18,param_1 + 2,&local_20);
      uVar1 = 1;
      (**(code **)(*param_1 + 0x28))(param_1,param_2);
      goto LAB_1ff9b720;
    }
    local_20 = (undefined4 *)*local_20;
  } while( true );
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
