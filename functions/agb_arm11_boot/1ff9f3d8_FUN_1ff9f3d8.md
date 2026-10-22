# `FUN_1ff9f3d8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9f3d8` |
| Size | `0x1c` bytes |
| Kind | leaf |
| Source | [`1ff9f3d8_FUN_1ff9f3d8.c`](../../../src/agb_arm11_boot/c/1ff9f3d8_FUN_1ff9f3d8.c) |

## Signature

```c
void FUN_1ff9f3d8(int param_1);
```

## Callers

- `1ff98afc FUN_1ff98afc`
- `1ff99ad8 FUN_1ff99ad8`

## Callees

_Leaf: no resolved direct calls._

## Referenced data

- `1ff9f3f4 undefined4`

## Decompiled body

```c
void FUN_1ff9f3d8(int param_1)

{
  *(int *)(((int)(((uint)(param_1 >> 0x1f) >> 0x1b) + param_1) >> 5) * 4 + DAT_1ff9f3f4) =
       1 << (param_1 % 0x20 & 0xffU);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
