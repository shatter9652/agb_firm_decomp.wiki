# `FUN_1ff9c8d0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9c8d0` |
| Size | `0x1a` bytes |
| Kind | leaf |
| Source | [`1ff9c8d0_FUN_1ff9c8d0.c`](../../../src/agb_arm11_boot/c/1ff9c8d0_FUN_1ff9c8d0.c) |

## Signature

```c
undefined4 FUN_1ff9c8d0(uint param_1,uint param_2);
```

## Callers

- `1ff9751c FUN_1ff9751c`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ff9c8d0(uint param_1,uint param_2)

{
  if (((param_1 < 0x20000000) && (param_2 < 0x20000001)) && (param_1 + param_2 < 0x20000001)) {
    return 1;
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
