# `FUN_1ff9efd8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9efd8` |
| Size | `0x10` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9efd8_FUN_1ff9efd8.c`](../../../src/agb_arm11_boot/c/1ff9efd8_FUN_1ff9efd8.c) |

## Signature

```c
void FUN_1ff9efd8(int param_1);
```

## Callers

- `1ff9cc40 FUN_1ff9cc40`
- `1ff9c8ec FUN_1ff9c8ec`

## Callees

- `1ff9a930 FUN_1ff9a930`

## Referenced data

- `1ff9efe8 undefined4`

## Decompiled body

```c
void FUN_1ff9efd8(int param_1)

{
  FUN_1ff9a930(param_1 * 0x14 + DAT_1ff9efe8);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
