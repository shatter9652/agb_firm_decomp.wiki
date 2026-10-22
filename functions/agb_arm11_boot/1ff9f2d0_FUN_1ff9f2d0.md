# `FUN_1ff9f2d0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9f2d0` |
| Size | `0xc` bytes |
| Kind | leaf |
| Source | [`1ff9f2d0_FUN_1ff9f2d0.c`](../../../src/agb_arm11_boot/c/1ff9f2d0_FUN_1ff9f2d0.c) |

## Signature

```c
uint FUN_1ff9f2d0(void);
```

## Callers

- `1ff9cd00 FUN_1ff9cd00`
- `1ff9ca2c FUN_1ff9ca2c`
- `1ff9e748 FUN_1ff9e748`
- `1ff99e08 FUN_1ff99e08`
- `1ffa2b08 FUN_1ffa2b08`
- `1ff9eb54 FUN_1ff9eb54`
- `1ff9696c FUN_1ff9696c`
- `1ffa2ea4 FUN_1ffa2ea4`
- `1ff9b068 FUN_1ff9b068`
- `1ffa13a8 FUN_1ffa13a8`
- `1ff9aa84 FUN_1ff9aa84`
- `1ff99d50 FUN_1ff99d50`
- `1ff9fe04 FUN_1ff9fe04`
- `1ff9d850 FUN_1ff9d850`
- `1ffa0edc FUN_1ffa0edc`
- `1ffa2a68 FUN_1ffa2a68`
- `1ff9da08 FUN_1ff9da08`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
uint FUN_1ff9f2d0(void)

{
  uint uVar1;
  undefined4 in_cr0;
  
  uVar1 = coproc_movefrom_Identification_registers(5,in_cr0);
  return uVar1 & 3;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
