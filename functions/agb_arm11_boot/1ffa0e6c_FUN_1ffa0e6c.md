# `FUN_1ffa0e6c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa0e6c` |
| Size | `0xc` bytes |
| Kind | leaf |
| Source | [`1ffa0e6c_FUN_1ffa0e6c.c`](../../../src/agb_arm11_boot/c/1ffa0e6c_FUN_1ffa0e6c.c) |

## Signature

```c
bool FUN_1ffa0e6c(void);
```

## Callers

- `1ff9dc04 FUN_1ff9dc04`
- `1ff9fd8e FUN_1ff9fd8e`

## Callees

_Leaf: no resolved direct calls._

## Referenced data

- `1ffa0e78 undefined4`

## Decompiled body

```c
bool FUN_1ffa0e6c(void)

{
  return (*(uint *)(DAT_1ffa0e78 + 0x30) & 1) != 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
