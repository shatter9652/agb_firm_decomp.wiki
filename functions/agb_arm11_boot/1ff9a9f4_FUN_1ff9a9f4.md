# `FUN_1ff9a9f4`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9a9f4` |
| Size | `0x16` bytes |
| Kind | leaf |
| Source | [`1ff9a9f4_FUN_1ff9a9f4.c`](../../../src/agb_arm11_boot/c/1ff9a9f4_FUN_1ff9a9f4.c) |

## Signature

```c
undefined1 FUN_1ff9a9f4(int param_1,int param_2);
```

## Callers

- `1ff9a0c6 FUN_1ff9a0c6`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined1 FUN_1ff9a9f4(int param_1,int param_2)

{
  undefined1 uVar1;
  
  if (param_2 == 0) {
    uVar1 = (undefined1)*(undefined4 *)(param_1 * 0x20 + -0x1cbf4);
  }
  else {
    uVar1 = (undefined1)*(undefined4 *)(param_1 * 0x20 + -0x1cbf0);
  }
  return uVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
