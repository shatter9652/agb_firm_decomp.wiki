# `FUN_1ffa57a0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa57a0` |
| Size | `0x8` bytes |
| Kind | leaf |
| Source | [`1ffa57a0_FUN_1ffa57a0.c`](../../../src/agb_arm11_boot/c/1ffa57a0_FUN_1ffa57a0.c) |

## Signature

```c
void FUN_1ffa57a0(undefined4 param_1);
```

## Callers

- `1ffa0bac FUN_1ffa0bac`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ffa57a0(undefined4 param_1)

{
  coproc_moveto_User_R_Thread_and_Process_ID(param_1);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
