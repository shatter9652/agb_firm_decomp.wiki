# `FUN_1ff9d19c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9d19c` |
| Size | `0x14` bytes |
| Kind | leaf |
| Source | [`1ff9d19c_FUN_1ff9d19c.c`](../../../src/agb_arm11_boot/c/1ff9d19c_FUN_1ff9d19c.c) |

## Signature

```c
undefined4 FUN_1ff9d19c(void);
```

## Callers

- `1ff99c7e FUN_1ff99c7e`
- `1ff99cba FUN_1ff99cba`
- `1ff99cd4 FUN_1ff99cd4`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ff9d19c(void)

{
  coproc_moveto_Instruction_cache(0,6);
  coproc_moveto_Data_Synchronization(0);
  coproc_moveto_Flush_Prefetch_Buffer(0);
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
