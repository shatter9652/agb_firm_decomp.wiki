# `FUN_1ff9e6bc`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9e6bc` |
| Size | `0x30` bytes |
| Kind | leaf |
| Source | [`1ff9e6bc_FUN_1ff9e6bc.c`](../../../src/agb_arm11_boot/c/1ff9e6bc_FUN_1ff9e6bc.c) |

## Signature

```c
void FUN_1ff9e6bc(uint *param_1,uint param_2,int param_3);
```

## Callers

- `1ffa0f44 FUN_1ffa0f44`
- `1ffa03cc FUN_1ffa03cc`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ff9e6bc(uint *param_1,uint param_2,int param_3)

{
  uint uVar1;
  uint uVar2;
  
  uVar2 = *param_1 + param_1[1] * 0x1000 + -1;
  uVar1 = (param_3 * 0x1000 + param_2) - 1;
  if (param_2 < *param_1) {
    *param_1 = param_2;
    param_1[1] = (uVar2 - param_2) + 1 >> 0xc;
  }
  if (uVar2 < uVar1) {
    param_1[1] = (uVar1 - *param_1) + 1 >> 0xc;
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
