# `FUN_1ff9d5a4`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9d5a4` |
| Size | `0xc` bytes |
| Kind | leaf |
| Source | [`1ff9d5a4_FUN_1ff9d5a4.c`](../../../src/agb_arm11_boot/c/1ff9d5a4_FUN_1ff9d5a4.c) |

## Signature

```c
void FUN_1ff9d5a4(int *param_1);
```

## Callers

- `1ff99bc0 FUN_1ff99bc0`
- `1ff9aecc FUN_1ff9aecc`
- `1ff99b30 FUN_1ff99b30`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ff9d5a4(int *param_1)

{
  param_1[7] = -1;
                    /* WARNING: Could not recover jumptable at 0x1ff9d5ae. Too many branches */
                    /* WARNING: Treating indirect jump as call */
  (**(code **)(*param_1 + 0x10))();
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
