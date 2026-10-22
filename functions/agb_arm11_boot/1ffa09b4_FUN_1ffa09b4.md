# `FUN_1ffa09b4`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa09b4` |
| Size | `0x10` bytes |
| Kind | leaf |
| Source | [`1ffa09b4_FUN_1ffa09b4.c`](../../../src/agb_arm11_boot/c/1ffa09b4_FUN_1ffa09b4.c) |

## Signature

```c
bool FUN_1ffa09b4(int param_1);
```

## Callers

- `1ff9d7c8 FUN_1ff9d7c8`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
bool FUN_1ffa09b4(int param_1)

{
  return *(char *)(*(int *)(param_1 + 0x8c) + -0xb5) != '\0';
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
