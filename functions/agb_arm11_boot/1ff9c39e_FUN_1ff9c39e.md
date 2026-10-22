# `FUN_1ff9c39e`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9c39e` |
| Size | `0x1c` bytes |
| Kind | regular |
| Source | [`1ff9c39e_FUN_1ff9c39e.c`](../../../src/agb_arm11_boot/c/1ff9c39e_FUN_1ff9c39e.c) |

## Signature

```c
undefined4 FUN_1ff9c39e(int param_1,undefined4 param_2,undefined4 param_3);
```

## Callers

- `1ff9a434 FUN_1ff9a434`

## Callees

- `1ff9eddc FUN_1ff9eddc`
- `1ff9f95c FUN_1ff9f95c`

## Decompiled body

```c
undefined4 FUN_1ff9c39e(int param_1,undefined4 param_2,undefined4 param_3)

{
  undefined4 uVar1;
  int extraout_r1;
  
  uVar1 = FUN_1ff9eddc(*(undefined4 *)(param_1 + 8),param_2,param_3,param_2);
  FUN_1ff9f95c(uVar1,param_2);
  if (extraout_r1 != 0) {
    return 0;
  }
  return 1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
