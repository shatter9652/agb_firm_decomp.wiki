# `FUN_1ff9aecc`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9aecc` |
| Size | `0x4a` bytes |
| Kind | regular |
| Source | [`1ff9aecc_FUN_1ff9aecc.c`](../../../src/agb_arm11_boot/c/1ff9aecc_FUN_1ff9aecc.c) |

## Signature

```c
int FUN_1ff9aecc(int param_1,int param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `1ff99f3c FUN_1ff99f3c`

## Callees

- `1ff9d5a4 FUN_1ff9d5a4`
- `1ff9bc50 FUN_1ff9bc50`
- `1ff9faec FUN_1ff9faec`
- `1ff9f3bc FUN_1ff9f3bc`

## Decompiled body

```c
int FUN_1ff9aecc(int param_1,int param_2,undefined4 param_3,undefined4 param_4)

{
  int iVar1;
  undefined4 uStack_10;
  
  uStack_10 = param_4;
  FUN_1ff9faec(&uStack_10,param_1 + 0x400);
  if (0x5f < param_2 - 0x20U) {
    FUN_1ff9f3bc(&uStack_10);
    return 0;
  }
  iVar1 = FUN_1ff9bc50(param_1,param_2);
  if (iVar1 == 0) {
    iVar1 = 0;
  }
  else {
    iVar1 = iVar1 + -0x14;
    if (iVar1 != 0) {
      FUN_1ff9d5a4(iVar1);
    }
  }
  FUN_1ff9f3bc(&uStack_10);
  return iVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
