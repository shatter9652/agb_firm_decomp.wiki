# `FUN_1ff9b3d0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9b3d0` |
| Size | `0x8` bytes |
| Kind | leaf |
| Source | [`1ff9b3d0_FUN_1ff9b3d0.c`](../../../src/agb_arm11_boot/c/1ff9b3d0_FUN_1ff9b3d0.c) |

## Signature

```c
undefined4 FUN_1ff9b3d0(int param_1,int param_2);
```

## Callers

- `1ff9c250 FUN_1ff9c250`
- `1ff9b130 FUN_1ff9b130`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ff9b3d0(int param_1,int param_2)

{
  return *(undefined4 *)(param_2 * 4 + param_1 + 8);
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
