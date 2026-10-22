# `FUN_1ffa216c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa216c` |
| Size | `0x18` bytes |
| Kind | wrapper (single call) |
| Source | [`1ffa216c_FUN_1ffa216c.c`](../../../src/agb_arm11_boot/c/1ffa216c_FUN_1ffa216c.c) |

## Signature

```c
void FUN_1ffa216c(int param_1);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `1ff9f54c FUN_1ff9f54c`

## Decompiled body

```c
void FUN_1ffa216c(int param_1)

{
  FUN_1ff9f54c(*(undefined4 *)(param_1 + 0x10),8,1);
  (**(code **)(**(int **)(param_1 + 0x10) + 0x10))();
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
