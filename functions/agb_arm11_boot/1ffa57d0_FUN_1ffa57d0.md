# `FUN_1ffa57d0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa57d0` |
| Size | `0x10` bytes |
| Kind | leaf |
| Source | [`1ffa57d0_FUN_1ffa57d0.c`](../../../src/agb_arm11_boot/c/1ffa57d0_FUN_1ffa57d0.c) |

## Signature

```c
uint FUN_1ffa57d0(void);
```

## Callers

- `1ffa13a8 FUN_1ffa13a8`
- `1ffa29b8 FUN_1ffa29b8`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
uint FUN_1ffa57d0(void)

{
  uint in_fpexc;
  
  return in_fpexc & 0xbfffffff;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
