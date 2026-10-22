# `FUN_1ffa21a4`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa21a4` |
| Size | `0x58` bytes |
| Kind | regular |
| Source | [`1ffa21a4_FUN_1ffa21a4.c`](../../../src/agb_arm11_boot/c/1ffa21a4_FUN_1ffa21a4.c) |

## Signature

```c
void FUN_1ffa21a4(undefined4 param_1,int param_2,undefined4 *param_3,undefined4 param_4);
```

## Callers

- `1ffa2738 FUN_1ffa2738`

## Callees

- `1ff9f55c FUN_1ff9f55c`
- `1ff9ed48 FUN_1ff9ed48`
- `1ff9ed40 FUN_1ff9ed40`
- `1ff9f4b0 FUN_1ff9f4b0`
- `1ff9ed52 FUN_1ff9ed52`
- `1ff9f5c4 FUN_1ff9f5c4`

## Referenced data

- `1ffa21fc undefined4`

## Decompiled body

```c
void FUN_1ffa21a4(undefined4 param_1,int param_2,undefined4 *param_3,undefined4 param_4)

{
  int iVar1;
  undefined4 *local_18;
  undefined4 uStack_14;
  
  local_18 = param_3;
  uStack_14 = param_4;
  FUN_1ff9f55c(DAT_1ffa21fc);
  local_18 = *(undefined4 **)(param_2 + 0xc);
  while( true ) {
    FUN_1ff9ed48(&uStack_14,param_2);
    iVar1 = FUN_1ff9ed52(&local_18,&uStack_14);
    if (iVar1 == 0) break;
    iVar1 = local_18[2];
    if ((*(byte *)(iVar1 + 0x34) & 0xf) == 0) {
      FUN_1ff9ed40(iVar1,param_2,param_3);
      FUN_1ff9f4b0(iVar1,1);
    }
    local_18 = (undefined4 *)*local_18;
  }
  FUN_1ff9f5c4(DAT_1ffa21fc);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
