# `FUN_1ff9ed48`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9ed48` |
| Size | `0xa` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9ed48_FUN_1ff9ed48.c`](../../../src/agb_arm11_boot/c/1ff9ed48_FUN_1ff9ed48.c) |

## Signature

```c
void FUN_1ff9ed48(undefined4 param_1,int param_2);
```

## Callers

- `1ff9f1f8 FUN_1ff9f1f8`
- `1ffa21a4 FUN_1ffa21a4`
- `1ffa0cf0 FUN_1ffa0cf0`

## Callees

- `1ff9e9f8 FUN_1ff9e9f8`

## Decompiled body

```c
void FUN_1ff9ed48(undefined4 param_1,int param_2)

{
  FUN_1ff9e9f8(param_1,param_2 + 8);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
