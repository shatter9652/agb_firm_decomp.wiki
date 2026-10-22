# `FUN_1ffa15d4`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa15d4` |
| Size | `0x12` bytes |
| Kind | wrapper (single call) |
| Source | [`1ffa15d4_FUN_1ffa15d4.c`](../../../src/agb_arm11_boot/c/1ffa15d4_FUN_1ffa15d4.c) |

## Signature

```c
void FUN_1ffa15d4(int *param_1,uint param_2);
```

## Callers

- `1ffa1454 FUN_1ffa1454`
- `1ff9dd28 FUN_1ff9dd28`

## Callees

- `1ff9eb18 FUN_1ff9eb18`

## Decompiled body

```c
void FUN_1ffa15d4(int *param_1,uint param_2)

{
  FUN_1ff9eb18(*param_1 + (param_2 >> 0x14) * 4,4);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
