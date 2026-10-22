# `FUN_1ff9eaa4`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9eaa4` |
| Size | `0x22` bytes |
| Kind | leaf |
| Source | [`1ff9eaa4_FUN_1ff9eaa4.c`](../../../src/agb_arm11_boot/c/1ff9eaa4_FUN_1ff9eaa4.c) |

## Signature

```c
uint FUN_1ff9eaa4(uint *param_1);
```

## Callers

- `1ffa1564 FUN_1ffa1564`
- `1ff9dd28 FUN_1ff9dd28`
- `1ff9fe7c FUN_1ff9fe7c`

## Callees

_Leaf: no resolved direct calls._

## Referenced data

- `1ff9eac8 undefined4`

## Decompiled body

```c
uint FUN_1ff9eaa4(uint *param_1)

{
  uint uVar1;
  
  uVar1 = *param_1;
  return (uVar1 & 1) << 4 | (uVar1 & 0xff0) << 6 | uVar1 & 0xc | DAT_1ff9eac8;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
