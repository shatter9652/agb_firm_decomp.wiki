# `FUN_1ff9b3c0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9b3c0` |
| Size | `0x10` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9b3c0_FUN_1ff9b3c0.c`](../../../src/agb_arm11_boot/c/1ff9b3c0_FUN_1ff9b3c0.c) |

## Signature

```c
void FUN_1ff9b3c0(int param_1,undefined4 param_2);
```

## Callers

- `1ff9b920 FUN_1ff9b920`
- `1ff9d31c FUN_1ff9d31c`

## Callees

- `1ffa52a0 FUN_1ffa52a0`

## Decompiled body

```c
void FUN_1ff9b3c0(int param_1,undefined4 param_2)

{
  undefined4 local_8 [2];
  
  local_8[0] = param_2;
  FUN_1ffa52a0(param_1 + 0x40,local_8,0);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
