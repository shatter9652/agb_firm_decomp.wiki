# `FUN_1ff9d7c8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9d7c8` |
| Size | `0x88` bytes |
| Kind | regular |
| Source | [`1ff9d7c8_FUN_1ff9d7c8.c`](../../../src/agb_arm11_boot/c/1ff9d7c8_FUN_1ff9d7c8.c) |

## Signature

```c
undefined4 FUN_1ff9d7c8(undefined4 param_1,int param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `1ff9af9c FUN_1ff9af9c`
- `1ff9d8a8 FUN_1ff9d8a8`

## Callees

- `1ffa0a24 FUN_1ffa0a24`
- `1ff9e148 FUN_1ff9e148`
- `1ffa09b4 FUN_1ffa09b4`
- `1ff9fdfc FUN_1ff9fdfc`
- `1ffa0ae8 FUN_1ffa0ae8`
- `1ffa0954 FUN_1ffa0954`

## Decompiled body

```c
undefined4 FUN_1ff9d7c8(undefined4 param_1,int param_2,undefined4 param_3,undefined4 param_4)

{
  int *piVar1;
  int iVar2;
  undefined4 uVar3;
  undefined4 *puVar4;
  undefined4 uStack_18;
  int iStack_14;
  undefined4 uStack_10;
  undefined4 uStack_c;
  
  puVar4 = &uStack_18;
  uStack_18 = param_1;
  iStack_14 = param_2;
  uStack_10 = param_3;
  uStack_c = param_4;
  piVar1 = (int *)FUN_1ff9fdfc();
  if ((*piVar1 == 0) || (*piVar1 != param_2)) {
    FUN_1ff9e148(param_2,1);
    uVar3 = FUN_1ffa0ae8(&iStack_14);
  }
  else {
    *(undefined1 *)(*(int *)(param_2 + 0x38) + 6) = 1;
    iVar2 = FUN_1ffa09b4(param_2);
    if (iVar2 != 0) {
      FUN_1ffa0954(param_2,4);
    }
    uVar3 = FUN_1ffa0ae8(&uStack_c);
    puVar4 = &uStack_10;
  }
  puVar4 = (undefined4 *)FUN_1ffa0a24(puVar4,uVar3);
  return *puVar4;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
