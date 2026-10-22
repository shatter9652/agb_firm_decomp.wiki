# `FUN_1ff9b0bc`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9b0bc` |
| Size | `0x26` bytes |
| Kind | regular |
| Source | [`1ff9b0bc_FUN_1ff9b0bc.c`](../../../src/agb_arm11_boot/c/1ff9b0bc_FUN_1ff9b0bc.c) |

## Signature

```c
undefined4 FUN_1ff9b0bc(undefined4 param_1,int param_2);
```

## Callers

- `1ff99d2c FUN_1ff99d2c`

## Callees

- `1ff9e148 FUN_1ff9e148`
- `1ff9da08 FUN_1ff9da08`

## Decompiled body

```c
undefined4 FUN_1ff9b0bc(undefined4 param_1,int param_2)

{
  if (*(char *)(*(int *)(param_2 + 0x38) + 6) != '\0') {
    *(undefined1 *)(*(int *)(param_2 + 0x38) + 6) = 0;
    FUN_1ff9e148(param_2,1);
    FUN_1ff9da08(param_1,*(undefined4 *)(param_2 + 0x70));
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
