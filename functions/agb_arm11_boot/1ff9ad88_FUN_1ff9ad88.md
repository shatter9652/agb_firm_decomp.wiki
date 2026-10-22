# `FUN_1ff9ad88`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9ad88` |
| Size | `0xa2` bytes |
| Kind | regular |
| Source | [`1ff9ad88_FUN_1ff9ad88.c`](../../../src/agb_arm11_boot/c/1ff9ad88_FUN_1ff9ad88.c) |

## Signature

```c
void FUN_1ff9ad88(int param_1,int *param_2,int param_3,uint param_4,undefined4 param_5,undefined4 param_6,undefined4 param_7,undefined4 param_8,undefined4 param_9,undefined4 param_10);
```

## Callers

- `1ff992e4 FUN_1ff992e4`

## Callees

- `1ff9e832 FUN_1ff9e832`
- `1ff9c42e FUN_1ff9c42e`
- `1ff9d7b8 FUN_1ff9d7b8`
- `1ff9ec28 FUN_1ff9ec28`
- `1ff9f4f0 FUN_1ff9f4f0`
- `1ff9faec FUN_1ff9faec`
- `1ff9f3bc FUN_1ff9f3bc`
- `1ff9b920 FUN_1ff9b920`

## Referenced data

- `1ff9ae2c undefined4`

## Decompiled body

```c
void FUN_1ff9ad88(int param_1,int *param_2,int param_3,uint param_4,undefined4 param_5,
                 undefined4 param_6,undefined4 param_7,undefined4 param_8,undefined4 param_9,
                 undefined4 param_10)

{
  uint uVar1;
  int iVar2;
  int iVar3;
  uint uVar4;
  undefined4 local_48;
  undefined4 local_44;
  int local_3c;
  uint local_38;
  int local_34;
  int local_24;
  int *local_20;
  int iStack_1c;
  uint local_18;
  
  local_3c = param_1 + 0x10;
  local_24 = param_1;
  local_20 = param_2;
  iStack_1c = param_3;
  local_18 = param_4;
  while( true ) {
    do {
      FUN_1ff9faec(&local_48,local_24);
      iVar2 = FUN_1ff9c42e(local_3c,local_18,param_5,param_3 + 1);
      if (iVar2 == 0) {
        FUN_1ff9f3bc(&local_48);
        FUN_1ff9d7b8();
        return;
      }
      FUN_1ff9e832(&local_38);
      iVar2 = local_34;
      uVar1 = local_38;
      uVar4 = param_4;
      if (param_4 < local_38) {
        uVar4 = local_38;
      }
      FUN_1ff9f3bc(&local_48);
      param_4 = uVar4;
    } while ((uVar1 + iVar2) - 1 < param_3 * 0x1000 + uVar4 + DAT_1ff9ae2c);
    local_44 = param_10;
    local_48 = param_9;
    iVar2 = FUN_1ff9b920(local_24,uVar4 + 0x1000,param_3,param_6,param_7,param_8);
    if (-1 < iVar2) break;
    iVar3 = FUN_1ff9ec28(8,0x20c);
    param_4 = local_18;
    if (iVar2 != iVar3) {
      FUN_1ff9f4f0();
      param_4 = uVar4;
    }
  }
  *local_20 = uVar4 + 0x1000;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
