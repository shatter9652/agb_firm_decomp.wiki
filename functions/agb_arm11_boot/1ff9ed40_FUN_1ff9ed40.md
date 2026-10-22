# `FUN_1ff9ed40`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9ed40` |
| Size | `0x8` bytes |
| Kind | leaf |
| Source | [`1ff9ed40_FUN_1ff9ed40.c`](../../../src/agb_arm11_boot/c/1ff9ed40_FUN_1ff9ed40.c) |

## Signature

```c
undefined4 FUN_1ff9ed40(int param_1,undefined4 param_2,undefined4 param_3);
```

## Callers

- `1ff9fba8 FUN_1ff9fba8`
- `1ff9b42c FUN_1ff9b42c`
- `1ffa21a4 FUN_1ffa21a4`
- `1ffa0cf0 FUN_1ffa0cf0`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ff9ed40(int param_1,undefined4 param_2,undefined4 param_3)

{
  *(undefined4 *)(param_1 + 0x44) = param_3;
  *(undefined4 *)(param_1 + 0x40) = param_2;
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
