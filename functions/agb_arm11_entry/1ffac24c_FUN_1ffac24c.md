# `FUN_1ffac24c`

| | |
|---|---|
| Module | [`agb_arm11_entry`](../../processes/agb_arm11_entry.md) |
| Address | `1ffac24c` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`1ffac24c_FUN_1ffac24c.c`](../../../src/agb_arm11_entry/c/1ffac24c_FUN_1ffac24c.c) |

## Signature

```c
undefined4 FUN_1ffac24c(void);
```

## Callers

- `1ffac120 FUN_1ffac120`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ffac24c(void)

{
  coproc_moveto_Coprocessor_Access_Control(0xf00000);
  coproc_moveto_Flush_Prefetch_Buffer(0xf00000);
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
