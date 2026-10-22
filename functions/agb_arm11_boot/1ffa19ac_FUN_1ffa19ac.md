# `FUN_1ffa19ac`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa19ac` |
| Size | `0x10` bytes |
| Kind | wrapper (single call) |
| Source | [`1ffa19ac_FUN_1ffa19ac.c`](../../../src/agb_arm11_boot/c/1ffa19ac_FUN_1ffa19ac.c) |

## Signature

```c
void FUN_1ffa19ac(int param_1);
```

## Callers

- `1ffa1204 FUN_1ffa1204`

## Callees

- `1ffa1bfc FUN_1ffa1bfc`

## Decompiled body

```c
void FUN_1ffa19ac(int param_1)

{
  FUN_1ffa1bfc(param_1 + 0x20);
  *(undefined1 *)(param_1 + 0xc) = 1;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
