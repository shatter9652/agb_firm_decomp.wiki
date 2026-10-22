# `FUN_1ff9f39a`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9f39a` |
| Size | `0xc` bytes |
| Kind | leaf |
| Source | [`1ff9f39a_FUN_1ff9f39a.c`](../../../src/agb_arm11_boot/c/1ff9f39a_FUN_1ff9f39a.c) |

## Signature

```c
void FUN_1ff9f39a(int param_1,char param_2);
```

## Callers

- `1ff99c34 FUN_1ff99c34`
- `1ff9af16 FUN_1ff9af16`
- `1ffa2fbc FUN_1ffa2fbc`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ff9f39a(int param_1,char param_2)

{
  *(char *)(param_1 + -0x10c00) = param_2 << 4;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
