# `FUN_1ff9ebbc`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9ebbc` |
| Size | `0x32` bytes |
| Kind | regular |
| Source | [`1ff9ebbc_FUN_1ff9ebbc.c`](../../../src/agb_arm11_boot/c/1ff9ebbc_FUN_1ff9ebbc.c) |

## Signature

```c
void FUN_1ff9ebbc(undefined4 param_1);
```

## Callers

- `1ffa1678 FUN_1ffa1678`

## Callees

- `1ff9e920 FUN_1ff9e920`
- `1ff9e928 FUN_1ff9e928`
- `1ff9e934 FUN_1ff9e934`
- `1ff9ef8c FUN_1ff9ef8c`

## Referenced data

- `1ff9ebf0 undefined4`

## Decompiled body

```c
void FUN_1ff9ebbc(undefined4 param_1)

{
  int iVar1;
  undefined4 uVar2;
  
  uVar2 = *DAT_1ff9ebf0;
  iVar1 = FUN_1ff9e920(param_1);
  if (iVar1 == 0) {
    iVar1 = FUN_1ff9e928(uVar2,param_1);
    if (iVar1 == 0) goto LAB_1ff9ebe8;
  }
  else {
    FUN_1ff9e928(iVar1,param_1);
  }
  FUN_1ff9e934(param_1);
LAB_1ff9ebe8:
  FUN_1ff9ef8c();
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
