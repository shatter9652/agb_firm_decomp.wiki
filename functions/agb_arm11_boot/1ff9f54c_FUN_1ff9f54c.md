# `FUN_1ff9f54c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9f54c` |
| Size | `0xe` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9f54c_FUN_1ff9f54c.c`](../../../src/agb_arm11_boot/c/1ff9f54c_FUN_1ff9f54c.c) |

## Signature

```c
void FUN_1ff9f54c(int param_1);
```

## Callers

- `1ffa2d04 FUN_1ffa2d04`
- `1ffa2e64 FUN_1ffa2e64`
- `1ffa347c FUN_1ffa347c`
- `1ffa216c FUN_1ffa216c`

## Callees

- `1ff9a7d8 FUN_1ff9a7d8`

## Decompiled body

```c
void FUN_1ff9f54c(int param_1)

{
  if (*(int *)(param_1 + 0x3c) != 0) {
    FUN_1ff9a7d8();
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
