# `FUN_1ff9bc50`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9bc50` |
| Size | `0x1e` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9bc50_FUN_1ff9bc50.c`](../../../src/agb_arm11_boot/c/1ff9bc50_FUN_1ff9bc50.c) |

## Signature

```c
undefined4 FUN_1ff9bc50(int param_1,int param_2);
```

## Callers

- `1ff9aecc FUN_1ff9aecc`

## Callees

- `1ff9d78e FUN_1ff9d78e`

## Decompiled body

```c
undefined4 FUN_1ff9bc50(int param_1,int param_2)

{
  undefined4 uVar1;
  undefined4 *puVar2;
  
  puVar2 = (undefined4 *)(param_2 * 8 + param_1);
  FUN_1ff9d78e(param_2);
  uVar1 = *puVar2;
  *puVar2 = 0;
  return uVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
