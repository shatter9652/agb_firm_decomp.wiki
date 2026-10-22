# `FUN_1ff9fd8e`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9fd8e` |
| Size | `0x6e` bytes |
| Kind | regular |
| Source | [`1ff9fd8e_FUN_1ff9fd8e.c`](../../../src/agb_arm11_boot/c/1ff9fd8e_FUN_1ff9fd8e.c) |

## Signature

```c
undefined4 FUN_1ff9fd8e(int param_1);
```

## Callers

- `1ff9b814 FUN_1ff9b814`

## Callees

- `1ff9fc2c FUN_1ff9fc2c`
- `1ffa0e6c FUN_1ffa0e6c`
- `1ff9e40c FUN_1ff9e40c`
- `1ffa0e58 FUN_1ffa0e58`
- `1ff9f4f0 FUN_1ff9f4f0`
- `1ffa0e48 FUN_1ffa0e48`

## Decompiled body

```c
undefined4 FUN_1ff9fd8e(int param_1)

{
  int iVar1;
  char *pcVar2;
  
  pcVar2 = (char *)(param_1 + 0xe0);
  do {
    iVar1 = FUN_1ffa0e6c();
    if (iVar1 == 0) {
      iVar1 = FUN_1ffa0e58((int)*pcVar2);
      if (iVar1 != 0) {
        iVar1 = (int)*pcVar2;
        goto LAB_1ff9fdb8;
      }
    }
    else {
LAB_1ff9fdb8:
      FUN_1ff9f4f0(iVar1);
    }
    iVar1 = FUN_1ffa0e48((int)*pcVar2);
    if (iVar1 != 0) {
      return 0;
    }
    iVar1 = FUN_1ff9e40c((int)*pcVar2);
    if (iVar1 == 7) {
      iVar1 = FUN_1ff9fc2c((int)*pcVar2);
      if (iVar1 != (*(int *)(param_1 + 0xd8) - *(int *)(param_1 + 0xac)) + *(int *)(param_1 + 0xb0))
      {
        return 0;
      }
      return 1;
    }
    if (iVar1 == 0) {
      return 0;
    }
  } while( true );
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
