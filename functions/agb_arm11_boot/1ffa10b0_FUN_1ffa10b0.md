# `FUN_1ffa10b0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa10b0` |
| Size | `0x10` bytes |
| Kind | leaf |
| Source | [`1ffa10b0_FUN_1ffa10b0.c`](../../../src/agb_arm11_boot/c/1ffa10b0_FUN_1ffa10b0.c) |

## Signature

```c
void FUN_1ffa10b0(int *param_1,int param_2);
```

## Callers

- `1ff9c376 FUN_1ff9c376`
- `1ffa1812 FUN_1ffa1812`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ffa10b0(int *param_1,int param_2)

{
  *param_1 = param_2;
  if (param_2 != 0) {
    *(undefined4 *)(param_2 + 8) = 0;
    return;
  }
  param_1[1] = 0;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
