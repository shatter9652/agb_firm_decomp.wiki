# `FUN_1ffa173c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa173c` |
| Size | `0x20` bytes |
| Kind | leaf |
| Source | [`1ffa173c_FUN_1ffa173c.c`](../../../src/agb_arm11_boot/c/1ffa173c_FUN_1ffa173c.c) |

## Signature

```c
uint FUN_1ffa173c(uint param_1);
```

## Callers

- `1ff9dd28 FUN_1ff9dd28`
- `1ff9e528 FUN_1ff9e528`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
uint FUN_1ffa173c(uint param_1)

{
  return (param_1 & 0x1f) >> 4 | param_1 & 0xc | (param_1 & 0x7000) >> 6 | (param_1 & 0x38c00) >> 6;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
