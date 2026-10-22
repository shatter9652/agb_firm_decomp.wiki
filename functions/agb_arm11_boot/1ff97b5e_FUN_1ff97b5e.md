# `FUN_1ff97b5e`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff97b5e` |
| Size | `0x16` bytes |
| Kind | leaf |
| Source | [`1ff97b5e_FUN_1ff97b5e.c`](../../../src/agb_arm11_boot/c/1ff97b5e_FUN_1ff97b5e.c) |

## Signature

```c
void FUN_1ff97b5e(byte *param_1,uint param_2,int param_3);
```

## Callers

- `1ff9cd00 FUN_1ff9cd00`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ff97b5e(byte *param_1,uint param_2,int param_3)

{
  byte bVar1;
  
  bVar1 = (byte)(1 << (param_2 & 0xff));
  if (param_3 == 0) {
    bVar1 = *param_1 & ~bVar1;
  }
  else {
    bVar1 = *param_1 | bVar1;
  }
  *param_1 = bVar1;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
