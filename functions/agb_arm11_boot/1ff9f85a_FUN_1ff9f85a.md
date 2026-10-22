# `FUN_1ff9f85a`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9f85a` |
| Size | `0x14` bytes |
| Kind | leaf |
| Source | [`1ff9f85a_FUN_1ff9f85a.c`](../../../src/agb_arm11_boot/c/1ff9f85a_FUN_1ff9f85a.c) |

## Signature

```c
undefined4 FUN_1ff9f85a(int param_1);
```

## Callers

- `1ffa39e0 FUN_1ffa39e0`
- `1ffa3772 FUN_1ffa3772`
- `1ffa3972 FUN_1ffa3972`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ff9f85a(int param_1)

{
  if ((*(int *)(param_1 + 0xc) != 0) && (0 < *(int *)(*(int *)(param_1 + 0xc) + 0x20))) {
    return 1;
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
