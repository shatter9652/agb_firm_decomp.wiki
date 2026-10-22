# `FUN_1ffa51ac`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa51ac` |
| Size | `0x8` bytes |
| Kind | leaf |
| Source | [`1ffa51ac_FUN_1ffa51ac.c`](../../../src/agb_arm11_boot/c/1ffa51ac_FUN_1ffa51ac.c) |

## Signature

```c
undefined4 FUN_1ffa51ac(void);
```

## Callers

- `1ff9be2c FUN_1ff9be2c`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ffa51ac(void)

{
  undefined4 uVar1;
  undefined4 in_cr0;
  undefined4 in_cr6;
  
  uVar1 = coprocessor_movefromRt(0xf,0,0,in_cr6,in_cr0);
  return uVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
