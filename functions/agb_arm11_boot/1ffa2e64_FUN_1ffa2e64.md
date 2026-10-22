# `FUN_1ffa2e64`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa2e64` |
| Size | `0x22` bytes |
| Kind | regular |
| Source | [`1ffa2e64_FUN_1ffa2e64.c`](../../../src/agb_arm11_boot/c/1ffa2e64_FUN_1ffa2e64.c) |

## Signature

```c
void FUN_1ffa2e64(int param_1);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `1ff9f41e FUN_1ff9f41e`
- `1ff9f54c FUN_1ff9f54c`

## Referenced data

- `1ffa2e88 undefined4`

## Decompiled body

```c
void FUN_1ffa2e64(int param_1)

{
  FUN_1ff9f41e(DAT_1ffa2e88,param_1 + 0x14);
  FUN_1ff9f54c(*(undefined4 *)(param_1 + 0x38),6,1);
  (**(code **)(**(int **)(param_1 + 0x38) + 0x10))();
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
