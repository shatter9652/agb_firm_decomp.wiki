# `FUN_1ff9d38c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9d38c` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`1ff9d38c_FUN_1ff9d38c.c`](../../../src/agb_arm11_boot/c/1ff9d38c_FUN_1ff9d38c.c) |

## Signature

```c
undefined8 FUN_1ff9d38c(uint param_1,int param_2,uint param_3,int param_4);
```

## Callers

- `1ff9d680 FUN_1ff9d680`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined8 FUN_1ff9d38c(uint param_1,int param_2,uint param_3,int param_4)

{
  return CONCAT44(param_4 * param_1 +
                  param_3 * param_2 + (int)((ulonglong)param_1 * (ulonglong)param_3 >> 0x20),
                  (int)((ulonglong)param_1 * (ulonglong)param_3));
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
