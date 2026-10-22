# `FUN_1ff9eb06`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9eb06` |
| Size | `0x12` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9eb06_FUN_1ff9eb06.c`](../../../src/agb_arm11_boot/c/1ff9eb06_FUN_1ff9eb06.c) |

## Signature

```c
void FUN_1ff9eb06(int *param_1,uint param_2,int param_3);
```

## Callers

- `1ffa1564 FUN_1ffa1564`
- `1ff9dd28 FUN_1ff9dd28`
- `1ff9e528 FUN_1ff9e528`
- `1ff9fe7c FUN_1ff9fe7c`
- `1ff9ded6 FUN_1ff9ded6`

## Callees

- `1ff9eb18 FUN_1ff9eb18`

## Decompiled body

```c
void FUN_1ff9eb06(int *param_1,uint param_2,int param_3)

{
  FUN_1ff9eb18(*param_1 + (param_2 >> 0x14) * 4,param_3 << 2);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
