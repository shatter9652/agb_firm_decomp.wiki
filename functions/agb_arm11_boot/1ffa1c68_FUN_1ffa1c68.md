# `FUN_1ffa1c68`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa1c68` |
| Size | `0xe` bytes |
| Kind | leaf |
| Source | [`1ffa1c68_FUN_1ffa1c68.c`](../../../src/agb_arm11_boot/c/1ffa1c68_FUN_1ffa1c68.c) |

## Signature

```c
undefined4 FUN_1ffa1c68(undefined4 *param_1,undefined4 *param_2);
```

## Callers

- `1ffa5ae0 FUN_1ffa5ae0`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ffa1c68(undefined4 *param_1,undefined4 *param_2)

{
  *(undefined4 *)*param_1 = *param_2;
  *param_2 = *param_1;
  return 1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
