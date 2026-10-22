# `FUN_1ff9d3a4`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9d3a4` |
| Size | `0xc` bytes |
| Kind | leaf |
| Source | [`1ff9d3a4_FUN_1ff9d3a4.c`](../../../src/agb_arm11_boot/c/1ff9d3a4_FUN_1ff9d3a4.c) |

## Signature

```c
longlong FUN_1ff9d3a4(uint param_1,uint param_2);
```

## Callers

- `1ff9d680 FUN_1ff9d680`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
longlong FUN_1ff9d3a4(uint param_1,uint param_2)

{
  return (ulonglong)param_1 * (ulonglong)param_2;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
