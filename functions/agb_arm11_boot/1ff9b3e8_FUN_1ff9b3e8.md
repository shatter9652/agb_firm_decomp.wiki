# `FUN_1ff9b3e8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9b3e8` |
| Size | `0x3e` bytes |
| Kind | regular |
| Source | [`1ff9b3e8_FUN_1ff9b3e8.c`](../../../src/agb_arm11_boot/c/1ff9b3e8_FUN_1ff9b3e8.c) |

## Signature

```c
int * FUN_1ff9b3e8(int *param_1,int param_2);
```

## Callers

- `1ff99ed4 FUN_1ff99ed4`
- `1ff9aae0 FUN_1ff9aae0`

## Callees

- `1ff9e920 FUN_1ff9e920`
- `1ff9e928 FUN_1ff9e928`
- `1ff9e934 FUN_1ff9e934`
- `1ff9ef8c FUN_1ff9ef8c`

## Referenced data

- `1ff9b428 undefined4`

## Decompiled body

```c
int * FUN_1ff9b3e8(int *param_1,int param_2)

{
  int iVar1;
  int iVar2;
  undefined4 uVar3;
  
  iVar2 = param_2 + 0xc;
  *param_1 = iVar2;
  uVar3 = *DAT_1ff9b428;
  iVar1 = FUN_1ff9e920(iVar2);
  if (iVar1 == 0) {
    iVar1 = FUN_1ff9e928(uVar3,iVar2);
    if (iVar1 == 0) goto LAB_1ff9b41c;
  }
  else {
    FUN_1ff9e928(iVar1,iVar2);
  }
  FUN_1ff9e934(iVar2);
LAB_1ff9b41c:
  FUN_1ff9ef8c();
  param_1[1] = param_2;
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
