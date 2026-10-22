# `FUN_1ffac1a4`

| | |
|---|---|
| Module | [`agb_arm11_entry`](../../processes/agb_arm11_entry.md) |
| Address | `1ffac1a4` |
| Size | `0x28` bytes |
| Kind | leaf |
| Source | [`1ffac1a4_FUN_1ffac1a4.c`](../../../src/agb_arm11_entry/c/1ffac1a4_FUN_1ffac1a4.c) |

## Signature

```c
undefined4 FUN_1ffac1a4(void);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

_Leaf: no resolved direct calls._

## Referenced data

- `1ffac1cc undefined4`

## Decompiled body

```c
undefined4 FUN_1ffac1a4(void)

{
  coproc_moveto_Control(DAT_1ffac1cc);
  coproc_moveto_Auxiliary_Control(0xf);
  coproc_moveto_Flush_Prefetch_Buffer(0);
  coproc_moveto_Invalidate_Entire_Instruction(0);
  coproc_moveto_Invalidate_Entire_Data_cache(0);
  coproc_moveto_Data_Synchronization(0);
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
