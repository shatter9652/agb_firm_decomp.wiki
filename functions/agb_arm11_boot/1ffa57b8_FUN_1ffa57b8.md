# `FUN_1ffa57b8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa57b8` |
| Size | `0xc` bytes |
| Kind | leaf |
| Source | [`1ffa57b8_FUN_1ffa57b8.c`](../../../src/agb_arm11_boot/c/1ffa57b8_FUN_1ffa57b8.c) |

## Signature

```c
bool FUN_1ffa57b8(undefined1 param_1,undefined1 *param_2);
```

## Callers

- `1ff9e420 FUN_1ff9e420`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
bool FUN_1ffa57b8(undefined1 param_1,undefined1 *param_2)

{
  bool bVar1;
  
  bVar1 = (bool)hasExclusiveAccess(param_2);
  if (bVar1) {
    *param_2 = param_1;
  }
  return !bVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
