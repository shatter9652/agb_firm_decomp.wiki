# `FUN_1ffa2ba4`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa2ba4` |
| Size | `0x12` bytes |
| Kind | leaf |
| Source | [`1ffa2ba4_FUN_1ffa2ba4.c`](../../../src/agb_arm11_boot/c/1ffa2ba4_FUN_1ffa2ba4.c) |

## Signature

```c
undefined4 FUN_1ffa2ba4(undefined4 param_1,int *param_2);
```

## Callers

- `1ffa5c54 FUN_1ffa5c54`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ffa2ba4(undefined4 param_1,int *param_2)

{
  if (*param_2 < 1) {
    return 0;
  }
  *param_2 = *param_2 + -1;
  return 1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
