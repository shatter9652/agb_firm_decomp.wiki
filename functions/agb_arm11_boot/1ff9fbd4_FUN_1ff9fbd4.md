# `FUN_1ff9fbd4`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9fbd4` |
| Size | `0xe` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9fbd4_FUN_1ff9fbd4.c`](../../../src/agb_arm11_boot/c/1ff9fbd4_FUN_1ff9fbd4.c) |

## Signature

```c
undefined4 * FUN_1ff9fbd4(undefined4 *param_1);
```

## Callers

- `1ff9da08 FUN_1ff9da08`

## Callees

- `1ff9e3b8 FUN_1ff9e3b8`

## Decompiled body

```c
undefined4 * FUN_1ff9fbd4(undefined4 *param_1)

{
  FUN_1ff9e3b8(*param_1);
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
