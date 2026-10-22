# `FUN_1ff9ebf4`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9ebf4` |
| Size | `0x1c` bytes |
| Kind | regular |
| Source | [`1ff9ebf4_FUN_1ff9ebf4.c`](../../../src/agb_arm11_boot/c/1ff9ebf4_FUN_1ff9ebf4.c) |

## Signature

```c
void FUN_1ff9ebf4(undefined4 *param_1);
```

## Callers

- `1ffa1678 FUN_1ffa1678`
- `1ff9f3bc FUN_1ff9f3bc`

## Callees

- `1ff9b38c FUN_1ff9b38c`
- `1ff9ef8c FUN_1ff9ef8c`

## Decompiled body

```c
void FUN_1ff9ebf4(undefined4 *param_1)

{
  FUN_1ff9ef8c();
  *param_1 = 0;
  if (0 < *(short *)(param_1 + 1)) {
    FUN_1ff9b38c(param_1);
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
