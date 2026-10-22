# `FUN_1ff9dbb8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9dbb8` |
| Size | `0x12` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9dbb8_FUN_1ff9dbb8.c`](../../../src/agb_arm11_boot/c/1ff9dbb8_FUN_1ff9dbb8.c) |

## Signature

```c
void FUN_1ff9dbb8(int param_1);
```

## Callers

- `1ff98c5c FUN_1ff98c5c`
- `1ff9b38c FUN_1ff9b38c`
- `1ff9e934 FUN_1ff9e934`
- `1ff9da08 FUN_1ff9da08`

## Callees

- `1ff9db3c FUN_1ff9db3c`

## Decompiled body

```c
void FUN_1ff9dbb8(int param_1)

{
  *(undefined1 *)(param_1 + 0xc) = 1;
  if (*(int *)(param_1 + 8) == 0) {
    FUN_1ff9db3c();
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
