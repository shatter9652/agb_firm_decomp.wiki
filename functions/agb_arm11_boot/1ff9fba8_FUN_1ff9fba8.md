# `FUN_1ff9fba8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9fba8` |
| Size | `0x26` bytes |
| Kind | regular |
| Source | [`1ff9fba8_FUN_1ff9fba8.c`](../../../src/agb_arm11_boot/c/1ff9fba8_FUN_1ff9fba8.c) |

## Signature

```c
void FUN_1ff9fba8(undefined4 param_1,undefined4 param_2,undefined4 param_3);
```

## Callers

- `1ff9c250 FUN_1ff9c250`

## Callees

- `1ff9f55c FUN_1ff9f55c`
- `1ff9ed40 FUN_1ff9ed40`
- `1ff9f4b0 FUN_1ff9f4b0`
- `1ff9f5c4 FUN_1ff9f5c4`

## Referenced data

- `1ff9fbd0 undefined4`

## Decompiled body

```c
void FUN_1ff9fba8(undefined4 param_1,undefined4 param_2,undefined4 param_3)

{
  FUN_1ff9f55c(DAT_1ff9fbd0);
  FUN_1ff9ed40(param_2,0,param_3);
  FUN_1ff9f4b0(param_2,1);
  FUN_1ff9f5c4(DAT_1ff9fbd0);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
