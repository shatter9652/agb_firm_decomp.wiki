# `FUN_1ffa3ed4`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa3ed4` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`1ffa3ed4_FUN_1ffa3ed4.c`](../../../src/agb_arm11_boot/c/1ffa3ed4_FUN_1ffa3ed4.c) |

## Signature

```c
undefined4 FUN_1ffa3ed4(int param_1,int param_2);
```

## Callers

- `1ffa37a6 FUN_1ffa37a6`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ffa3ed4(int param_1,int param_2)

{
  if ((*(int *)(param_2 + 4) <= *(int *)(param_1 + 4)) &&
     (*(int *)(param_1 + 8) <= *(int *)(param_2 + 8))) {
    return 1;
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
