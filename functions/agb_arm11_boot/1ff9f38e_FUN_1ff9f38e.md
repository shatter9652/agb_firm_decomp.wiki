# `FUN_1ff9f38e`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9f38e` |
| Size | `0xc` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9f38e_FUN_1ff9f38e.c`](../../../src/agb_arm11_boot/c/1ff9f38e_FUN_1ff9f38e.c) |

## Signature

```c
undefined4 FUN_1ff9f38e(undefined4 param_1);
```

## Callers

- `1ffa0ba4 FUN_1ffa0ba4`

## Callees

- `1ffa1b98 FUN_1ffa1b98`

## Decompiled body

```c
undefined4 FUN_1ff9f38e(undefined4 param_1)

{
  FUN_1ffa1b98();
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
