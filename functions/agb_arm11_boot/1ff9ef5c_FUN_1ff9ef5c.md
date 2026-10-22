# `FUN_1ff9ef5c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9ef5c` |
| Size | `0x20` bytes |
| Kind | leaf |
| Source | [`1ff9ef5c_FUN_1ff9ef5c.c`](../../../src/agb_arm11_boot/c/1ff9ef5c_FUN_1ff9ef5c.c) |

## Signature

```c
void FUN_1ff9ef5c(int param_1);
```

## Callers

- `1ffa13a8 FUN_1ffa13a8`
- `1ff9aa84 FUN_1ff9aa84`
- `1ffa29b8 FUN_1ffa29b8`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ff9ef5c(int param_1)

{
  undefined4 in_fpscr;
  undefined8 in_d0;
  undefined8 in_d1;
  undefined8 in_d2;
  undefined8 in_d3;
  undefined8 in_d4;
  undefined8 in_d5;
  undefined8 in_d6;
  undefined8 in_d7;
  undefined8 in_d8;
  undefined8 in_d9;
  undefined8 in_d10;
  undefined8 in_d11;
  undefined8 in_d12;
  undefined8 in_d13;
  undefined8 in_d14;
  undefined8 in_d15;
  
  *(uint *)(param_1 + 0xa8) = *(uint *)(param_1 + 0xa8) & 0xbfffffff;
  *(undefined4 *)(param_1 + 0xac) = in_fpscr;
  *(undefined8 *)(param_1 + 0x28) = in_d0;
  *(undefined8 *)(param_1 + 0x30) = in_d1;
  *(undefined8 *)(param_1 + 0x38) = in_d2;
  *(undefined8 *)(param_1 + 0x40) = in_d3;
  *(undefined8 *)(param_1 + 0x48) = in_d4;
  *(undefined8 *)(param_1 + 0x50) = in_d5;
  *(undefined8 *)(param_1 + 0x58) = in_d6;
  *(undefined8 *)(param_1 + 0x60) = in_d7;
  *(undefined8 *)(param_1 + 0x68) = in_d8;
  *(undefined8 *)(param_1 + 0x70) = in_d9;
  *(undefined8 *)(param_1 + 0x78) = in_d10;
  *(undefined8 *)(param_1 + 0x80) = in_d11;
  *(undefined8 *)(param_1 + 0x88) = in_d12;
  *(undefined8 *)(param_1 + 0x90) = in_d13;
  *(undefined8 *)(param_1 + 0x98) = in_d14;
  *(undefined8 *)(param_1 + 0xa0) = in_d15;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
