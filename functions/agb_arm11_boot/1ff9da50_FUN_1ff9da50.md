# `FUN_1ff9da50`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9da50` |
| Size | `0x62` bytes |
| Kind | regular |
| Source | [`1ff9da50_FUN_1ff9da50.c`](../../../src/agb_arm11_boot/c/1ff9da50_FUN_1ff9da50.c) |

## Signature

```c
undefined4 FUN_1ff9da50(int param_1,uint param_2,undefined4 *param_3,int param_4);
```

## Callers

- `1ff9c250 FUN_1ff9c250`
- `1ff9ef98 FUN_1ff9ef98`
- `1ff9c8ec FUN_1ff9c8ec`

## Callees

- `1ff9f55c FUN_1ff9f55c`
- `1ff9f1f8 FUN_1ff9f1f8`
- `1ff9e7b4 FUN_1ff9e7b4`
- `1ffa0a14 FUN_1ffa0a14`
- `1ff9ec28 FUN_1ff9ec28`
- `1ff9f5c4 FUN_1ff9f5c4`

## Referenced data

- `1ff9dab4 undefined4`
- `1ff9dab8 undefined4`

## Decompiled body

```c
undefined4 FUN_1ff9da50(int param_1,uint param_2,undefined4 *param_3,int param_4)

{
  undefined4 uVar1;
  int iVar2;
  undefined4 *local_18;
  int local_14;
  
  local_18 = param_3;
  local_14 = param_4;
  FUN_1ff9f55c(DAT_1ff9dab4);
  if (param_2 < 0x40) {
    if (*(int *)(param_1 + 0xac) == -1) {
      *(uint *)(param_1 + 0x3c) = param_2;
      FUN_1ff9e7b4(param_1);
      local_18 = *(undefined4 **)(param_1 + 100);
      local_14 = param_1 + 100;
      while (iVar2 = FUN_1ffa0a14(&local_18,&local_14), iVar2 != 0) {
        FUN_1ff9f1f8(local_18[2]);
        local_18 = (undefined4 *)*local_18;
      }
    }
    else {
      *(uint *)(param_1 + 0xac) = param_2;
    }
    uVar1 = 0;
  }
  else {
    uVar1 = FUN_1ff9ec28(7,DAT_1ff9dab8);
  }
  FUN_1ff9f5c4(DAT_1ff9dab4);
  return uVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
