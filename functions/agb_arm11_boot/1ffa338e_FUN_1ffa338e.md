# `FUN_1ffa338e`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa338e` |
| Size | `0x20` bytes |
| Kind | wrapper (single call) |
| Source | [`1ffa338e_FUN_1ffa338e.c`](../../../src/agb_arm11_boot/c/1ffa338e_FUN_1ffa338e.c) |

## Signature

```c
int * FUN_1ffa338e(int *param_1,int param_2);
```

## Callers

- `1ffa37a6 FUN_1ffa37a6`

## Callees

- `1ff9f50c FUN_1ff9f50c`

## Decompiled body

```c
int * FUN_1ffa338e(int *param_1,int param_2)

{
  *param_1 = param_2 * *param_1;
  FUN_1ff9f50c(param_1 + 1);
  FUN_1ff9f50c(param_1 + 4,param_2);
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
