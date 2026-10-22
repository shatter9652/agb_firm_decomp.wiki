# `FUN_1ffa0fd0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa0fd0` |
| Size | `0x14` bytes |
| Kind | leaf |
| Source | [`1ffa0fd0_FUN_1ffa0fd0.c`](../../../src/agb_arm11_boot/c/1ffa0fd0_FUN_1ffa0fd0.c) |

## Signature

```c
void FUN_1ffa0fd0(uint param_1,uint param_2);
```

## Callers

- `1ffa55b8 FUN_1ffa55b8`

## Callees

_Leaf: no resolved direct calls._

## Referenced data

- `1ffa0fe4 undefined4`

## Decompiled body

```c
void FUN_1ffa0fd0(uint param_1,uint param_2)

{
  *DAT_1ffa0fe4 = (1 << (param_1 & 0xff) & 0xffU) << 0x10 | param_2 & 0x3ff;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
