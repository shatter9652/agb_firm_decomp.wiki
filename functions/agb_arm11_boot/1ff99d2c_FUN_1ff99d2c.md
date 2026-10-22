# `FUN_1ff99d2c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff99d2c` |
| Size | `0x24` bytes |
| Kind | regular |
| Source | [`1ff99d2c_FUN_1ff99d2c.c`](../../../src/agb_arm11_boot/c/1ff99d2c_FUN_1ff99d2c.c) |

## Signature

```c
undefined4 FUN_1ff99d2c(int param_1);
```

## Callers

- `1ff98c5c FUN_1ff98c5c`

## Callees

- `1ff9f414 FUN_1ff9f414`
- `1ff9b0bc FUN_1ff9b0bc`

## Decompiled body

```c
undefined4 FUN_1ff99d2c(int param_1)

{
  int iVar1;
  undefined4 uVar2;
  int iVar3;
  
  iVar3 = *(int *)(param_1 + 0x80);
  if ((iVar3 != 0) && (iVar1 = FUN_1ff9f414(iVar3), iVar1 != 0)) {
    uVar2 = FUN_1ff9b0bc(*(undefined4 *)(iVar3 + 0x38),param_1);
    return uVar2;
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
