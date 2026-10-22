# `FUN_1ff9af32`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9af32` |
| Size | `0x10` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9af32_FUN_1ff9af32.c`](../../../src/agb_arm11_boot/c/1ff9af32_FUN_1ff9af32.c) |

## Signature

```c
void FUN_1ff9af32(int param_1);
```

## Callers

- `1ff99b90 FUN_1ff99b90`

## Callees

- `1ff9bc80 FUN_1ff9bc80`

## Decompiled body

```c
void FUN_1ff9af32(int param_1)

{
  if (param_1 - 0x10U < 0x70) {
    FUN_1ff9bc80();
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
