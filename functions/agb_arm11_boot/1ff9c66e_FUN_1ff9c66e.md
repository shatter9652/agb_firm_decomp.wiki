# `FUN_1ff9c66e`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9c66e` |
| Size | `0x20` bytes |
| Kind | regular |
| Source | [`1ff9c66e_FUN_1ff9c66e.c`](../../../src/agb_arm11_boot/c/1ff9c66e_FUN_1ff9c66e.c) |

## Signature

```c
void FUN_1ff9c66e(int param_1,int param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `1ff9c250 FUN_1ff9c250`

## Callees

- `1ff9faec FUN_1ff9faec`
- `1ff9f3bc FUN_1ff9f3bc`

## Decompiled body

```c
void FUN_1ff9c66e(int param_1,int param_2,undefined4 param_3,undefined4 param_4)

{
  undefined4 uStack_18;
  
  uStack_18 = param_4;
  FUN_1ff9faec(&uStack_18,param_1 + 0x58);
  *(undefined4 *)(param_2 * 4 + param_1 + 8) = param_3;
  FUN_1ff9f3bc(&uStack_18);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
