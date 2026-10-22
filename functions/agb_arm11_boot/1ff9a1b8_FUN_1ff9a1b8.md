# `FUN_1ff9a1b8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9a1b8` |
| Size | `0xe` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9a1b8_FUN_1ff9a1b8.c`](../../../src/agb_arm11_boot/c/1ff9a1b8_FUN_1ff9a1b8.c) |

## Signature

```c
void FUN_1ff9a1b8(undefined4 param_1,undefined4 param_2);
```

## Callers

- `1ff9696c FUN_1ff9696c`
- `1ff992e4 FUN_1ff992e4`

## Callees

- `1ffa52a0 FUN_1ffa52a0`

## Decompiled body

```c
void FUN_1ff9a1b8(undefined4 param_1,undefined4 param_2)

{
  undefined4 local_8 [2];
  
  local_8[0] = param_2;
  FUN_1ffa52a0(param_1,local_8,0);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
