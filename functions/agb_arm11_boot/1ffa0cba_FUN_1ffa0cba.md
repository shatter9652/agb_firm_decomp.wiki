# `FUN_1ffa0cba`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa0cba` |
| Size | `0xe` bytes |
| Kind | leaf |
| Source | [`1ffa0cba_FUN_1ffa0cba.c`](../../../src/agb_arm11_boot/c/1ffa0cba_FUN_1ffa0cba.c) |

## Signature

```c
void FUN_1ffa0cba(undefined4 *param_1,undefined4 *param_2);
```

## Callers

- `1ff9f73c FUN_1ff9f73c`
- `1ff9f696 FUN_1ff9f696`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ffa0cba(undefined4 *param_1,undefined4 *param_2)

{
  *param_1 = *param_2;
  param_1[1] = param_2[1];
  param_1[2] = param_2[2];
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
