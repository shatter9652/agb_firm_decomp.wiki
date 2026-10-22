# `FUN_1ffac9d0`

| | |
|---|---|
| Module | [`agb_arm11_entry`](../../processes/agb_arm11_entry.md) |
| Address | `1ffac9d0` |
| Size | `0x10` bytes |
| Kind | wrapper (single call) |
| Source | [`1ffac9d0_FUN_1ffac9d0.c`](../../../src/agb_arm11_entry/c/1ffac9d0_FUN_1ffac9d0.c) |

## Signature

```c
void FUN_1ffac9d0(void);
```

## Callers

- `1ffac7ac FUN_1ffac7ac`

## Callees

- `1ffad08c thunk_EXT_FUN_fff46776`

## Referenced data

- `1ffac9e0 undefined4`
- `1ffac9e4 undefined4`

## Decompiled body

```c
void FUN_1ffac9d0(void)

{
  thunk_EXT_FUN_fff46776(DAT_1ffac9e4,DAT_1ffac9e0,8,1);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
