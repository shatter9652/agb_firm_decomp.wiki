# `FUN_1ff9ccf0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9ccf0` |
| Size | `0xa` bytes |
| Kind | leaf |
| Source | [`1ff9ccf0_FUN_1ff9ccf0.c`](../../../src/agb_arm11_boot/c/1ff9ccf0_FUN_1ff9ccf0.c) |

## Signature

```c
void FUN_1ff9ccf0(undefined4 *param_1);
```

## Callers

- `1ff9d230 FUN_1ff9d230`
- `1ff987d8 FUN_1ff987d8`

## Callees

_Leaf: no resolved direct calls._

## Referenced data

- `1ff9ccfc undefined4`

## Decompiled body

```c
void FUN_1ff9ccf0(undefined4 *param_1)

{
  *param_1 = DAT_1ff9ccfc;
  param_1[1] = 0;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
