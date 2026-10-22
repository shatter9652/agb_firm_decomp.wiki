# `FUN_1ff9efec`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9efec` |
| Size | `0x14` bytes |
| Kind | leaf |
| Source | [`1ff9efec_FUN_1ff9efec.c`](../../../src/agb_arm11_boot/c/1ff9efec_FUN_1ff9efec.c) |

## Signature

```c
undefined4 FUN_1ff9efec(int param_1);
```

## Callers

- `1ff9b85e FUN_1ff9b85e`
- `1ff99654 FUN_1ff99654`
- `1ff9fd10 FUN_1ff9fd10`
- `1ff9b894 FUN_1ff9b894`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ff9efec(int param_1)

{
  if ((*(char *)(param_1 + 0xe1) != '\x01') && (*(char *)(param_1 + 0xe1) != '\x02')) {
    return 0;
  }
  return 1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
