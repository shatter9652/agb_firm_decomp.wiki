# `FUN_1ff9b05c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9b05c` |
| Size | `0xa` bytes |
| Kind | leaf |
| Source | [`1ff9b05c_FUN_1ff9b05c.c`](../../../src/agb_arm11_boot/c/1ff9b05c_FUN_1ff9b05c.c) |

## Signature

```c
undefined4 FUN_1ff9b05c(int param_1);
```

## Callers

- `1ff99cfc FUN_1ff99cfc`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ff9b05c(int param_1)

{
  *(undefined1 *)(param_1 + 0x85) = 1;
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
