# `FUN_1ff9dc3e`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9dc3e` |
| Size | `0x2e` bytes |
| Kind | leaf |
| Source | [`1ff9dc3e_FUN_1ff9dc3e.c`](../../../src/agb_arm11_boot/c/1ff9dc3e_FUN_1ff9dc3e.c) |

## Signature

```c
void FUN_1ff9dc3e(uint *param_1,uint param_2,int param_3,uint param_4);
```

## Callers

- `1ffa0048 FUN_1ffa0048`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ff9dc3e(uint *param_1,uint param_2,int param_3,uint param_4)

{
  uint uVar1;
  
  param_2 = param_2 >> 0xc;
  for (param_4 = param_4 >> 0xc; uVar1 = param_4 - 1,
      (param_2 + param_3 & ~uVar1) <= ((param_2 + param_4) - 1 & ~uVar1); param_4 = param_4 >> 4) {
  }
  uVar1 = (param_2 + param_4) - 1 & ~uVar1;
  param_1[2] = uVar1;
  *param_1 = param_2;
  param_1[1] = uVar1;
  param_1[3] = param_2 + param_3;
  param_1[4] = param_4;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
