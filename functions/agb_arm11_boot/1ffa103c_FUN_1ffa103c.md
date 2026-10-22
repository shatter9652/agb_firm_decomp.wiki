# `FUN_1ffa103c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa103c` |
| Size | `0x14` bytes |
| Kind | leaf |
| Source | [`1ffa103c_FUN_1ffa103c.c`](../../../src/agb_arm11_boot/c/1ffa103c_FUN_1ffa103c.c) |

## Signature

```c
undefined4 FUN_1ffa103c(int param_1,int param_2);
```

## Callers

- `1ffa0690 FUN_1ffa0690`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ffa103c(int param_1,int param_2)

{
  if ((*(char *)(param_1 + 0x1e) != '\0') && (*(int *)(param_1 + 0x20) == param_2)) {
    return 1;
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
