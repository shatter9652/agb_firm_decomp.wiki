# `FUN_1ffa0fe8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa0fe8` |
| Size | `0x1a` bytes |
| Kind | regular |
| Source | [`1ffa0fe8_FUN_1ffa0fe8.c`](../../../src/agb_arm11_boot/c/1ffa0fe8_FUN_1ffa0fe8.c) |

## Signature

```c
void FUN_1ffa0fe8(void);
```

## Callers

- `1ff9eb18 FUN_1ff9eb18`

## Callees

- `1ffa55ec FUN_1ffa55ec`
- `1ff9eba4 FUN_1ff9eba4`
- `1ff9e748 FUN_1ff9e748`
- `1ff9f3f8 FUN_1ff9f3f8`

## Decompiled body

```c
void FUN_1ffa0fe8(void)

{
  undefined4 in_r3;
  undefined4 auStack_8 [2];
  
  auStack_8[0] = in_r3;
  FUN_1ff9e748(auStack_8,1);
  FUN_1ffa55ec();
  FUN_1ff9f3f8();
  FUN_1ff9eba4(auStack_8);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
