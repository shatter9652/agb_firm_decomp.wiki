# `FUN_1ff9f8c2`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9f8c2` |
| Size | `0xe` bytes |
| Kind | leaf |
| Source | [`1ff9f8c2_FUN_1ff9f8c2.c`](../../../src/agb_arm11_boot/c/1ff9f8c2_FUN_1ff9f8c2.c) |

## Signature

```c
void FUN_1ff9f8c2(undefined4 *param_1,undefined4 *param_2);
```

## Callers

- `1ffa1f56 FUN_1ffa1f56`
- `1ff9f000 FUN_1ff9f000`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ff9f8c2(undefined4 *param_1,undefined4 *param_2)

{
  *param_1 = *param_2;
  param_1[1] = param_2[1];
  param_1[2] = param_2[2];
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
