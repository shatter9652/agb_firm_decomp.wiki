# `FUN_1ff9fb28`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9fb28` |
| Size | `0x5e` bytes |
| Kind | regular |
| Source | [`1ff9fb28_FUN_1ff9fb28.c`](../../../src/agb_arm11_boot/c/1ff9fb28_FUN_1ff9fb28.c) |

## Signature

```c
longlong FUN_1ff9fb28(int param_1,undefined4 *param_2,undefined4 param_3,int param_4);
```

## Callers

- `1ffa429c FUN_1ffa429c`

## Callees

- `1ff9fb90 FUN_1ff9fb90`
- `1ff9faec FUN_1ff9faec`
- `1ff9f468 FUN_1ff9f468`
- `1ff9f3bc FUN_1ff9f3bc`
- `1ff9efb6 FUN_1ff9efb6`

## Referenced data

- `1ff9fb88 undefined4`
- `1ff9fb8c undefined4`

## Decompiled body

```c
longlong FUN_1ff9fb28(int param_1,undefined4 *param_2,undefined4 param_3,int param_4)

{
  undefined4 uVar1;
  undefined4 *puVar2;
  int iVar3;
  undefined4 *local_20;
  undefined4 uStack_1c;
  int local_18;
  
  local_20 = param_2;
  uStack_1c = param_3;
  local_18 = param_4;
  FUN_1ff9faec(&uStack_1c,param_1 + 0xc);
  local_20 = *(undefined4 **)(param_1 + 4);
  while( true ) {
    local_18 = param_1 + 4;
    iVar3 = FUN_1ff9efb6(&local_20,&local_18);
    puVar2 = local_20;
    uVar1 = DAT_1ff9fb8c;
    if (iVar3 == 0) {
      FUN_1ff9f3bc(&uStack_1c);
      return CONCAT44(local_20,uVar1);
    }
    if ((undefined4 *)local_20[2] == param_2) break;
    local_20 = (undefined4 *)*local_20;
  }
  FUN_1ff9f468(param_1,&local_20);
  FUN_1ff9fb90(DAT_1ff9fb88,puVar2);
  FUN_1ff9f3bc(&uStack_1c);
  return ZEXT48(local_20) << 0x20;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
