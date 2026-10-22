# `FUN_1ffa39e0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa39e0` |
| Size | `0x6e` bytes |
| Kind | regular |
| Source | [`1ffa39e0_FUN_1ffa39e0.c`](../../../src/agb_arm11_boot/c/1ffa39e0_FUN_1ffa39e0.c) |

## Signature

```c
void FUN_1ffa39e0(undefined4 param_1,int param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `1ffa1f56 FUN_1ffa1f56`

## Callees

- `1ffa3944 FUN_1ffa3944`
- `1ff9f6f4 FUN_1ff9f6f4`
- `1ff9f85a FUN_1ff9f85a`
- `1ff9f758 FUN_1ff9f758`
- `1ff9f718 FUN_1ff9f718`
- `1ff9f6fe FUN_1ff9f6fe`

## Decompiled body

```c
void FUN_1ffa39e0(undefined4 param_1,int param_2,undefined4 param_3,undefined4 param_4)

{
  undefined4 uVar1;
  int iVar2;
  int iVar3;
  int iStack_20;
  undefined4 uStack_1c;
  undefined4 uStack_18;
  
  iStack_20 = param_2;
  uStack_1c = param_3;
  uStack_18 = param_4;
  uVar1 = FUN_1ff9f6f4();
  iVar2 = FUN_1ff9f758(param_2);
  iVar3 = FUN_1ff9f85a(param_2);
  if ((iVar2 != 0) &&
     (FUN_1ff9f718(uVar1,*(int *)(param_2 + 4) + 0x30), *(int *)(param_2 + 0x3c) != 0 || iVar3 != 0)
     ) {
    FUN_1ff9f6fe(uVar1,(int)*(short *)(param_2 + 0x14));
  }
  if (*(int *)(param_2 + 0x3c) == 0) {
    if (iVar3 == 0) {
      return;
    }
  }
  else {
    FUN_1ffa3944(&iStack_20,*(undefined4 *)(param_2 + 8));
    FUN_1ff9f718(uVar1,&iStack_20);
    if (iVar3 == 0) {
      return;
    }
    FUN_1ff9f6fe(uVar1,(int)*(short *)(param_2 + 0x14));
  }
  FUN_1ff9f718(uVar1,*(int *)(param_2 + 0xc) + 0x30);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
