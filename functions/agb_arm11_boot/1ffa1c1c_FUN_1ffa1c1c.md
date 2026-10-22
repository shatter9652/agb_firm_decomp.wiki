# `FUN_1ffa1c1c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa1c1c` |
| Size | `0x8` bytes |
| Kind | leaf |
| Source | [`1ffa1c1c_FUN_1ffa1c1c.c`](../../../src/agb_arm11_boot/c/1ffa1c1c_FUN_1ffa1c1c.c) |

## Signature

```c
undefined4 FUN_1ffa1c1c(int param_1);
```

## Callers

- `1ffa1b04 FUN_1ffa1b04`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ffa1c1c(int param_1)

{
  return *(undefined4 *)(*(int *)(param_1 + 0x88) + 0x48);
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
