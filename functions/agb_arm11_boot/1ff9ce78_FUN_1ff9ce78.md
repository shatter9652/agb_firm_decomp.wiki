# `FUN_1ff9ce78`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9ce78` |
| Size | `0x10` bytes |
| Kind | leaf |
| Source | [`1ff9ce78_FUN_1ff9ce78.c`](../../../src/agb_arm11_boot/c/1ff9ce78_FUN_1ff9ce78.c) |

## Signature

```c
undefined4 FUN_1ff9ce78(int *param_1,int *param_2);
```

## Callers

- `1ff985e0 FUN_1ff985e0`
- `1ff9935c FUN_1ff9935c`
- `1ff98450 FUN_1ff98450`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ff9ce78(int *param_1,int *param_2)

{
  if (*param_1 == *param_2) {
    return 1;
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
