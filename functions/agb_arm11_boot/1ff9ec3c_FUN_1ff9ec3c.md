# `FUN_1ff9ec3c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9ec3c` |
| Size | `0x10` bytes |
| Kind | leaf |
| Source | [`1ff9ec3c_FUN_1ff9ec3c.c`](../../../src/agb_arm11_boot/c/1ff9ec3c_FUN_1ff9ec3c.c) |

## Signature

```c
void FUN_1ff9ec3c(undefined4 *param_1,int param_2);
```

## Callers

- `1ff9c376 FUN_1ff9c376`
- `1ff9e340 FUN_1ff9e340`
- `1ffa1812 FUN_1ffa1812`
- `1ffa1bac FUN_1ffa1bac`
- `1ffa09c4 FUN_1ffa09c4`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ff9ec3c(undefined4 *param_1,int param_2)

{
  param_1[1] = param_2;
  if (param_2 != 0) {
    *(undefined4 *)(param_2 + 4) = 0;
    return;
  }
  *param_1 = 0;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
