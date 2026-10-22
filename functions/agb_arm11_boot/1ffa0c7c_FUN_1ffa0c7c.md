# `FUN_1ffa0c7c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa0c7c` |
| Size | `0x20` bytes |
| Kind | regular |
| Source | [`1ffa0c7c_FUN_1ffa0c7c.c`](../../../src/agb_arm11_boot/c/1ffa0c7c_FUN_1ffa0c7c.c) |

## Signature

```c
void FUN_1ffa0c7c(int param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `1ff9e8d8 FUN_1ff9e8d8`
- `1ff9f55c FUN_1ff9f55c`

## Callees

- `1ffa11d0 FUN_1ffa11d0`
- `1ff9c4d8 FUN_1ff9c4d8`

## Decompiled body

```c
void FUN_1ffa0c7c(int param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4)

{
  int iVar1;
  undefined4 uStack_10;
  
  uStack_10 = param_4;
  if ((*(int *)(param_1 + 8) < 2) || (iVar1 = FUN_1ffa11d0(param_1 + 8,&uStack_10), iVar1 == 0)) {
    FUN_1ff9c4d8(param_1);
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
