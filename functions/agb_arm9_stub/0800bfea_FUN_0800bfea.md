# `FUN_0800bfea`

| | |
|---|---|
| Module | [`agb_arm9_stub`](../../processes/agb_arm9_stub.md) |
| Address | `0800bfea` |
| Size | `0x1c` bytes |
| Kind | wrapper (single call) |
| Source | [`0800bfea_FUN_0800bfea.c`](../../../src/agb_arm9_stub/c/0800bfea_FUN_0800bfea.c) |

## Signature

```c
int FUN_0800bfea(undefined4 *param_1,undefined4 *param_2);
```

## Callers

- `0800e6d0 FUN_0800e6d0`
- `0800f990 FUN_0800f990`
- `0800fc38 FUN_0800fc38`

## Callees

- `0800c1a0 FUN_0800c1a0`

## Decompiled body

```c
int FUN_0800bfea(undefined4 *param_1,undefined4 *param_2)

{
  int iVar1;
  
  *param_1 = *param_2;
  iVar1 = FUN_0800c1a0(param_1 + 1,param_2 + 1);
  iVar1 = FUN_0800c1a0(iVar1 + 0xc,param_2 + 4);
  return iVar1 + -0x10;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
