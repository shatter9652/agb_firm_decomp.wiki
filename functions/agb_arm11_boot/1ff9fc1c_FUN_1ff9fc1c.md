# `FUN_1ff9fc1c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9fc1c` |
| Size | `0xa` bytes |
| Kind | leaf |
| Source | [`1ff9fc1c_FUN_1ff9fc1c.c`](../../../src/agb_arm11_boot/c/1ff9fc1c_FUN_1ff9fc1c.c) |

## Signature

```c
void FUN_1ff9fc1c(uint param_1);
```

## Callers

- `1ff9b814 FUN_1ff9b814`
- `1ffa2bb6 FUN_1ffa2bb6`

## Callees

_Leaf: no resolved direct calls._

## Referenced data

- `1ff9fc28 undefined4`

## Decompiled body

```c
void FUN_1ff9fc1c(uint param_1)

{
  *(int *)(DAT_1ff9fc28 + 0x2c) = 1 << (param_1 & 0xff);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
