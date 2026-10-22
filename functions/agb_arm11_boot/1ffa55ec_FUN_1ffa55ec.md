# `FUN_1ffa55ec`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa55ec` |
| Size | `0xc` bytes |
| Kind | leaf |
| Source | [`1ffa55ec_FUN_1ffa55ec.c`](../../../src/agb_arm11_boot/c/1ffa55ec_FUN_1ffa55ec.c) |

## Signature

```c
undefined4 FUN_1ffa55ec(void);
```

## Callers

- `1ffa0fe8 FUN_1ffa0fe8`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ffa55ec(void)

{
  coproc_moveto_Clean_Entire_Data_Cache(0);
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
