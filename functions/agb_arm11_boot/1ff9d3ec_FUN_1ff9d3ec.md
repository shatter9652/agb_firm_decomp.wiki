# `FUN_1ff9d3ec`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9d3ec` |
| Size | `0x24` bytes |
| Kind | leaf |
| Source | [`1ff9d3ec_FUN_1ff9d3ec.c`](../../../src/agb_arm11_boot/c/1ff9d3ec_FUN_1ff9d3ec.c) |

## Signature

```c
undefined4 FUN_1ff9d3ec(uint param_1,int param_2,uint param_3,uint param_4);
```

## Callers

- `1ff973ac FUN_1ff973ac`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ff9d3ec(uint param_1,int param_2,uint param_3,uint param_4)

{
  uint uVar1;
  
  if (param_2 == 0) {
    uVar1 = param_1;
    if (param_1 < param_3) {
      return 0;
    }
  }
  else {
    uVar1 = (param_1 + param_2) - 1;
    if (param_1 < param_3) {
      return 0;
    }
    if (uVar1 < param_1) {
      return 0;
    }
  }
  if (param_4 <= uVar1) {
    return 0;
  }
  return 1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
