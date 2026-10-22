# `FUN_1ff9aa0a`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9aa0a` |
| Size | `0xc` bytes |
| Kind | leaf |
| Source | [`1ff9aa0a_FUN_1ff9aa0a.c`](../../../src/agb_arm11_boot/c/1ff9aa0a_FUN_1ff9aa0a.c) |

## Signature

```c
undefined4 FUN_1ff9aa0a(int param_1);
```

## Callers

- `1ff9a0c6 FUN_1ff9a0c6`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ff9aa0a(int param_1)

{
  return *(undefined4 *)(param_1 * 0x20 + -0x1cbfc);
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
