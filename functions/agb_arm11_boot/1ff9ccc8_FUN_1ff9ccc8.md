# `FUN_1ff9ccc8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9ccc8` |
| Size | `0x28` bytes |
| Kind | regular |
| Source | [`1ff9ccc8_FUN_1ff9ccc8.c`](../../../src/agb_arm11_boot/c/1ff9ccc8_FUN_1ff9ccc8.c) |

## Signature

```c
void FUN_1ff9ccc8(uint param_1,uint param_2);
```

## Callers

- `1ff9751c FUN_1ff9751c`
- `1ff9907e FUN_1ff9907e`

## Callees

- `1ff9d16e FUN_1ff9d16e`
- `1ff99c64 FUN_1ff99c64`
- `1ff9f3f8 FUN_1ff9f3f8`

## Decompiled body

```c
void FUN_1ff9ccc8(uint param_1,uint param_2)

{
  if (param_2 < 0x4000) {
    FUN_1ff9d16e(param_1 & 0xffffffe0,param_1 + param_2 + 0x1f & 0xffffffe0);
  }
  else {
    FUN_1ff99c64();
  }
  FUN_1ff9f3f8();
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
