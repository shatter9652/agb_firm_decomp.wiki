# `FUN_1ff9ea32`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9ea32` |
| Size | `0x24` bytes |
| Kind | leaf |
| Source | [`1ff9ea32_FUN_1ff9ea32.c`](../../../src/agb_arm11_boot/c/1ff9ea32_FUN_1ff9ea32.c) |

## Signature

```c
uint FUN_1ff9ea32(uint *param_1);
```

## Callers

- `1ffa1454 FUN_1ffa1454`
- `1ff9dd28 FUN_1ff9dd28`
- `1ff9fe7c FUN_1ff9fe7c`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
uint FUN_1ff9ea32(uint *param_1)

{
  uint uVar1;
  
  uVar1 = *param_1;
  return (uVar1 & 0x1c0) << 6 | (uVar1 & 1) << 0xf | uVar1 & 0xc | uVar1 & 0xe30 | 1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
