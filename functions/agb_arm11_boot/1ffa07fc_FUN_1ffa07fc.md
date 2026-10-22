# `FUN_1ffa07fc`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa07fc` |
| Size | `0xa` bytes |
| Kind | leaf |
| Source | [`1ffa07fc_FUN_1ffa07fc.c`](../../../src/agb_arm11_boot/c/1ffa07fc_FUN_1ffa07fc.c) |

## Signature

```c
void FUN_1ffa07fc(int param_1,undefined4 param_2);
```

## Callers

- `1ff9be2c FUN_1ff9be2c`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ffa07fc(int param_1,undefined4 param_2)

{
  *(undefined4 *)(param_1 + 0x8c) = param_2;
  *(undefined1 *)(param_1 + 0x81) = 1;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
