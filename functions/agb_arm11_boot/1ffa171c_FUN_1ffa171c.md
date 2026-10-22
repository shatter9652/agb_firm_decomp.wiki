# `FUN_1ffa171c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa171c` |
| Size | `0x1a` bytes |
| Kind | wrapper (single call) |
| Source | [`1ffa171c_FUN_1ffa171c.c`](../../../src/agb_arm11_boot/c/1ffa171c_FUN_1ffa171c.c) |

## Signature

```c
void FUN_1ffa171c(undefined4 param_1,uint param_2);
```

## Callers

- `1ff9e748 FUN_1ff9e748`
- `1ff9eb54 FUN_1ff9eb54`

## Callees

- `1ff9f3f8 FUN_1ff9f3f8`

## Referenced data

- `1ffa1738 undefined4`

## Decompiled body

```c
void FUN_1ffa171c(undefined4 param_1,uint param_2)

{
  FUN_1ff9f3f8();
  *DAT_1ffa1738 = (1 << (param_2 & 0xff) & 0xffU) << 0x10 | 7;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
