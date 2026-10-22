# `FUN_1ffa0ebc`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa0ebc` |
| Size | `0x20` bytes |
| Kind | wrapper (single call) |
| Source | [`1ffa0ebc_FUN_1ffa0ebc.c`](../../../src/agb_arm11_boot/c/1ffa0ebc_FUN_1ffa0ebc.c) |

## Signature

```c
void FUN_1ffa0ebc(int param_1);
```

## Callers

- `1ff9fd10 FUN_1ff9fd10`

## Callees

- `1ffa13f0 FUN_1ffa13f0`

## Decompiled body

```c
void FUN_1ffa0ebc(int param_1)

{
  FUN_1ffa13f0();
  if (*(char *)(param_1 + 0xe4) == '\0') {
    (**(code **)(**(int **)(param_1 + 0x10) + 4))
              (*(int **)(param_1 + 0x10),(int)*(char *)(param_1 + 0xe0));
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
