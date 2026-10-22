# `FUN_0800cfec`

| | |
|---|---|
| Module | [`agb_arm9_stub`](../../processes/agb_arm9_stub.md) |
| Address | `0800cfec` |
| Size | `0xe` bytes |
| Kind | wrapper (single call) |
| Source | [`0800cfec_FUN_0800cfec.c`](../../../src/agb_arm9_stub/c/0800cfec_FUN_0800cfec.c) |

## Signature

```c
void FUN_0800cfec(int param_1);
```

## Callers

- `080084a0 FUN_080084a0`
- `0800f1b6 FUN_0800f1b6`
- `0800e3c0 FUN_0800e3c0`

## Callees

- `0800a5a4 FUN_0800a5a4`

## Referenced data

- `0800cffc undefined4`

## Decompiled body

```c
void FUN_0800cfec(int param_1)

{
  FUN_0800a5a4(DAT_0800cffc,*(undefined4 *)(param_1 + 0x1c));
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
