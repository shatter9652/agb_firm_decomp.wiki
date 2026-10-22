# `FUN_1ff9eba4`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9eba4` |
| Size | `0x14` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9eba4_FUN_1ff9eba4.c`](../../../src/agb_arm11_boot/c/1ff9eba4_FUN_1ff9eba4.c) |

## Signature

```c
int * FUN_1ff9eba4(int *param_1);
```

## Callers

- `1ff9eb18 FUN_1ff9eb18`
- `1ff9d16e FUN_1ff9d16e`
- `1ff99c7e FUN_1ff99c7e`
- `1ff99c64 FUN_1ff99c64`
- `1ff99cba FUN_1ff99cba`
- `1ffa0fe8 FUN_1ffa0fe8`

## Callees

- `1ffa1a24 FUN_1ffa1a24`

## Referenced data

- `1ff9ebb8 undefined4`

## Decompiled body

```c
int * FUN_1ff9eba4(int *param_1)

{
  if (*param_1 != 0) {
    FUN_1ffa1a24(DAT_1ff9ebb8);
  }
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
