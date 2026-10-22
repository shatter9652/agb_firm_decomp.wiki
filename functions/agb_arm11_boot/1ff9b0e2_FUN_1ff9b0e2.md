# `FUN_1ff9b0e2`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9b0e2` |
| Size | `0xe` bytes |
| Kind | leaf |
| Source | [`1ff9b0e2_FUN_1ff9b0e2.c`](../../../src/agb_arm11_boot/c/1ff9b0e2_FUN_1ff9b0e2.c) |

## Signature

```c
uint FUN_1ff9b0e2(undefined4 param_1,int param_2);
```

## Callers

- `1ff99d50 FUN_1ff99d50`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
uint FUN_1ff9b0e2(undefined4 param_1,int param_2)

{
  return (*(uint *)(*(int *)(param_2 + 0x8c) + -0xcc) & 0x3f) >> 5;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
