# `FUN_1ffa19d0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa19d0` |
| Size | `0xe` bytes |
| Kind | wrapper (single call) |
| Source | [`1ffa19d0_FUN_1ffa19d0.c`](../../../src/agb_arm11_boot/c/1ffa19d0_FUN_1ffa19d0.c) |

## Signature

```c
undefined4 FUN_1ffa19d0(undefined4 param_1);
```

## Callers

- `1ffa1a24 FUN_1ffa1a24`

## Callees

- `1ff9f5c4 FUN_1ff9f5c4`

## Referenced data

- `1ffa19e0 undefined4`

## Decompiled body

```c
undefined4 FUN_1ffa19d0(undefined4 param_1)

{
  FUN_1ff9f5c4(DAT_1ffa19e0);
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
