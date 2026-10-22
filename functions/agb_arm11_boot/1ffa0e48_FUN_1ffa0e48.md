# `FUN_1ffa0e48`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa0e48` |
| Size | `0xc` bytes |
| Kind | leaf |
| Source | [`1ffa0e48_FUN_1ffa0e48.c`](../../../src/agb_arm11_boot/c/1ffa0e48_FUN_1ffa0e48.c) |

## Signature

```c
uint FUN_1ffa0e48(uint param_1);
```

## Callers

- `1ff9fd6a FUN_1ff9fd6a`
- `1ff9fd8e FUN_1ff9fd8e`

## Callees

_Leaf: no resolved direct calls._

## Referenced data

- `1ffa0e54 undefined4`

## Decompiled body

```c
uint FUN_1ffa0e48(uint param_1)

{
  return *(uint *)(DAT_1ffa0e54 + 0x28) >> (param_1 & 0xff) & 1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
