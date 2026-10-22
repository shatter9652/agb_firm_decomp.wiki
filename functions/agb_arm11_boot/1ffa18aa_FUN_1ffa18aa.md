# `FUN_1ffa18aa`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa18aa` |
| Size | `0xc` bytes |
| Kind | leaf |
| Source | [`1ffa18aa_FUN_1ffa18aa.c`](../../../src/agb_arm11_boot/c/1ffa18aa_FUN_1ffa18aa.c) |

## Signature

```c
undefined4 FUN_1ffa18aa(byte *param_1,byte *param_2);
```

## Callers

- `1ffa566c FUN_1ffa566c`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ffa18aa(byte *param_1,byte *param_2)

{
  *param_2 = *param_2 | *param_1;
  return 1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
