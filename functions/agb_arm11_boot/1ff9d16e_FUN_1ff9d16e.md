# `FUN_1ff9d16e`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9d16e` |
| Size | `0x22` bytes |
| Kind | regular |
| Source | [`1ff9d16e_FUN_1ff9d16e.c`](../../../src/agb_arm11_boot/c/1ff9d16e_FUN_1ff9d16e.c) |

## Signature

```c
void FUN_1ff9d16e(undefined4 param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `1ff9ccc8 FUN_1ff9ccc8`

## Callees

- `1ff9d798 FUN_1ff9d798`
- `1ff9eba4 FUN_1ff9eba4`
- `1ff9eb54 FUN_1ff9eb54`

## Decompiled body

```c
void FUN_1ff9d16e(undefined4 param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4)

{
  undefined4 uStack_10;
  
  uStack_10 = param_4;
  FUN_1ff9eb54(&uStack_10,2,param_1,param_2);
  FUN_1ff9d798(param_1,param_2);
  FUN_1ff9eba4(&uStack_10);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
