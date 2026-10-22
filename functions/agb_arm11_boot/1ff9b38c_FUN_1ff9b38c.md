# `FUN_1ff9b38c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9b38c` |
| Size | `0x2c` bytes |
| Kind | regular |
| Source | [`1ff9b38c_FUN_1ff9b38c.c`](../../../src/agb_arm11_boot/c/1ff9b38c_FUN_1ff9b38c.c) |

## Signature

```c
void FUN_1ff9b38c(void);
```

## Callers

- `1ff9ebf4 FUN_1ff9ebf4`

## Callees

- `1ff9e3b8 FUN_1ff9e3b8`
- `1ff9dbb8 FUN_1ff9dbb8`
- `1ff9e730 FUN_1ff9e730`

## Referenced data

- `1ff9b3b8 undefined4`
- `1ff9b3bc undefined4`

## Decompiled body

```c
void FUN_1ff9b38c(void)

{
  undefined4 uVar1;
  
  uVar1 = FUN_1ff9e730();
  *DAT_1ff9b3bc =
       (1 << (1 - *(ushort *)(*(int *)(DAT_1ff9b3b8 + 8) + 0x10) & 0xff) & 0xffU) << 0x10 | 8;
  FUN_1ff9dbb8();
  FUN_1ff9e3b8(uVar1);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
