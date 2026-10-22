# `FUN_1ffa3e7a`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa3e7a` |
| Size | `0x14` bytes |
| Kind | leaf |
| Source | [`1ffa3e7a_FUN_1ffa3e7a.c`](../../../src/agb_arm11_boot/c/1ffa3e7a_FUN_1ffa3e7a.c) |

## Signature

```c
undefined4 FUN_1ffa3e7a(int param_1);
```

## Callers

- `1ffa1fb2 FUN_1ffa1fb2`
- `1ff9ed96 FUN_1ff9ed96`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ffa3e7a(int param_1)

{
  if ((*(char *)(param_1 + 0x18) == '\x01') && (0 < *(int *)(param_1 + 0x20))) {
    return 1;
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
