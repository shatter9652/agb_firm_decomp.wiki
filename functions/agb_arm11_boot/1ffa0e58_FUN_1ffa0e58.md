# `FUN_1ffa0e58`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa0e58` |
| Size | `0x10` bytes |
| Kind | leaf |
| Source | [`1ffa0e58_FUN_1ffa0e58.c`](../../../src/agb_arm11_boot/c/1ffa0e58_FUN_1ffa0e58.c) |

## Signature

```c
bool FUN_1ffa0e58(uint param_1);
```

## Callers

- `1ff9dc04 FUN_1ff9dc04`
- `1ff9fd8e FUN_1ff9fd8e`

## Callees

_Leaf: no resolved direct calls._

## Referenced data

- `1ffa0e68 undefined4`

## Decompiled body

```c
bool FUN_1ffa0e58(uint param_1)

{
  return (*(uint *)(DAT_1ffa0e68 + 0x34) & 1 << (param_1 & 0xff)) != 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
