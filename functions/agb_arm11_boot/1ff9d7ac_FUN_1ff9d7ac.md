# `FUN_1ff9d7ac`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9d7ac` |
| Size | `0xc` bytes |
| Kind | leaf |
| Source | [`1ff9d7ac_FUN_1ff9d7ac.c`](../../../src/agb_arm11_boot/c/1ff9d7ac_FUN_1ff9d7ac.c) |

## Signature

```c
undefined4 FUN_1ff9d7ac(void);
```

## Callers

- `1ff9cec4 FUN_1ff9cec4`
- `1ff99c64 FUN_1ff99c64`
- `1ff9bca0 FUN_1ff9bca0`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ff9d7ac(void)

{
  coproc_moveto_Invalidate_Entire_Data_Cache(0);
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
