# `FUN_1ff9e73c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9e73c` |
| Size | `0xc` bytes |
| Kind | leaf |
| Source | [`1ff9e73c_FUN_1ff9e73c.c`](../../../src/agb_arm11_boot/c/1ff9e73c_FUN_1ff9e73c.c) |

## Signature

```c
int FUN_1ff9e73c(void);
```

## Callers

- `1ff97cec FUN_1ff97cec`
- `1ff9e464 FUN_1ff9e464`
- `1ff98c5c FUN_1ff98c5c`
- `1ff9e420 FUN_1ff9e420`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
int FUN_1ff9e73c(void)

{
  char in_NG;
  char in_ZR;
  char in_CY;
  char in_OV;
  byte in_Q;
  
  enableIRQinterrupts();
  return (uint)(byte)(in_NG << 4 | in_ZR << 3 | in_CY << 2 | in_OV << 1 | in_Q) << 0x1b;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
