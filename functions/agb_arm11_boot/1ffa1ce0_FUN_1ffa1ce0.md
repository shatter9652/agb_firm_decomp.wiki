# `FUN_1ffa1ce0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa1ce0` |
| Size | `0x50` bytes |
| Kind | regular |
| Source | [`1ffa1ce0_FUN_1ffa1ce0.c`](../../../src/agb_arm11_boot/c/1ffa1ce0_FUN_1ffa1ce0.c) |

## Signature

```c
void FUN_1ffa1ce0(int param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `1ff9f4f8 FUN_1ff9f4f8`

## Callees

- `1ffa4292 FUN_1ffa4292`
- `1ff9ec4c FUN_1ff9ec4c`
- `1ff9faec FUN_1ff9faec`
- `1ff9f3bc FUN_1ff9f3bc`
- `1ffa10c0 FUN_1ffa10c0`

## Referenced data

- `1ffa1d30 undefined4`

## Decompiled body

```c
void FUN_1ffa1ce0(int param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4)

{
  int iVar1;
  int iVar2;
  undefined4 uVar3;
  undefined4 uVar4;
  int local_20;
  int local_1c;
  undefined4 uStack_18;
  
  iVar1 = DAT_1ffa1d30;
  local_20 = *(int *)(param_1 + 4);
  uStack_18 = param_4;
  while( true ) {
    local_1c = param_1 + 4;
    iVar2 = FUN_1ffa10c0(&local_20,&local_1c);
    if (iVar2 == 0) break;
    uVar3 = **(undefined4 **)(local_20 + 8);
    uVar4 = (*(undefined4 **)(local_20 + 8))[1];
    FUN_1ff9faec(&uStack_18,iVar1 + 0x48);
    FUN_1ff9ec4c(iVar1 + 0x30,uVar3,uVar4,0);
    FUN_1ff9f3bc(&uStack_18);
    FUN_1ffa4292(&local_20,0);
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
