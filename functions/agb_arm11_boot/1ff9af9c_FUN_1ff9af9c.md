# `FUN_1ff9af9c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9af9c` |
| Size | `0x4e` bytes |
| Kind | regular |
| Source | [`1ff9af9c_FUN_1ff9af9c.c`](../../../src/agb_arm11_boot/c/1ff9af9c_FUN_1ff9af9c.c) |

## Signature

```c
undefined4 FUN_1ff9af9c(undefined4 param_1,int param_2);
```

## Callers

- `1ff99ce0 FUN_1ff99ce0`

## Callees

- `1ff9f55c FUN_1ff9f55c`
- `1ff9c008 FUN_1ff9c008`
- `1ff9e8ac FUN_1ff9e8ac`
- `1ff9d7c8 FUN_1ff9d7c8`
- `1ff9bcc8 FUN_1ff9bcc8`
- `1ff9f5c4 FUN_1ff9f5c4`

## Referenced data

- `1ff9afec undefined4`
- `1ff9aff0 undefined4`
- `1ff9aff4 undefined4`

## Decompiled body

```c
undefined4 FUN_1ff9af9c(undefined4 param_1,int param_2)

{
  int *piVar1;
  
  FUN_1ff9bcc8();
  piVar1 = DAT_1ff9afec;
  if (*(int *)(*(int *)(param_2 + 0x80) + 0x80) == param_2) {
    FUN_1ff9f55c(DAT_1ff9aff0);
    FUN_1ff9c008(param_1);
    FUN_1ff9d7c8(param_1,param_2);
    if (*DAT_1ff9aff4 == param_2) {
      FUN_1ff9e8ac(piVar1[2]);
    }
    FUN_1ff9f5c4(DAT_1ff9aff0);
  }
  *(undefined4 *)(*(int *)(param_2 + 0x38) + 0x10) = *(undefined4 *)(*piVar1 + 0x84);
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
