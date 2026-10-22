# `FUN_1ffa07d4`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa07d4` |
| Size | `0x22` bytes |
| Kind | regular |
| Source | [`1ffa07d4_FUN_1ffa07d4.c`](../../../src/agb_arm11_boot/c/1ffa07d4_FUN_1ffa07d4.c) |

## Signature

```c
undefined4 FUN_1ffa07d4(int param_1,undefined4 param_2);
```

## Callers

- `1ff9d9a6 FUN_1ff9d9a6`
- `1ffa0790 FUN_1ffa0790`

## Callees

- `1ff9f55c FUN_1ff9f55c`
- `1ffa11e6 FUN_1ffa11e6`
- `1ff9f5c4 FUN_1ff9f5c4`

## Referenced data

- `1ffa07f8 undefined4`

## Decompiled body

```c
undefined4 FUN_1ffa07d4(int param_1,undefined4 param_2)

{
  FUN_1ff9f55c(DAT_1ffa07f8);
  FUN_1ffa11e6(param_1 + 0x40,param_2);
  FUN_1ff9f5c4(DAT_1ffa07f8);
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
