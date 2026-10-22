# `FUN_1ff9e18c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9e18c` |
| Size | `0x106` bytes |
| Kind | regular |
| Source | [`1ff9e18c_FUN_1ff9e18c.c`](../../../src/agb_arm11_boot/c/1ff9e18c_FUN_1ff9e18c.c) |

## Signature

```c
undefined4 FUN_1ff9e18c(int param_1);
```

## Callers

- `1ff99d50 FUN_1ff99d50`
- `1ff99e08 FUN_1ff99e08`
- `1ff9be2c FUN_1ff9be2c`
- `1ffa0690 FUN_1ffa0690`

## Callees

- `1ff9e9f8 FUN_1ff9e9f8`
- `1ff9f55c FUN_1ff9f55c`
- `1ffa0a90 FUN_1ffa0a90`
- `1ff9e298 FUN_1ff9e298`
- `1ff9e148 FUN_1ff9e148`
- `1ff9d99c FUN_1ff9d99c`
- `1ff9ed52 FUN_1ff9ed52`
- `1ff9e2a6 FUN_1ff9e2a6`
- `1ff9f5c4 FUN_1ff9f5c4`
- `1ff9d990 FUN_1ff9d990`

## Referenced data

- `1ff9e294 undefined4`

## Decompiled body

```c
undefined4 FUN_1ff9e18c(int param_1)

{
  int iVar1;
  int iVar2;
  undefined4 *local_28;
  undefined4 *local_24;
  int local_20;
  undefined1 auStack_1c [8];
  
  FUN_1ff9f55c(DAT_1ff9e294);
  if (*(int *)(param_1 + 0x28) != 0) {
    local_24 = *(undefined4 **)(param_1 + 0x6c);
    while( true ) {
      FUN_1ff9e9f8(&local_28,param_1 + 0x68);
      iVar1 = FUN_1ff9ed52(&local_24,&local_28);
      if (iVar1 == 0) break;
      iVar2 = local_24[2];
      iVar1 = FUN_1ff9d99c(iVar2);
      if ((iVar1 != 0) && (*(char *)(*(int *)(iVar2 + 0x38) + 5) != '\0')) {
        *(undefined1 *)(*(int *)(iVar2 + 0x38) + 5) = 0;
        *(undefined1 *)(*(int *)(iVar2 + 0x38) + 6) = 0;
        FUN_1ff9e148(iVar2,0);
      }
      local_28 = local_24;
      local_24 = (undefined4 *)*local_24;
    }
    FUN_1ffa0a90(param_1 + 0x68);
    local_20 = *(int *)(param_1 + 0x60);
    while( true ) {
      FUN_1ff9e298(auStack_1c,param_1 + 0x5c);
      iVar1 = FUN_1ff9e2a6(&local_20,auStack_1c);
      if (iVar1 == 0) break;
      iVar1 = **(int **)(local_20 + 8);
      if ((((int)((uint)*(byte *)(iVar1 + 0x34) << 0x18) < 0) &&
          (iVar2 = FUN_1ff9d99c(iVar1), iVar2 != 0)) &&
         (*(char *)(*(int *)(iVar1 + 0x38) + 5) != '\0')) {
        *(undefined1 *)(*(int *)(iVar1 + 0x38) + 6) = 0;
        FUN_1ff9e148(iVar1,0);
      }
      FUN_1ff9d990(auStack_1c,&local_20,0);
    }
    local_24 = *(undefined4 **)(param_1 + 0x60);
    while( true ) {
      FUN_1ff9e298(&local_20,param_1 + 0x5c);
      iVar1 = FUN_1ff9e2a6(&local_24,&local_20);
      if (iVar1 == 0) break;
      if (*(char *)(*(int *)(*(int *)local_24[2] + 0x38) + 5) != '\0') {
        *(undefined1 *)(*(int *)(*(int *)local_24[2] + 0x38) + 5) = 0;
      }
      FUN_1ff9d990(&local_20,&local_24,0);
    }
    *(undefined4 *)(param_1 + 0x28) = 0;
  }
  FUN_1ff9f5c4(DAT_1ff9e294);
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
