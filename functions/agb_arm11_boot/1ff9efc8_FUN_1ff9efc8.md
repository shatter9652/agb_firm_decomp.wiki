# `FUN_1ff9efc8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9efc8` |
| Size | `0xc` bytes |
| Kind | leaf |
| Source | [`1ff9efc8_FUN_1ff9efc8.c`](../../../src/agb_arm11_boot/c/1ff9efc8_FUN_1ff9efc8.c) |

## Signature

```c
void FUN_1ff9efc8(void);
```

## Callers

- `1ff9b7d0 FUN_1ff9b7d0`

## Callees

_Leaf: no resolved direct calls._

## Referenced data

- `1ff9efd4 undefined4`

## Decompiled body

```c
void FUN_1ff9efc8(void)

{
  *(ushort *)(DAT_1ff9efd4 + 4) = *(ushort *)(DAT_1ff9efd4 + 4) & 0xfffd;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
