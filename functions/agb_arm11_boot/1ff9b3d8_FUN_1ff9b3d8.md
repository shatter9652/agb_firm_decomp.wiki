# `FUN_1ff9b3d8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9b3d8` |
| Size | `0x8` bytes |
| Kind | leaf |
| Source | [`1ff9b3d8_FUN_1ff9b3d8.c`](../../../src/agb_arm11_boot/c/1ff9b3d8_FUN_1ff9b3d8.c) |

## Signature

```c
void FUN_1ff9b3d8(int *param_1,int param_2);
```

## Callers

- `1ff99ed4 FUN_1ff99ed4`
- `1ff9aae0 FUN_1ff9aae0`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ff9b3d8(int *param_1,int param_2)

{
  *param_1 = *(int *)(param_2 + 4) + 4;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
