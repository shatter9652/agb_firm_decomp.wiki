# `FUN_1ffa1c24`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa1c24` |
| Size | `0xc` bytes |
| Kind | leaf |
| Source | [`1ffa1c24_FUN_1ffa1c24.c`](../../../src/agb_arm11_boot/c/1ffa1c24_FUN_1ffa1c24.c) |

## Signature

```c
undefined4 FUN_1ffa1c24(undefined4 param_1,int param_2);
```

## Callers

- `1ffa1b04 FUN_1ffa1b04`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ffa1c24(undefined4 param_1,int param_2)

{
  return *(undefined4 *)(*(int *)(param_2 + 0x8c) + -0xd0);
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
