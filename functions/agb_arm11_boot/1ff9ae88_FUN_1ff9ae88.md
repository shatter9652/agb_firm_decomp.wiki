# `FUN_1ff9ae88`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9ae88` |
| Size | `0x40` bytes |
| Kind | regular |
| Source | [`1ff9ae88_FUN_1ff9ae88.c`](../../../src/agb_arm11_boot/c/1ff9ae88_FUN_1ff9ae88.c) |

## Signature

```c
undefined4 FUN_1ff9ae88(int param_1,int param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `1ff9f198 FUN_1ff9f198`

## Callees

- `1ff9f3ca FUN_1ff9f3ca`
- `1ff9bc0c FUN_1ff9bc0c`
- `1ff9faec FUN_1ff9faec`
- `1ff9f3bc FUN_1ff9f3bc`
- `1ff9b7d0 FUN_1ff9b7d0`

## Referenced data

- `1ff9aec8 undefined4`

## Decompiled body

```c
undefined4 FUN_1ff9ae88(int param_1,int param_2,undefined4 param_3,undefined4 param_4)

{
  undefined4 uVar1;
  undefined4 uStack_10;
  
  uStack_10 = param_4;
  FUN_1ff9faec(&uStack_10,param_1 + 0x400);
  if (param_2 - 0x20U < 0x60) {
    uVar1 = FUN_1ff9bc0c(param_1,param_2);
  }
  else if (param_2 == 0xf) {
    uVar1 = FUN_1ff9b7d0();
  }
  else {
    uVar1 = FUN_1ff9f3ca(DAT_1ff9aec8);
  }
  FUN_1ff9f3bc(&uStack_10);
  return uVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
