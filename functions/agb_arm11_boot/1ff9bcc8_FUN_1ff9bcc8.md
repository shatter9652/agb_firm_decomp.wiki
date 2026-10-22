# `FUN_1ff9bcc8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9bcc8` |
| Size | `0x5e` bytes |
| Kind | regular |
| Source | [`1ff9bcc8_FUN_1ff9bcc8.c`](../../../src/agb_arm11_boot/c/1ff9bcc8_FUN_1ff9bcc8.c) |

## Signature

```c
undefined4 FUN_1ff9bcc8(int param_1,int param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `1ff9af9c FUN_1ff9af9c`

## Callees

- `1ffa0394 FUN_1ffa0394`
- `1ff9f454 FUN_1ff9f454`
- `1ff9e298 FUN_1ff9e298`
- `1ff9e868 FUN_1ff9e868`
- `1ff9f446 FUN_1ff9f446`
- `1ff9d7b8 FUN_1ff9d7b8`
- `1ff9d99c FUN_1ff9d99c`

## Referenced data

- `1ff9bd28 undefined4`

## Decompiled body

```c
undefined4 FUN_1ff9bcc8(int param_1,int param_2,undefined4 param_3,undefined4 param_4)

{
  int iVar1;
  int iVar2;
  undefined4 uVar3;
  undefined8 uVar4;
  undefined4 local_18;
  
  local_18 = param_4;
  iVar1 = FUN_1ff9d99c(param_2);
  if (iVar1 == 0) {
    uVar4 = FUN_1ff9f446(DAT_1ff9bd28);
    iVar2 = (int)uVar4;
    iVar1 = (int)((ulonglong)uVar4 >> 0x20);
    if (iVar2 != 0) {
      iVar1 = iVar2;
    }
    *(int *)(param_2 + 0x38) = iVar2;
    iVar1 = FUN_1ff9d99c(param_2,iVar1);
    if (iVar1 == 0) {
      uVar3 = FUN_1ff9d7b8();
      return uVar3;
    }
    FUN_1ffa0394(*(undefined4 *)(param_2 + 0x38),param_2);
    uVar3 = *(undefined4 *)(param_2 + 0x38);
    FUN_1ff9e298(&local_18,param_1 + 0x5c);
    iVar1 = FUN_1ff9e868();
    *(undefined4 *)(iVar1 + 8) = uVar3;
    FUN_1ff9f454(param_1 + 0x5c,local_18,iVar1);
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
