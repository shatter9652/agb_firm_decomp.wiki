# `FUN_1ff9f4f8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9f4f8` |
| Size | `0x14` bytes |
| Kind | regular |
| Source | [`1ff9f4f8_FUN_1ff9f4f8.c`](../../../src/agb_arm11_boot/c/1ff9f4f8_FUN_1ff9f4f8.c) |

## Signature

```c
undefined4 FUN_1ff9f4f8(int param_1);
```

## Callers

- `1ffa3372 FUN_1ffa3372`

## Callees

- `1ffa1ce0 FUN_1ffa1ce0`
- `1ffa0b24 FUN_1ffa0b24`

## Decompiled body

```c
undefined4 FUN_1ff9f4f8(int param_1)

{
  FUN_1ffa1ce0();
  FUN_1ffa0b24(param_1 + 8);
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
