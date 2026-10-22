# `FUN_1ff9e8fc`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9e8fc` |
| Size | `0xa` bytes |
| Kind | leaf |
| Source | [`1ff9e8fc_FUN_1ff9e8fc.c`](../../../src/agb_arm11_boot/c/1ff9e8fc_FUN_1ff9e8fc.c) |

## Signature

```c
byte FUN_1ff9e8fc(int param_1);
```

## Callers

- `1ff9b238 FUN_1ff9b238`
- `1ffa0bac FUN_1ffa0bac`
- `1ffa12ae FUN_1ffa12ae`
- `1ff98ef0 FUN_1ff98ef0`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
byte FUN_1ff9e8fc(int param_1)

{
  return *(byte *)(param_1 + 0x34) & 0xf;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
