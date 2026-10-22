# `FUN_1ff9ed52`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9ed52` |
| Size | `0x10` bytes |
| Kind | leaf |
| Source | [`1ff9ed52_FUN_1ff9ed52.c`](../../../src/agb_arm11_boot/c/1ff9ed52_FUN_1ff9ed52.c) |

## Signature

```c
undefined4 FUN_1ff9ed52(int *param_1,int *param_2);
```

## Callers

- `1ffa0a90 FUN_1ffa0a90`
- `1ff9e18c FUN_1ff9e18c`
- `1ffa21a4 FUN_1ffa21a4`
- `1ffa0cf0 FUN_1ffa0cf0`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ff9ed52(int *param_1,int *param_2)

{
  if (*param_1 != *param_2) {
    return 1;
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
