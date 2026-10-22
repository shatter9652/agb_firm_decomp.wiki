# `FUN_1ff9d30c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9d30c` |
| Size | `0xc` bytes |
| Kind | leaf |
| Source | [`1ff9d30c_FUN_1ff9d30c.c`](../../../src/agb_arm11_boot/c/1ff9d30c_FUN_1ff9d30c.c) |

## Signature

```c
int FUN_1ff9d30c(int param_1);
```

## Callers

- `1ff9a414 FUN_1ff9a414`
- `1ff9905c FUN_1ff9905c`

## Callees

_Leaf: no resolved direct calls._

## Referenced data

- `1ff9d318 undefined4`

## Decompiled body

```c
int FUN_1ff9d30c(int param_1)

{
  return param_1 * 0x528 + DAT_1ff9d318;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
