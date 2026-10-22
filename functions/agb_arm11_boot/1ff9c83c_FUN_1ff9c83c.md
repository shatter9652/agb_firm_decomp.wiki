# `FUN_1ff9c83c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9c83c` |
| Size | `0x1e` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9c83c_FUN_1ff9c83c.c`](../../../src/agb_arm11_boot/c/1ff9c83c_FUN_1ff9c83c.c) |

## Signature

```c
undefined4 FUN_1ff9c83c(undefined4 param_1,undefined4 *param_2,undefined4 *param_3,undefined4 *param_4,undefined4 param_5);
```

## Callers

- `1ff96db0 FUN_1ff96db0`

## Callees

- `1ffa4f58 FUN_1ffa4f58`

## Decompiled body

```c
undefined4
FUN_1ff9c83c(undefined4 param_1,undefined4 *param_2,undefined4 *param_3,undefined4 *param_4,
            undefined4 param_5)

{
  undefined4 uVar1;
  
  *param_3 = *param_4;
  param_3[1] = param_4[1];
  uVar1 = *param_4;
  FUN_1ffa4f58(uVar1,param_5,param_4[2]);
  *param_2 = uVar1;
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
