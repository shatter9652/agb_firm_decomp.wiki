# `FUN_0800edfc`

| | |
|---|---|
| Module | [`agb_arm9_stub`](../../processes/agb_arm9_stub.md) |
| Address | `0800edfc` |
| Size | `0x10` bytes |
| Kind | wrapper (single call) |
| Source | [`0800edfc_FUN_0800edfc.c`](../../../src/agb_arm9_stub/c/0800edfc_FUN_0800edfc.c) |

## Signature

```c
void FUN_0800edfc(undefined4 param_1,undefined4 param_2);
```

## Callers

- `0800ee1c FUN_0800ee1c`

## Callees

- `0800e8d0 FUN_0800e8d0`

## Referenced data

- `0800ee0c undefined4`

## Decompiled body

```c
void FUN_0800edfc(undefined4 param_1,undefined4 param_2)

{
  FUN_0800e8d0(DAT_0800ee0c,param_1,param_2);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
