# `FUN_1ffa51b4`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa51b4` |
| Size | `0x8` bytes |
| Kind | leaf |
| Source | [`1ffa51b4_FUN_1ffa51b4.c`](../../../src/agb_arm11_boot/c/1ffa51b4_FUN_1ffa51b4.c) |

## Signature

```c
undefined4 FUN_1ffa51b4(void);
```

## Callers

- `1ff9be2c FUN_1ff9be2c`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ffa51b4(void)

{
  undefined4 uVar1;
  
  uVar1 = coproc_movefrom_Instruction_Fault_Status();
  return uVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
