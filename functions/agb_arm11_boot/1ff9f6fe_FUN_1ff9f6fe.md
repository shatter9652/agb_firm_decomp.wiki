# `FUN_1ff9f6fe`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9f6fe` |
| Size | `0x1a` bytes |
| Kind | leaf |
| Source | [`1ff9f6fe_FUN_1ff9f6fe.c`](../../../src/agb_arm11_boot/c/1ff9f6fe_FUN_1ff9f6fe.c) |

## Signature

```c
void FUN_1ff9f6fe(int *param_1,int param_2);
```

## Callers

- `1ffa3838 FUN_1ffa3838`
- `1ffa37a6 FUN_1ffa37a6`
- `1ffa39e0 FUN_1ffa39e0`
- `1ff9d43a FUN_1ff9d43a`
- `1ffa3972 FUN_1ffa3972`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ff9f6fe(int *param_1,int param_2)

{
  param_2 = *param_1 + param_2;
  *param_1 = param_2;
  if (param_2 < param_1[1]) {
    param_1[1] = param_2;
  }
  else if (param_1[2] < param_2) {
    param_1[2] = param_2;
    return;
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
