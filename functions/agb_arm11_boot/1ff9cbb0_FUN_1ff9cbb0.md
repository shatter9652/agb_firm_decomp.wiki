# `FUN_1ff9cbb0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9cbb0` |
| Size | `0x36` bytes |
| Kind | regular |
| Source | [`1ff9cbb0_FUN_1ff9cbb0.c`](../../../src/agb_arm11_boot/c/1ff9cbb0_FUN_1ff9cbb0.c) |

## Signature

```c
undefined4 FUN_1ff9cbb0(int param_1,int param_2,int param_3,undefined4 param_4);
```

## Callers

- `1ff98060 FUN_1ff98060`
- `1ff97ec0 FUN_1ff97ec0`
- `1ff97f94 FUN_1ff97f94`
- `1ff981b4 FUN_1ff981b4`
- `1ff98520 FUN_1ff98520`
- `1ff987d8 FUN_1ff987d8`

## Callees

- `1ff9faec FUN_1ff9faec`
- `1ff9f3bc FUN_1ff9f3bc`

## Decompiled body

```c
undefined4 FUN_1ff9cbb0(int param_1,int param_2,int param_3,undefined4 param_4)

{
  undefined4 uStack_18;
  
  uStack_18 = param_4;
  FUN_1ff9faec(&uStack_18,param_1 + 0x58);
  param_1 = param_2 * 4 + param_1;
  param_3 = *(int *)(param_1 + 0x30) + param_3;
  if (param_3 <= *(int *)(param_1 + 8)) {
    *(int *)(param_1 + 0x30) = param_3;
    FUN_1ff9f3bc(&uStack_18);
    return 1;
  }
  FUN_1ff9f3bc(&uStack_18);
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
