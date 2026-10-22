# `FUN_0800abbc`

| | |
|---|---|
| Module | [`agb_arm9_stub`](../../processes/agb_arm9_stub.md) |
| Address | `0800abbc` |
| Size | `0x36` bytes |
| Kind | regular |
| Source | [`0800abbc_FUN_0800abbc.c`](../../../src/agb_arm9_stub/c/0800abbc_FUN_0800abbc.c) |

## Signature

```c
undefined4 * FUN_0800abbc(undefined4 *param_1,int param_2);
```

## Callers

- `0800a278 FUN_0800a278`

## Callees

- `0800d294 FUN_0800d294`
- `0800d2a8 FUN_0800d2a8`
- `0800c524 FUN_0800c524`
- `0800bcd4 FUN_0800bcd4`

## Referenced data

- `0800abf4 undefined4`

## Decompiled body

```c
undefined4 * FUN_0800abbc(undefined4 *param_1,int param_2)

{
  int *piVar1;
  int iVar2;
  
  piVar1 = (int *)(param_2 + 0xc);
  *param_1 = piVar1;
  iVar2 = *DAT_0800abf4;
  FUN_0800d294();
  if (*piVar1 == 0) {
    *piVar1 = iVar2;
    FUN_0800d2a8();
  }
  else {
    FUN_0800d2a8();
    FUN_0800bcd4(piVar1);
  }
  FUN_0800c524();
  param_1[1] = param_2;
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
