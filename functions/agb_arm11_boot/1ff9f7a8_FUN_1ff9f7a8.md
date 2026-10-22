# `FUN_1ff9f7a8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9f7a8` |
| Size | `0x4a` bytes |
| Kind | leaf |
| Source | [`1ff9f7a8_FUN_1ff9f7a8.c`](../../../src/agb_arm11_boot/c/1ff9f7a8_FUN_1ff9f7a8.c) |

## Signature

```c
uint FUN_1ff9f7a8(int param_1,int param_2);
```

## Callers

- `1ffa1fb2 FUN_1ffa1fb2`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
uint FUN_1ff9f7a8(int param_1,int param_2)

{
  uint uVar1;
  uint uVar2;
  
  uVar1 = param_2 * 8;
  uVar2 = param_1 >> (uVar1 & 0xff) & 0xff;
  if ((param_2 < 1) || (param_1 < 0x10000)) {
    if ((0 < param_2) && ((uVar2 == 1 && ((param_1 >> (uVar1 - 8 & 0xff) & 0xffU) == 0)))) {
      return 0;
    }
    if (((param_1 >> (uVar1 + 8 & 0xff) & 0xffU) != 1) || (uVar2 != 0)) {
      return uVar2;
    }
  }
  return 0x100;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
