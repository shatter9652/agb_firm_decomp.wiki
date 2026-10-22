# `FUN_1ff98ca8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff98ca8` |
| Size | `0x3e` bytes |
| Kind | regular |
| Source | [`1ff98ca8_FUN_1ff98ca8.c`](../../../src/agb_arm11_boot/c/1ff98ca8_FUN_1ff98ca8.c) |

## Signature

```c
void FUN_1ff98ca8(int param_1,int param_2,undefined4 param_3,undefined4 param_4,undefined4 param_5);
```

## Callers

- `1ff96db0 FUN_1ff96db0`

## Callees

- `1ff9cc14 FUN_1ff9cc14`
- `1ff99ea4 FUN_1ff99ea4`
- `1ff9907e FUN_1ff9907e`

## Decompiled body

```c
void FUN_1ff98ca8(int param_1,int param_2,undefined4 param_3,undefined4 param_4,undefined4 param_5)

{
  FUN_1ff9cc14(param_1 + 8,param_2 + 0x10,param_3,param_4,param_4);
  FUN_1ff9cc14(param_1 + 0x1c,param_2 + 0x18,param_4);
  FUN_1ff9cc14(param_1 + 0x30,param_2 + 0x20,param_5);
  FUN_1ff9907e(param_1 + 8);
  FUN_1ff99ea4(param_1,param_2);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
