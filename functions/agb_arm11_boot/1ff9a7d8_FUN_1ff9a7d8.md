# `FUN_1ff9a7d8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9a7d8` |
| Size | `0x34` bytes |
| Kind | regular |
| Source | [`1ff9a7d8_FUN_1ff9a7d8.c`](../../../src/agb_arm11_boot/c/1ff9a7d8_FUN_1ff9a7d8.c) |

## Signature

```c
undefined4 FUN_1ff9a7d8(int param_1,int param_2,int param_3,undefined4 param_4);
```

## Callers

- `1ff9f54c FUN_1ff9f54c`
- `1ff9cbe6 FUN_1ff9cbe6`

## Callees

- `1ff9faec FUN_1ff9faec`
- `1ff9f3bc FUN_1ff9f3bc`

## Decompiled body

```c
undefined4 FUN_1ff9a7d8(int param_1,int param_2,int param_3,undefined4 param_4)

{
  int iVar1;
  undefined4 uStack_18;
  
  uStack_18 = param_4;
  FUN_1ff9faec(&uStack_18,param_1 + 0x58);
  param_1 = param_2 * 4 + param_1;
  iVar1 = *(int *)(param_1 + 0x30);
  if (param_3 <= iVar1) {
    *(int *)(param_1 + 0x30) = iVar1 - param_3;
    FUN_1ff9f3bc(&uStack_18);
    return 1;
  }
  FUN_1ff9f3bc(&uStack_18);
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
