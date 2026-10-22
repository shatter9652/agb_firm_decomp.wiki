# `FUN_1ff9cb38`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9cb38` |
| Size | `0x38` bytes |
| Kind | regular |
| Source | [`1ff9cb38_FUN_1ff9cb38.c`](../../../src/agb_arm11_boot/c/1ff9cb38_FUN_1ff9cb38.c) |

## Signature

```c
void FUN_1ff9cb38(int param_1);
```

## Callers

- `1ff981b4 FUN_1ff981b4`

## Callees

- `1ff9f55c FUN_1ff9f55c`
- `1ff99ce0 FUN_1ff99ce0`
- `1ff98ef0 FUN_1ff98ef0`
- `1ff9f5c4 FUN_1ff9f5c4`
- `1ff99d10 FUN_1ff99d10`

## Referenced data

- `1ff9cb70 undefined4`
- `1ff9cb74 undefined4`

## Decompiled body

```c
void FUN_1ff9cb38(int param_1)

{
  if (*(int *)(param_1 + 0x80) != 0) {
    FUN_1ff99d10(param_1);
  }
  FUN_1ff9f55c(DAT_1ff9cb70);
  FUN_1ff98ef0(*(undefined4 *)(DAT_1ff9cb74 + 8),param_1);
  if (*(int *)(param_1 + 0x80) != 0) {
    FUN_1ff99ce0(param_1);
  }
  FUN_1ff9f5c4(DAT_1ff9cb70);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
