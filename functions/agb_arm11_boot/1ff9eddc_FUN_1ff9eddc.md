# `FUN_1ff9eddc`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9eddc` |
| Size | `0x16` bytes |
| Kind | leaf |
| Source | [`1ff9eddc_FUN_1ff9eddc.c`](../../../src/agb_arm11_boot/c/1ff9eddc_FUN_1ff9eddc.c) |

## Signature

```c
uint FUN_1ff9eddc(uint param_1);
```

## Callers

- `1ff9d12c FUN_1ff9d12c`
- `1ff9c39e FUN_1ff9c39e`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
uint FUN_1ff9eddc(uint param_1)

{
  uint uVar1;
  
  if (param_1 != 0) {
    for (uVar1 = 1; (param_1 & uVar1) == 0; uVar1 = uVar1 << 1) {
    }
    return uVar1;
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
