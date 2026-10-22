# `FUN_1ffa5bd8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa5bd8` |
| Size | `0xc` bytes |
| Kind | leaf |
| Source | [`1ffa5bd8_FUN_1ffa5bd8.c`](../../../src/agb_arm11_boot/c/1ffa5bd8_FUN_1ffa5bd8.c) |

## Signature

```c
uint FUN_1ffa5bd8(void);
```

## Callers

- `1ffa2ef8 FUN_1ffa2ef8`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
uint FUN_1ffa5bd8(void)

{
  uint uVar1;
  
  uVar1 = coproc_movefrom_Context_ID();
  return uVar1 & 0xff;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
