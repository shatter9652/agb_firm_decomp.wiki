# `FUN_1ffa11d0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa11d0` |
| Size | `0xa` bytes |
| Kind | wrapper (single call) |
| Source | [`1ffa11d0_FUN_1ffa11d0.c`](../../../src/agb_arm11_boot/c/1ffa11d0_FUN_1ffa11d0.c) |

## Signature

```c
void FUN_1ffa11d0(undefined4 param_1,undefined4 param_2);
```

## Callers

- `1ffa0c7c FUN_1ffa0c7c`
- `1ff9f5c4 FUN_1ff9f5c4`

## Callees

- `1ffa56b8 FUN_1ffa56b8`

## Decompiled body

```c
void FUN_1ffa11d0(undefined4 param_1,undefined4 param_2)

{
  FUN_1ffa56b8(param_1,param_2,0);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
