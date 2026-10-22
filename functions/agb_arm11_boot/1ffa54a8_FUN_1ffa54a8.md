# `FUN_1ffa54a8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa54a8` |
| Size | `0x14` bytes |
| Kind | leaf |
| Source | [`1ffa54a8_FUN_1ffa54a8.c`](../../../src/agb_arm11_boot/c/1ffa54a8_FUN_1ffa54a8.c) |

## Signature

```c
void FUN_1ffa54a8(uint param_1,uint param_2);
```

## Callers

- `1ff9eb18 FUN_1ff9eb18`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ffa54a8(uint param_1,uint param_2)

{
  for (; param_1 < param_2; param_1 = param_1 + 0x20) {
    coproc_moveto_Clean_Data_Cache_by_MVA(param_1);
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
