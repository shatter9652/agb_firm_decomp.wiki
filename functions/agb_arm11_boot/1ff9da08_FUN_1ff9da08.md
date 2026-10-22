# `FUN_1ff9da08`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9da08` |
| Size | `0x3c` bytes |
| Kind | regular |
| Source | [`1ff9da08_FUN_1ff9da08.c`](../../../src/agb_arm11_boot/c/1ff9da08_FUN_1ff9da08.c) |

## Signature

```c
void FUN_1ff9da08(undefined4 param_1,int param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `1ff9c108 FUN_1ff9c108`
- `1ff9bd2c FUN_1ff9bd2c`
- `1ff9b068 FUN_1ff9b068`
- `1ff99d50 FUN_1ff99d50`
- `1ff99e08 FUN_1ff99e08`
- `1ff9b0bc FUN_1ff9b0bc`

## Callees

- `1ff9f55c FUN_1ff9f55c`
- `1ff9f2d0 FUN_1ff9f2d0`
- `1ff9dbb8 FUN_1ff9dbb8`
- `1ff9fbd4 FUN_1ff9fbd4`
- `1ff9e730 FUN_1ff9e730`
- `1ff9f5c4 FUN_1ff9f5c4`

## Referenced data

- `1ff9da44 undefined4`
- `1ff9da48 undefined4`
- `1ff9da4c undefined4`

## Decompiled body

```c
void FUN_1ff9da08(undefined4 param_1,int param_2,undefined4 param_3,undefined4 param_4)

{
  int iVar1;
  int iVar2;
  undefined4 local_10;
  
  local_10 = param_4;
  FUN_1ff9f55c(DAT_1ff9da44);
  iVar2 = FUN_1ff9f2d0();
  iVar1 = DAT_1ff9da48;
  if (iVar2 == param_2) {
    local_10 = FUN_1ff9e730();
    FUN_1ff9dbb8(*(undefined4 *)(iVar1 + 8));
    FUN_1ff9fbd4(&local_10);
  }
  else {
    *(undefined1 *)(DAT_1ff9da4c + 0xc) = 1;
    *(undefined1 *)(*(int *)(iVar1 + 8) + 0xe) = 1;
  }
  FUN_1ff9f5c4(DAT_1ff9da44);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
