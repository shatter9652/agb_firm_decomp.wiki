# `FUN_1ff9cc14`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9cc14` |
| Size | `0x2c` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9cc14_FUN_1ff9cc14.c`](../../../src/agb_arm11_boot/c/1ff9cc14_FUN_1ff9cc14.c) |

## Signature

```c
undefined4 FUN_1ff9cc14(undefined4 *param_1,undefined4 *param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `1ff98ca8 FUN_1ff98ca8`

## Callees

- `1ff9e488 FUN_1ff9e488`

## Decompiled body

```c
undefined4
FUN_1ff9cc14(undefined4 *param_1,undefined4 *param_2,undefined4 param_3,undefined4 param_4)

{
  *param_1 = *param_2;
  param_1[1] = param_2[1];
  if (param_1[1] != 0) {
    FUN_1ff9e488(param_1 + 2,param_3,param_1[1],param_4,param_4);
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
