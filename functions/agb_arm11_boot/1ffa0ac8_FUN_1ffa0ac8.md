# `FUN_1ffa0ac8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa0ac8` |
| Size | `0x20` bytes |
| Kind | regular |
| Source | [`1ffa0ac8_FUN_1ffa0ac8.c`](../../../src/agb_arm11_boot/c/1ffa0ac8_FUN_1ffa0ac8.c) |

## Signature

```c
void FUN_1ffa0ac8(undefined4 param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `1ff9c008 FUN_1ff9c008`

## Callees

- `1ff9e9f8 FUN_1ff9e9f8`
- `1ff9f454 FUN_1ff9f454`
- `1ff9e868 FUN_1ff9e868`

## Decompiled body

```c
void FUN_1ffa0ac8(undefined4 param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4)

{
  int iVar1;
  undefined4 local_10;
  
  local_10 = param_4;
  FUN_1ff9e9f8(&local_10,param_1);
  iVar1 = FUN_1ff9e868();
  *(undefined4 *)(iVar1 + 8) = param_2;
  FUN_1ff9f454(param_1,local_10,iVar1);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
