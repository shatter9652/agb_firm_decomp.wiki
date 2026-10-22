# `FUN_1ffa2d04`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa2d04` |
| Size | `0x18` bytes |
| Kind | wrapper (single call) |
| Source | [`1ffa2d04_FUN_1ffa2d04.c`](../../../src/agb_arm11_boot/c/1ffa2d04_FUN_1ffa2d04.c) |

## Signature

```c
void FUN_1ffa2d04(int param_1);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `1ff9f54c FUN_1ff9f54c`

## Decompiled body

```c
void FUN_1ffa2d04(int param_1)

{
  FUN_1ff9f54c(*(undefined4 *)(param_1 + 0x24),3,1);
  (**(code **)(**(int **)(param_1 + 0x24) + 0x10))();
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
