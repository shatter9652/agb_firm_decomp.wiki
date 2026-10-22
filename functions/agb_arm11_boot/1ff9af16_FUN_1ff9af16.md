# `FUN_1ff9af16`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9af16` |
| Size | `0x1c` bytes |
| Kind | regular |
| Source | [`1ff9af16_FUN_1ff9af16.c`](../../../src/agb_arm11_boot/c/1ff9af16_FUN_1ff9af16.c) |

## Signature

```c
void FUN_1ff9af16(undefined4 param_1,undefined4 param_2,undefined4 param_3);
```

## Callers

- `1ff99ad8 FUN_1ff99ad8`

## Callees

- `1ff9e128 FUN_1ff9e128`
- `1ff9f39a FUN_1ff9f39a`
- `1ff9bc6e FUN_1ff9bc6e`

## Decompiled body

```c
void FUN_1ff9af16(undefined4 param_1,undefined4 param_2,undefined4 param_3)

{
  FUN_1ff9f39a(param_1,param_3,param_3,param_2);
  FUN_1ff9bc6e(param_1,param_2);
  FUN_1ff9e128(param_1);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
