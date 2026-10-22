# `FUN_1ff9c3ba`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9c3ba` |
| Size | `0xe` bytes |
| Kind | leaf |
| Source | [`1ff9c3ba_FUN_1ff9c3ba.c`](../../../src/agb_arm11_boot/c/1ff9c3ba_FUN_1ff9c3ba.c) |

## Signature

```c
bool FUN_1ff9c3ba(byte *param_1,uint param_2);
```

## Callers

- `1ff9b15c FUN_1ff9b15c`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
bool FUN_1ff9c3ba(byte *param_1,uint param_2)

{
  return ((uint)*param_1 & 1 << (param_2 & 0xff)) != 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
