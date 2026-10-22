# `FUN_1ffa0a90`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa0a90` |
| Size | `0x38` bytes |
| Kind | regular |
| Source | [`1ffa0a90_FUN_1ffa0a90.c`](../../../src/agb_arm11_boot/c/1ffa0a90_FUN_1ffa0a90.c) |

## Signature

```c
undefined8 FUN_1ffa0a90(int param_1,undefined4 param_2,undefined4 param_3,int param_4);
```

## Callers

- `1ff9e18c FUN_1ff9e18c`

## Callees

- `1ff9e9f8 FUN_1ff9e9f8`
- `1ff9e9d8 FUN_1ff9e9d8`
- `1ff9ed52 FUN_1ff9ed52`

## Decompiled body

```c
undefined8 FUN_1ffa0a90(int param_1,undefined4 param_2,undefined4 param_3,int param_4)

{
  int iVar1;
  int local_20;
  int local_1c;
  undefined4 uStack_18;
  int local_14;
  
  local_1c = *(int *)(param_1 + 4);
  local_20 = param_1;
  uStack_18 = param_3;
  local_14 = param_4;
  FUN_1ff9e9f8(&uStack_18,param_1);
  local_20 = local_1c;
  while( true ) {
    iVar1 = FUN_1ff9ed52(&local_20,&uStack_18);
    if (iVar1 == 0) break;
    FUN_1ff9e9d8(&local_14,param_1,&local_20);
    local_20 = local_14;
  }
  return CONCAT44(local_1c,local_20);
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
