# `FUN_1ffa1f56`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa1f56` |
| Size | `0x36` bytes |
| Kind | regular |
| Source | [`1ffa1f56_FUN_1ffa1f56.c`](../../../src/agb_arm11_boot/c/1ffa1f56_FUN_1ffa1f56.c) |

## Signature

```c
undefined8 FUN_1ffa1f56(int *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `1ffa1fb2 FUN_1ffa1fb2`

## Callees

- `1ffa39e0 FUN_1ffa39e0`
- `1ff9f8c2 FUN_1ff9f8c2`
- `1ffa3772 FUN_1ffa3772`
- `1ffa3972 FUN_1ffa3972`

## Decompiled body

```c
undefined8 FUN_1ffa1f56(int *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4)

{
  undefined4 uVar1;
  undefined4 uStack_18;
  undefined4 uStack_14;
  undefined4 uStack_10;
  
  uStack_18 = param_2;
  uStack_14 = param_3;
  uStack_10 = param_4;
  uVar1 = FUN_1ffa3772(*param_1);
  *(undefined4 *)(*param_1 + 0x20) = uVar1;
  FUN_1ffa3972(&uStack_18,*param_1);
  FUN_1ff9f8c2(*param_1 + 0x24,&uStack_18);
  FUN_1ffa39e0(&uStack_18,*param_1);
  FUN_1ff9f8c2(*param_1 + 0x30,&uStack_18);
  return CONCAT44(uStack_18,param_1);
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
