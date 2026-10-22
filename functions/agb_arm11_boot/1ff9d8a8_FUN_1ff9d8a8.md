# `FUN_1ff9d8a8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9d8a8` |
| Size | `0xdc` bytes |
| Kind | regular |
| Source | [`1ff9d8a8_FUN_1ff9d8a8.c`](../../../src/agb_arm11_boot/c/1ff9d8a8_FUN_1ff9d8a8.c) |

## Signature

```c
longlong FUN_1ff9d8a8(int param_1,undefined4 param_2,int param_3,undefined4 param_4);
```

## Callers

- `1ff99d50 FUN_1ff99d50`
- `1ff99e08 FUN_1ff99e08`
- `1ff9be2c FUN_1ff9be2c`

## Callees

- `1ff9f55c FUN_1ff9f55c`
- `1ff9c008 FUN_1ff9c008`
- `1ff9e298 FUN_1ff9e298`
- `1ff9e8ac FUN_1ff9e8ac`
- `1ff9d7c8 FUN_1ff9d7c8`
- `1ff9d99c FUN_1ff9d99c`
- `1ff9e2a6 FUN_1ff9e2a6`
- `1ff9f5c4 FUN_1ff9f5c4`
- `1ff9d990 FUN_1ff9d990`

## Referenced data

- `1ff9d984 undefined4`
- `1ff9d988 undefined4`
- `1ff9d98c undefined4`

## Decompiled body

```c
longlong FUN_1ff9d8a8(int param_1,undefined4 param_2,int param_3,undefined4 param_4)

{
  bool bVar1;
  int iVar2;
  int iVar3;
  uint uVar4;
  int local_1c;
  undefined4 uStack_18;
  
  local_1c = param_3;
  uStack_18 = param_4;
  FUN_1ff9f55c(DAT_1ff9d984);
  bVar1 = false;
  *(undefined4 *)(param_1 + 0x28) = param_2;
  FUN_1ff9c008(param_1);
  uVar4 = param_1 + 0x5c;
  local_1c = *(int *)(param_1 + 0x60);
  while( true ) {
    FUN_1ff9e298(&uStack_18,uVar4);
    iVar2 = FUN_1ff9e2a6(&local_1c,&uStack_18);
    if (iVar2 == 0) break;
    iVar2 = **(int **)(local_1c + 8);
    if ((*(int *)(param_1 + 0x28) != iVar2) && (iVar3 = FUN_1ff9d99c(iVar2), iVar3 != 0)) {
      if (*DAT_1ff9d988 == iVar2) {
        bVar1 = true;
      }
      else {
        *(undefined1 *)(*(int *)(iVar2 + 0x38) + 5) = 1;
        FUN_1ff9d7c8(param_1,iVar2);
      }
    }
    FUN_1ff9d990(&uStack_18,&local_1c,0);
  }
  if (bVar1) {
    local_1c = *(int *)(param_1 + 0x60);
    while( true ) {
      FUN_1ff9e298(&uStack_18,uVar4);
      iVar2 = FUN_1ff9e2a6(&local_1c,&uStack_18);
      if (iVar2 == 0) break;
      iVar2 = **(int **)(local_1c + 8);
      if (((-1 < (int)((uint)*(byte *)(iVar2 + 0x34) << 0x18)) &&
          (*(int *)(param_1 + 0x28) != iVar2)) && (iVar3 = FUN_1ff9d99c(iVar2), iVar3 != 0)) {
        *(undefined1 *)(*(int *)(iVar2 + 0x38) + 5) = 1;
        FUN_1ff9d7c8(param_1,iVar2);
      }
      FUN_1ff9d990(&uStack_18,&local_1c,0);
    }
    FUN_1ff9e8ac(*(undefined4 *)(DAT_1ff9d98c + 8));
  }
  FUN_1ff9f5c4(DAT_1ff9d984);
  return (ulonglong)uVar4 << 0x20;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
