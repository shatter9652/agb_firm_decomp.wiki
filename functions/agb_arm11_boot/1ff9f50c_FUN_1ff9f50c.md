# `FUN_1ff9f50c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9f50c` |
| Size | `0x2c` bytes |
| Kind | leaf |
| Source | [`1ff9f50c_FUN_1ff9f50c.c`](../../../src/agb_arm11_boot/c/1ff9f50c_FUN_1ff9f50c.c) |

## Signature

```c
void FUN_1ff9f50c(int *param_1,int param_2);
```

## Callers

- `1ffa338e FUN_1ffa338e`
- `1ff9d43a FUN_1ff9d43a`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ff9f50c(int *param_1,int param_2)

{
  int iVar1;
  
  if (param_2 < 1) {
    *param_1 = 0;
    param_1[1] = 0;
    param_1[2] = 0;
    return;
  }
  iVar1 = *param_1;
  param_2 = iVar1 * param_2;
  if (iVar1 < 1) {
    param_1[1] = param_1[1] + (param_2 - iVar1);
  }
  else {
    param_1[2] = param_1[2] + (param_2 - iVar1);
  }
  *param_1 = param_2;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
