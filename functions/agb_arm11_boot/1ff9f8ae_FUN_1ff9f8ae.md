# `FUN_1ff9f8ae`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9f8ae` |
| Size | `0x14` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9f8ae_FUN_1ff9f8ae.c`](../../../src/agb_arm11_boot/c/1ff9f8ae_FUN_1ff9f8ae.c) |

## Signature

```c
int FUN_1ff9f8ae(undefined4 *param_1);
```

## Callers

- `1ff9dbcc FUN_1ff9dbcc`
- `1ff9f000 FUN_1ff9f000`

## Callees

- `1ff9f6f4 FUN_1ff9f6f4`

## Decompiled body

```c
int FUN_1ff9f8ae(undefined4 *param_1)

{
  int iVar1;
  
  *param_1 = 0;
  iVar1 = FUN_1ff9f6f4(param_1 + 1);
  iVar1 = FUN_1ff9f6f4(iVar1 + 0xc);
  return iVar1 + -0x10;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
