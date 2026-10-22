# `FUN_1ffa57a8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa57a8` |
| Size | `0x10` bytes |
| Kind | leaf |
| Source | [`1ffa57a8_FUN_1ffa57a8.c`](../../../src/agb_arm11_boot/c/1ffa57a8_FUN_1ffa57a8.c) |

## Signature

```c
undefined4 FUN_1ffa57a8(undefined4 param_1);
```

## Callers

- `1ffa2ea4 FUN_1ffa2ea4`
- `1ffa0edc FUN_1ffa0edc`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ffa57a8(undefined4 param_1)

{
  undefined4 in_cr7;
  undefined4 in_cr8;
  
  coprocessor_moveto(0xf,0,3,param_1,in_cr8,in_cr7);
  coproc_moveto_Data_Synchronization(0);
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
