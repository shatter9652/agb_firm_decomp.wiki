# `FUN_1ffa19bc`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa19bc` |
| Size | `0xe` bytes |
| Kind | wrapper (single call) |
| Source | [`1ffa19bc_FUN_1ffa19bc.c`](../../../src/agb_arm11_boot/c/1ffa19bc_FUN_1ffa19bc.c) |

## Signature

```c
undefined4 FUN_1ffa19bc(undefined4 param_1);
```

## Callers

- `1ffa1a24 FUN_1ffa1a24`

## Callees

- `1ff9f55c FUN_1ff9f55c`

## Referenced data

- `1ffa19cc undefined4`

## Decompiled body

```c
undefined4 FUN_1ffa19bc(undefined4 param_1)

{
  FUN_1ff9f55c(DAT_1ffa19cc);
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
