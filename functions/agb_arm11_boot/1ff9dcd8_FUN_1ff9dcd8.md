# `FUN_1ff9dcd8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9dcd8` |
| Size | `0x4a` bytes |
| Kind | regular |
| Source | [`1ff9dcd8_FUN_1ff9dcd8.c`](../../../src/agb_arm11_boot/c/1ff9dcd8_FUN_1ff9dcd8.c) |

## Signature

```c
void FUN_1ff9dcd8(void);
```

## Callers

- `1ffa01e4 FUN_1ffa01e4`
- `1ffa0048 FUN_1ffa0048`

## Callees

- `1ffa1454 FUN_1ffa1454`
- `1ffa1564 FUN_1ffa1564`
- `1ff9f3ca FUN_1ff9f3ca`

## Referenced data

- `1ff9dd24 undefined4`

## Decompiled body

```c
void FUN_1ff9dcd8(void)

{
  int in_stack_00000004;
  
  if ((in_stack_00000004 == 0x1000) || (in_stack_00000004 == 0x10000)) {
    FUN_1ffa1454();
    return;
  }
  if ((in_stack_00000004 != 0x100000) && (in_stack_00000004 != 0x1000000)) {
    FUN_1ff9f3ca(DAT_1ff9dd24);
    return;
  }
  FUN_1ffa1564();
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
