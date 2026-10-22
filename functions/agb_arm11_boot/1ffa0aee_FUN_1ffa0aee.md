# `FUN_1ffa0aee`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa0aee` |
| Size | `0xc` bytes |
| Kind | leaf |
| Source | [`1ffa0aee_FUN_1ffa0aee.c`](../../../src/agb_arm11_boot/c/1ffa0aee_FUN_1ffa0aee.c) |

## Signature

```c
void FUN_1ffa0aee(int *param_1);
```

## Callers

- `1ff9fd10 FUN_1ff9fd10`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ffa0aee(int *param_1)

{
  *(undefined1 *)(param_1 + 5) = 0xff;
                    /* WARNING: Could not recover jumptable at 0x1ffa0af8. Too many branches */
                    /* WARNING: Treating indirect jump as call */
  (**(code **)(*param_1 + 0x10))();
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
