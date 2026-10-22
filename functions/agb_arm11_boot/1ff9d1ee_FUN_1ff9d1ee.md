# `FUN_1ff9d1ee`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9d1ee` |
| Size | `0x40` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9d1ee_FUN_1ff9d1ee.c`](../../../src/agb_arm11_boot/c/1ff9d1ee_FUN_1ff9d1ee.c) |

## Signature

```c
undefined4 FUN_1ff9d1ee(int param_1,int param_2,int param_3);
```

## Callers

- `1ff99654 FUN_1ff99654`
- `1ff9a434 FUN_1ff9a434`

## Callees

- `1ff9e3c0 FUN_1ff9e3c0`

## Decompiled body

```c
undefined4 FUN_1ff9d1ee(int param_1,int param_2,int param_3)

{
  uint uVar1;
  int iVar2;
  undefined4 uVar3;
  
  param_3 = param_3 - param_2;
  param_2 = *(int *)(param_1 + 0xc) + param_2;
  if ((*(char *)(param_1 + 4) == '\0') && (param_3 != 0)) {
    while( true ) {
      uVar1 = FUN_1ff9e3c0(param_2);
      uVar3 = 0;
      if (uVar1 == 0) break;
      iVar2 = 0x1000 - (uVar1 & 0xfff);
      param_3 = param_3 - iVar2;
      if (param_3 < 1) goto LAB_1ff9d226;
      param_2 = param_2 + iVar2;
    }
  }
  else {
    iVar2 = FUN_1ff9e3c0(param_2);
    uVar3 = 0;
    if (iVar2 != 0) {
LAB_1ff9d226:
      uVar3 = 1;
    }
  }
  return uVar3;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
