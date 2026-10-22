# `FUN_1ff9b85e`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9b85e` |
| Size | `0x2a` bytes |
| Kind | regular |
| Source | [`1ff9b85e_FUN_1ff9b85e.c`](../../../src/agb_arm11_boot/c/1ff9b85e_FUN_1ff9b85e.c) |

## Signature

```c
void FUN_1ff9b85e(int param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `1ff9a414 FUN_1ff9a414`

## Callees

- `1ff9efec FUN_1ff9efec`
- `1ff9faec FUN_1ff9faec`
- `1ff9b894 FUN_1ff9b894`
- `1ff9f3bc FUN_1ff9f3bc`

## Decompiled body

```c
void FUN_1ff9b85e(int param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4)

{
  int iVar1;
  undefined4 uStack_10;
  
  uStack_10 = param_4;
  FUN_1ff9faec(&uStack_10,param_1 + 0x520);
  iVar1 = FUN_1ff9efec(param_1);
  FUN_1ff9f3bc(&uStack_10);
  if (iVar1 != 0) {
    FUN_1ff9b894(param_1);
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
