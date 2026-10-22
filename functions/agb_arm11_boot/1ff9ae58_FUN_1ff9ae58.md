# `FUN_1ff9ae58`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9ae58` |
| Size | `0x30` bytes |
| Kind | regular |
| Source | [`1ff9ae58_FUN_1ff9ae58.c`](../../../src/agb_arm11_boot/c/1ff9ae58_FUN_1ff9ae58.c) |

## Signature

```c
void FUN_1ff9ae58(int param_1,int param_2,int param_3);
```

## Callers

- `1ff98a08 FUN_1ff98a08`
- `1ff99b30 FUN_1ff99b30`

## Callees

- `1ff9f3ca FUN_1ff9f3ca`
- `1ff9d78e FUN_1ff9d78e`

## Decompiled body

```c
void FUN_1ff9ae58(int param_1,int param_2,int param_3)

{
  int *piVar1;
  
  piVar1 = (int *)(param_3 * 8 + param_1);
  if ((param_2 != 0) && (*piVar1 != param_2)) {
    FUN_1ff9f3ca(0x3f0);
    return;
  }
  FUN_1ff9d78e(param_3);
  *piVar1 = 0;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
