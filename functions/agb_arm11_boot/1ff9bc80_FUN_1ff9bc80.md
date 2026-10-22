# `FUN_1ff9bc80`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9bc80` |
| Size | `0x1c` bytes |
| Kind | leaf |
| Source | [`1ff9bc80_FUN_1ff9bc80.c`](../../../src/agb_arm11_boot/c/1ff9bc80_FUN_1ff9bc80.c) |

## Signature

```c
void FUN_1ff9bc80(int param_1);
```

## Callers

- `1ff9af32 FUN_1ff9af32`
- `1ff9d78e FUN_1ff9d78e`

## Callees

_Leaf: no resolved direct calls._

## Referenced data

- `1ff9bc9c undefined4`

## Decompiled body

```c
void FUN_1ff9bc80(int param_1)

{
  *(int *)(((int)(((uint)(param_1 >> 0x1f) >> 0x1b) + param_1) >> 5) * 4 + DAT_1ff9bc9c) =
       1 << (param_1 % 0x20 & 0xffU);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
