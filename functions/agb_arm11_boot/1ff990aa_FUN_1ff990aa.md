# `FUN_1ff990aa`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff990aa` |
| Size | `0x10` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff990aa_FUN_1ff990aa.c`](../../../src/agb_arm11_boot/c/1ff990aa_FUN_1ff990aa.c) |

## Signature

```c
void FUN_1ff990aa(int param_1,undefined4 param_2);
```

## Callers

- `1ff987d8 FUN_1ff987d8`

## Callees

- `1ff9d410 FUN_1ff9d410`

## Decompiled body

```c
void FUN_1ff990aa(int param_1,undefined4 param_2)

{
  FUN_1ff9d410(param_2);
  *(undefined4 *)(param_1 + 0x10) = param_2;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
