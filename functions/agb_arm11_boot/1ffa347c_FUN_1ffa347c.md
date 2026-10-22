# `FUN_1ffa347c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa347c` |
| Size | `0x3a` bytes |
| Kind | regular |
| Source | [`1ffa347c_FUN_1ffa347c.c`](../../../src/agb_arm11_boot/c/1ffa347c_FUN_1ffa347c.c) |

## Signature

```c
void FUN_1ffa347c(int param_1);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `1ffa31ce FUN_1ffa31ce`
- `1ff9f55c FUN_1ff9f55c`
- `1ffa2758 FUN_1ffa2758`
- `1ff9f54c FUN_1ff9f54c`
- `1ff9f5c4 FUN_1ff9f5c4`

## Referenced data

- `1ffa34b8 undefined4`
- `1ffa34bc undefined4`

## Decompiled body

```c
void FUN_1ffa347c(int param_1)

{
  FUN_1ffa31ce();
  (**(code **)(**(int **)(param_1 + 0x70) + 0x10))();
  FUN_1ff9f54c(param_1,1,0);
  FUN_1ff9f55c(DAT_1ffa34b8);
  if (*(int *)(DAT_1ffa34bc + 4) == param_1) {
    *(undefined4 *)(DAT_1ffa34bc + 4) = 0;
  }
  FUN_1ff9f5c4(DAT_1ffa34b8);
  FUN_1ffa2758(param_1);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
