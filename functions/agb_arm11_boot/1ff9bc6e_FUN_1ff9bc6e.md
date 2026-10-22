# `FUN_1ff9bc6e`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9bc6e` |
| Size | `0x12` bytes |
| Kind | leaf |
| Source | [`1ff9bc6e_FUN_1ff9bc6e.c`](../../../src/agb_arm11_boot/c/1ff9bc6e_FUN_1ff9bc6e.c) |

## Signature

```c
void FUN_1ff9bc6e(int param_1,uint param_2);
```

## Callers

- `1ff9af16 FUN_1ff9af16`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ff9bc6e(int param_1,uint param_2)

{
  *(byte *)(param_1 + -0x10800) = (byte)(1 << (param_2 & 0xff)) | *(byte *)(param_1 + -0x10800);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
