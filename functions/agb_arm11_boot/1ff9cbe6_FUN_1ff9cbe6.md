# `FUN_1ff9cbe6`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9cbe6` |
| Size | `0x1c` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9cbe6_FUN_1ff9cbe6.c`](../../../src/agb_arm11_boot/c/1ff9cbe6_FUN_1ff9cbe6.c) |

## Signature

```c
int * FUN_1ff9cbe6(int *param_1);
```

## Callers

- `1ff98060 FUN_1ff98060`
- `1ff97ec0 FUN_1ff97ec0`
- `1ff97f94 FUN_1ff97f94`
- `1ff981b4 FUN_1ff981b4`
- `1ff98520 FUN_1ff98520`
- `1ff987d8 FUN_1ff987d8`

## Callees

- `1ff9a7d8 FUN_1ff9a7d8`

## Decompiled body

```c
int * FUN_1ff9cbe6(int *param_1)

{
  if ((*param_1 != 0) && ((char)param_1[2] != '\0')) {
    FUN_1ff9a7d8(*param_1,param_1[1],1);
  }
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
