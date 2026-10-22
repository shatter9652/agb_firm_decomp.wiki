# `FUN_1ff9e40c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9e40c` |
| Size | `0xe` bytes |
| Kind | leaf |
| Source | [`1ff9e40c_FUN_1ff9e40c.c`](../../../src/agb_arm11_boot/c/1ff9e40c_FUN_1ff9e40c.c) |

## Signature

```c
uint FUN_1ff9e40c(int param_1);
```

## Callers

- `1ffa0e7c FUN_1ffa0e7c`
- `1ff9dc04 FUN_1ff9dc04`
- `1ff9fd8e FUN_1ff9fd8e`
- `1ff9a0c6 FUN_1ff9a0c6`

## Callees

_Leaf: no resolved direct calls._

## Referenced data

- `1ff9e41c undefined4`

## Decompiled body

```c
uint FUN_1ff9e40c(int param_1)

{
  return *(uint *)(param_1 * 8 + DAT_1ff9e41c) & 0xf;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
