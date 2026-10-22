# `FUN_1ffa55b8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa55b8` |
| Size | `0x34` bytes |
| Kind | wrapper (single call) |
| Source | [`1ffa55b8_FUN_1ffa55b8.c`](../../../src/agb_arm11_boot/c/1ffa55b8_FUN_1ffa55b8.c) |

## Signature

```c
void FUN_1ffa55b8(int param_1,undefined4 param_2,undefined4 param_3);
```

## Callers

- `1ffa13a8 FUN_1ffa13a8`
- `1ff9aa84 FUN_1ff9aa84`

## Callees

- `1ffa0fd0 FUN_1ffa0fd0`

## Decompiled body

```c
void FUN_1ffa55b8(int param_1,undefined4 param_2,undefined4 param_3)

{
  *(undefined4 *)(param_1 + 4) = param_3;
  coproc_moveto_Data_Memory_Barrier(0);
  FUN_1ffa0fd0(param_2,9);
  while (*(int *)(param_1 + 4) != 0) {
    HintYield();
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
