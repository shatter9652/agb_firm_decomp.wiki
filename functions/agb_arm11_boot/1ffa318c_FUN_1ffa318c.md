# `FUN_1ffa318c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa318c` |
| Size | `0x1a` bytes |
| Kind | wrapper (single call) |
| Source | [`1ffa318c_FUN_1ffa318c.c`](../../../src/agb_arm11_boot/c/1ffa318c_FUN_1ffa318c.c) |

## Signature

```c
undefined4 FUN_1ffa318c(int param_1);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `1ffa2ea4 FUN_1ffa2ea4`

## Decompiled body

```c
undefined4 FUN_1ffa318c(int param_1)

{
  int iVar1;
  
  iVar1 = *(int *)(param_1 + 4);
  if (iVar1 != 0) {
    *(undefined4 *)(param_1 + 4) = 0;
    FUN_1ffa2ea4(iVar1,*(undefined1 *)(param_1 + 0xc),*(undefined4 *)(param_1 + 8));
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
