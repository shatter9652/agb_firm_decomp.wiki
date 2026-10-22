# `FUN_1ff9d99c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9d99c` |
| Size | `0xa` bytes |
| Kind | leaf |
| Source | [`1ff9d99c_FUN_1ff9d99c.c`](../../../src/agb_arm11_boot/c/1ff9d99c_FUN_1ff9d99c.c) |

## Signature

```c
bool FUN_1ff9d99c(int param_1);
```

## Callers

- `1ff9d8a8 FUN_1ff9d8a8`
- `1ff9b068 FUN_1ff9b068`
- `1ff9bdb8 FUN_1ff9bdb8`
- `1ff9e18c FUN_1ff9e18c`
- `1ff9bcc8 FUN_1ff9bcc8`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
bool FUN_1ff9d99c(int param_1)

{
  return *(int *)(param_1 + 0x38) != 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
