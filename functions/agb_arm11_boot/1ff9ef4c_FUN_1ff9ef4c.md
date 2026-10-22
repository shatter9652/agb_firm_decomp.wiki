# `FUN_1ff9ef4c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9ef4c` |
| Size | `0x10` bytes |
| Kind | leaf |
| Source | [`1ff9ef4c_FUN_1ff9ef4c.c`](../../../src/agb_arm11_boot/c/1ff9ef4c_FUN_1ff9ef4c.c) |

## Signature

```c
uint FUN_1ff9ef4c(void);
```

## Callers

- `1ffa13a8 FUN_1ffa13a8`
- `1ffa29b8 FUN_1ffa29b8`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
uint FUN_1ff9ef4c(void)

{
  uint in_fpexc;
  
  return in_fpexc | 0x40000000;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
