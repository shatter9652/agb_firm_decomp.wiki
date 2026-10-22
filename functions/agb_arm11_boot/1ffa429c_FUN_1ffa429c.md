# `FUN_1ffa429c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa429c` |
| Size | `0x1e` bytes |
| Kind | regular |
| Source | [`1ffa429c_FUN_1ffa429c.c`](../../../src/agb_arm11_boot/c/1ffa429c_FUN_1ffa429c.c) |

## Signature

```c
void FUN_1ffa429c(int *param_1);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `1ff9fb28 FUN_1ff9fb28`
- `1ff9fb90 FUN_1ff9fb90`

## Referenced data

- `1ffa42bc undefined4`
- `1ffa42c0 undefined4`

## Decompiled body

```c
void FUN_1ffa429c(int *param_1)

{
  FUN_1ff9fb28(DAT_1ffa42bc,param_1);
  (**(code **)(*param_1 + 0xc))(param_1);
  FUN_1ff9fb90(DAT_1ffa42c0,param_1);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
