# `FUN_1ffa0e38`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa0e38` |
| Size | `0xa` bytes |
| Kind | leaf |
| Source | [`1ffa0e38_FUN_1ffa0e38.c`](../../../src/agb_arm11_boot/c/1ffa0e38_FUN_1ffa0e38.c) |

## Signature

```c
uint FUN_1ffa0e38(void);
```

## Callers

- `1ffa0e98 FUN_1ffa0e98`

## Callees

_Leaf: no resolved direct calls._

## Referenced data

- `1ffa0e44 undefined4`

## Decompiled body

```c
uint FUN_1ffa0e38(void)

{
  return *DAT_1ffa0e44 & 0xf;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
