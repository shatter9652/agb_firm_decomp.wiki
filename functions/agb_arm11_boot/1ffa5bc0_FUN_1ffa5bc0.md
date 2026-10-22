# `FUN_1ffa5bc0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa5bc0` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`1ffa5bc0_FUN_1ffa5bc0.c`](../../../src/agb_arm11_boot/c/1ffa5bc0_FUN_1ffa5bc0.c) |

## Signature

```c
undefined4 FUN_1ffa5bc0(undefined4 param_1,undefined4 param_2);
```

## Callers

- `1ffa2ef8 FUN_1ffa2ef8`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ffa5bc0(undefined4 param_1,undefined4 param_2)

{
  coproc_moveto_Context_ID(param_1);
  coproc_moveto_Translation_table_base_0(param_2);
  coproc_moveto_Instruction_cache(0,6);
  coproc_moveto_Flush_Prefetch_Buffer(0);
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
