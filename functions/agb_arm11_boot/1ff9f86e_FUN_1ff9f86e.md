# `FUN_1ff9f86e`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9f86e` |
| Size | `0x26` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9f86e_FUN_1ff9f86e.c`](../../../src/agb_arm11_boot/c/1ff9f86e_FUN_1ff9f86e.c) |

## Signature

```c
int * FUN_1ff9f86e(int *param_1,int *param_2);
```

## Callers

- `1ffa37a6 FUN_1ffa37a6`

## Callees

- `1ff9f718 FUN_1ff9f718`

## Decompiled body

```c
int * FUN_1ff9f86e(int *param_1,int *param_2)

{
  *param_1 = *param_1 + *param_2;
  FUN_1ff9f718(param_1 + 1,param_2 + 1);
  FUN_1ff9f718(param_1 + 4,param_2 + 4);
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
