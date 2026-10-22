# `FUN_1ffa55f8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa55f8` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`1ffa55f8_FUN_1ffa55f8.c`](../../../src/agb_arm11_boot/c/1ffa55f8_FUN_1ffa55f8.c) |

## Signature

```c
undefined4 FUN_1ffa55f8(undefined4 param_1);
```

## Callers

- `1ffa2ea4 FUN_1ffa2ea4`
- `1ff9fe04 FUN_1ff9fe04`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ffa55f8(undefined4 param_1)

{
  coproc_moveto_Invalidate_unified_TLB_by_ASID_match(param_1);
  coproc_moveto_Instruction_cache(0,6);
  coproc_moveto_Data_Synchronization(0);
  coproc_moveto_Flush_Prefetch_Buffer(0);
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
