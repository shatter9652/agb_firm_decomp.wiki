# `FUN_1ffa10d0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa10d0` |
| Size | `0x10` bytes |
| Kind | leaf |
| Source | [`1ffa10d0_FUN_1ffa10d0.c`](../../../src/agb_arm11_boot/c/1ffa10d0_FUN_1ffa10d0.c) |

## Signature

```c
undefined4 FUN_1ffa10d0(int *param_1,int *param_2);
```

## Callers

- `1ffa0974 FUN_1ffa0974`
- `1ffa0cf0 FUN_1ffa0cf0`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ffa10d0(int *param_1,int *param_2)

{
  if (*param_1 != *param_2) {
    return 1;
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
