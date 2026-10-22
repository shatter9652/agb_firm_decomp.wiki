# `FUN_1ffa116e`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa116e` |
| Size | `0x16` bytes |
| Kind | leaf |
| Source | [`1ffa116e_FUN_1ffa116e.c`](../../../src/agb_arm11_boot/c/1ffa116e_FUN_1ffa116e.c) |

## Signature

```c
undefined4 FUN_1ffa116e(int param_1,uint param_2);
```

## Callers

- `1ff9c620 FUN_1ff9c620`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ffa116e(int param_1,uint param_2)

{
  if ((*(uint *)(param_1 + 8) <= param_2) &&
     (param_2 < *(uint *)(param_1 + 8) + *(int *)(param_1 + 0xc))) {
    return 1;
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
