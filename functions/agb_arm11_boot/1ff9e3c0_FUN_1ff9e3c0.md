# `FUN_1ff9e3c0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9e3c0` |
| Size | `0x30` bytes |
| Kind | leaf |
| Source | [`1ff9e3c0_FUN_1ff9e3c0.c`](../../../src/agb_arm11_boot/c/1ff9e3c0_FUN_1ff9e3c0.c) |

## Signature

```c
uint FUN_1ff9e3c0(uint param_1);
```

## Callers

- `1ff9dabc FUN_1ff9dabc`
- `1ff9ab5c FUN_1ff9ab5c`
- `1ff9f608 FUN_1ff9f608`
- `1ff9d1ee FUN_1ff9d1ee`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
uint FUN_1ff9e3c0(uint param_1)

{
  uint uVar1;
  undefined4 in_cr4;
  undefined4 in_cr7;
  undefined4 in_cr8;
  
  coprocessor_moveto(0xf,0,3,param_1 & 0xfffff000,in_cr7,in_cr8);
  uVar1 = coprocessor_movefromRt(0xf,0,0,in_cr7,in_cr4);
  if ((uVar1 & 1) == 0) {
    uVar1 = uVar1 & 0xfffff000 | param_1 & 0xfff;
  }
  else {
    uVar1 = 0;
  }
  return uVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
