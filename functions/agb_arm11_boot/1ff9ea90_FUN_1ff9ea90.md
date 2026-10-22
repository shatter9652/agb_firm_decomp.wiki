# `FUN_1ff9ea90`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9ea90` |
| Size | `0x12` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9ea90_FUN_1ff9ea90.c`](../../../src/agb_arm11_boot/c/1ff9ea90_FUN_1ff9ea90.c) |

## Signature

```c
void FUN_1ff9ea90(uint param_1,int param_2,int param_3);
```

## Callers

- `1ffa1454 FUN_1ffa1454`
- `1ff9dd28 FUN_1ff9dd28`
- `1ff9e528 FUN_1ff9e528`
- `1ff9fe7c FUN_1ff9fe7c`
- `1ff9ded6 FUN_1ff9ded6`

## Callees

- `1ff9eb18 FUN_1ff9eb18`

## Decompiled body

```c
void FUN_1ff9ea90(uint param_1,int param_2,int param_3)

{
  FUN_1ff9eb18(((param_1 & 0xfffff) >> 0xc) * 4 + param_3,param_2 << 2);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
