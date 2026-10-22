# `FUN_1ff9e0c4`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9e0c4` |
| Size | `0x36` bytes |
| Kind | leaf |
| Source | [`1ff9e0c4_FUN_1ff9e0c4.c`](../../../src/agb_arm11_boot/c/1ff9e0c4_FUN_1ff9e0c4.c) |

## Signature

```c
void FUN_1ff9e0c4(uint *param_1,uint param_2,int param_3);
```

## Callers

- `1ffa03cc FUN_1ffa03cc`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ff9e0c4(uint *param_1,uint param_2,int param_3)

{
  uint uVar1;
  uint uVar2;
  uint uVar3;
  
  uVar3 = *param_1;
  uVar1 = param_3 * 0x1000 + param_2;
  uVar2 = uVar3 + param_1[1] * 0x1000 + -1;
  if ((uVar3 < uVar1 - 1) && (uVar1 - 1 < uVar2)) {
    param_2 = (uVar2 - uVar1) + 1;
    *param_1 = uVar1;
  }
  else {
    if (param_2 <= uVar3) {
      return;
    }
    if (uVar2 <= param_2) {
      return;
    }
    param_2 = param_2 - uVar3;
  }
  param_1[1] = param_2 >> 0xc;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
