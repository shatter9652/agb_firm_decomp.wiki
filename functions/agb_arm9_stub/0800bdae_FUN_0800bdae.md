# `FUN_0800bdae`

| | |
|---|---|
| Module | [`agb_arm9_stub`](../../processes/agb_arm9_stub.md) |
| Address | `0800bdae` |
| Size | `0x26` bytes |
| Kind | regular |
| Source | [`0800bdae_FUN_0800bdae.c`](../../../src/agb_arm9_stub/c/0800bdae_FUN_0800bdae.c) |

## Signature

```c
void FUN_0800bdae(int param_1,int param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `0800c9b0 FUN_0800c9b0`
- `0800a546 FUN_0800a546`
- `0800c948 FUN_0800c948`

## Callees

- `0800a528 FUN_0800a528`
- `0800a56e FUN_0800a56e`
- `0800c83c FUN_0800c83c`

## Decompiled body

```c
void FUN_0800bdae(int param_1,int param_2,undefined4 param_3,undefined4 param_4)

{
  FUN_0800a528();
  *(undefined4 *)(param_2 + 8) = param_3;
  *(undefined4 *)(param_2 + 0xc) = param_4;
  FUN_0800a56e(param_1,param_2);
  if (*(int *)(param_1 + 0x14) == param_2) {
    FUN_0800c83c(param_1);
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
