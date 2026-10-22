# `FUN_1ffa1bea`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa1bea` |
| Size | `0xe` bytes |
| Kind | leaf |
| Source | [`1ffa1bea_FUN_1ffa1bea.c`](../../../src/agb_arm11_boot/c/1ffa1bea_FUN_1ffa1bea.c) |

## Signature

```c
void FUN_1ffa1bea(int *param_1,int *param_2);
```

## Callers

- `1ffa18c2 FUN_1ffa18c2`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ffa1bea(int *param_1,int *param_2)

{
  param_2[1] = (int)param_1;
  *(int **)(*param_1 + 4) = param_2;
  *param_2 = *param_1;
  *param_1 = (int)param_2;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
