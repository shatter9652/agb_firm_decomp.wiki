# `FUN_1ff9e70c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9e70c` |
| Size | `0xe` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9e70c_FUN_1ff9e70c.c`](../../../src/agb_arm11_boot/c/1ff9e70c_FUN_1ff9e70c.c) |

## Signature

```c
void FUN_1ff9e70c(undefined4 param_1);
```

## Callers

- `1ffa0f44 FUN_1ffa0f44`
- `1ffa03cc FUN_1ffa03cc`

## Callees

- `1ff9fb90 FUN_1ff9fb90`

## Referenced data

- `1ff9e71c undefined4`

## Decompiled body

```c
void FUN_1ff9e70c(undefined4 param_1)

{
  FUN_1ff9fb90(DAT_1ff9e71c,param_1);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
