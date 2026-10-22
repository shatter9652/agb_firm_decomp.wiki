# `FUN_1ffa0b24`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa0b24` |
| Size | `0x78` bytes |
| Kind | regular |
| Source | [`1ffa0b24_FUN_1ffa0b24.c`](../../../src/agb_arm11_boot/c/1ffa0b24_FUN_1ffa0b24.c) |

## Signature

```c
void FUN_1ffa0b24(int param_1);
```

## Callers

- `1ff9f4f8 FUN_1ff9f4f8`
- `1ffa0314 FUN_1ffa0314`

## Callees

- `1ff9fb90 FUN_1ff9fb90`
- `1ffa189a FUN_1ffa189a`
- `1ff9f468 FUN_1ff9f468`

## Referenced data

- `1ffa0b9c undefined4`
- `1ffa0ba0 undefined4`

## Decompiled body

```c
void FUN_1ffa0b24(int param_1)

{
  undefined4 uVar1;
  int iVar2;
  undefined4 uVar3;
  int local_38;
  undefined4 *local_34;
  int *local_30;
  undefined4 local_24;
  undefined4 local_20;
  int local_1c [2];
  
  local_34 = *(undefined4 **)(param_1 + 4);
  while( true ) {
    local_38 = param_1 + 4;
    iVar2 = FUN_1ffa189a(&local_34,&local_38);
    if (iVar2 == 0) break;
    FUN_1ff9fb90(DAT_1ffa0b9c,local_34[2]);
    local_34 = (undefined4 *)*local_34;
  }
  local_20 = *(undefined4 *)(param_1 + 4);
  local_1c[0] = param_1 + 4;
  local_30 = local_1c;
  local_24 = local_20;
  while (iVar2 = FUN_1ffa189a(&local_24,local_30), uVar1 = local_24, iVar2 != 0) {
    uVar3 = FUN_1ff9f468(param_1,&local_24);
    FUN_1ff9fb90(DAT_1ffa0ba0,uVar1);
    local_24 = uVar3;
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
