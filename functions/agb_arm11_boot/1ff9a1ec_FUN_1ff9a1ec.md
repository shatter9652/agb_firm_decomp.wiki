# `FUN_1ff9a1ec`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9a1ec` |
| Size | `0x1e` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9a1ec_FUN_1ff9a1ec.c`](../../../src/agb_arm11_boot/c/1ff9a1ec_FUN_1ff9a1ec.c) |

## Signature

```c
void FUN_1ff9a1ec(undefined4 param_1,undefined4 param_2,int *param_3);
```

## Callers

- `1ff981b4 FUN_1ff981b4`

## Callees

- `1ff9d284 FUN_1ff9d284`

## Decompiled body

```c
void FUN_1ff9a1ec(undefined4 param_1,undefined4 param_2,int *param_3)

{
  undefined1 uVar1;
  
  uVar1 = (**(code **)(*param_3 + 0x1c))(param_3);
  FUN_1ff9d284(param_1,param_2,param_3,uVar1);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
