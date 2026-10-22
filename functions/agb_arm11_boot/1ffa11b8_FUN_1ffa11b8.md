# `FUN_1ffa11b8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa11b8` |
| Size | `0xc` bytes |
| Kind | leaf |
| Source | [`1ffa11b8_FUN_1ffa11b8.c`](../../../src/agb_arm11_boot/c/1ffa11b8_FUN_1ffa11b8.c) |

## Signature

```c
undefined4 FUN_1ffa11b8(byte *param_1,byte *param_2);
```

## Callers

- `1ffa54bc FUN_1ffa54bc`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ffa11b8(byte *param_1,byte *param_2)

{
  *param_2 = *param_2 & *param_1;
  return 1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
