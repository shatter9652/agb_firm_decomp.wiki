# `FUN_1ff9efb6`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9efb6` |
| Size | `0x10` bytes |
| Kind | leaf |
| Source | [`1ff9efb6_FUN_1ff9efb6.c`](../../../src/agb_arm11_boot/c/1ff9efb6_FUN_1ff9efb6.c) |

## Signature

```c
undefined4 FUN_1ff9efb6(int *param_1,int *param_2);
```

## Callers

- `1ff99ed4 FUN_1ff99ed4`
- `1ff9fb28 FUN_1ff9fb28`
- `1ffa2b08 FUN_1ffa2b08`
- `1ff9aae0 FUN_1ff9aae0`
- `1ffa2a68 FUN_1ffa2a68`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ff9efb6(int *param_1,int *param_2)

{
  if (*param_1 != *param_2) {
    return 1;
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
