# `FUN_0800dfae`

| | |
|---|---|
| Module | [`agb_arm9_stub`](../../processes/agb_arm9_stub.md) |
| Address | `0800dfae` |
| Size | `0x20` bytes |
| Kind | regular |
| Source | [`0800dfae_FUN_0800dfae.c`](../../../src/agb_arm9_stub/c/0800dfae_FUN_0800dfae.c) |

## Signature

```c
void FUN_0800dfae(int param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `0800d2b0 FUN_0800d2b0`
- `0800e0c0 FUN_0800e0c0`

## Callees

- `0800ddc0 FUN_0800ddc0`
- `0800e01e FUN_0800e01e`

## Decompiled body

```c
void FUN_0800dfae(int param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4)

{
  int iVar1;
  undefined4 uStack_10;
  
  uStack_10 = param_4;
  if ((*(int *)(param_1 + 8) < 2) || (iVar1 = FUN_0800e01e(param_1 + 8,&uStack_10), iVar1 == 0)) {
    FUN_0800ddc0(param_1);
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
