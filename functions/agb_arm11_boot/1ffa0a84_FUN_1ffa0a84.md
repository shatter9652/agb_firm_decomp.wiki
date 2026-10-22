# `FUN_1ffa0a84`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa0a84` |
| Size | `0xc` bytes |
| Kind | leaf |
| Source | [`1ffa0a84_FUN_1ffa0a84.c`](../../../src/agb_arm11_boot/c/1ffa0a84_FUN_1ffa0a84.c) |

## Signature

```c
undefined4 FUN_1ffa0a84(short *param_1,short *param_2);
```

## Callers

- `1ffa545c FUN_1ffa545c`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ffa0a84(short *param_1,short *param_2)

{
  short sVar1;
  
  sVar1 = *param_2;
  *param_2 = sVar1 + 1;
  *param_1 = sVar1 + 1;
  return 1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
