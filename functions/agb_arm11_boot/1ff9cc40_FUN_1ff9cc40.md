# `FUN_1ff9cc40`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9cc40` |
| Size | `0x34` bytes |
| Kind | regular |
| Source | [`1ff9cc40_FUN_1ff9cc40.c`](../../../src/agb_arm11_boot/c/1ff9cc40_FUN_1ff9cc40.c) |

## Signature

```c
void FUN_1ff9cc40(int param_1);
```

## Callers

- `1ff98c5c FUN_1ff98c5c`
- `1ff9c8ec FUN_1ff9c8ec`

## Callees

- `1ff9efd8 FUN_1ff9efd8`
- `1ff9f55c FUN_1ff9f55c`
- `1ff9f41e FUN_1ff9f41e`
- `1ff9af76 FUN_1ff9af76`
- `1ff9f4f0 FUN_1ff9f4f0`
- `1ff9f5c4 FUN_1ff9f5c4`
- `1ff9b0f0 FUN_1ff9b0f0`

## Referenced data

- `1ff9cc74 undefined4`
- `1ff9cc78 undefined4`

## Decompiled body

```c
void FUN_1ff9cc40(int param_1)

{
  FUN_1ff9af76();
  FUN_1ff9f41e(DAT_1ff9cc74,param_1 + 0x14);
  FUN_1ff9f55c(DAT_1ff9cc78);
  FUN_1ff9b0f0(param_1);
  FUN_1ff9efd8(1,param_1 + 0x24);
  FUN_1ff9f5c4(DAT_1ff9cc78);
  FUN_1ff9f4f0();
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
