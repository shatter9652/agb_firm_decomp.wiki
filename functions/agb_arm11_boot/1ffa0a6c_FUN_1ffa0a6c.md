# `FUN_1ffa0a6c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa0a6c` |
| Size | `0xc` bytes |
| Kind | leaf |
| Source | [`1ffa0a6c_FUN_1ffa0a6c.c`](../../../src/agb_arm11_boot/c/1ffa0a6c_FUN_1ffa0a6c.c) |

## Signature

```c
undefined4 FUN_1ffa0a6c(int *param_1,int *param_2);
```

## Callers

- `1ffa5254 FUN_1ffa5254`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ffa0a6c(int *param_1,int *param_2)

{
  int iVar1;
  
  iVar1 = *param_2;
  *param_2 = iVar1 + 1;
  *param_1 = iVar1 + 1;
  return 1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
