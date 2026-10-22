# `FUN_1ff96eb4`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff96eb4` |
| Size | `0x5a` bytes |
| Kind | regular |
| Source | [`1ff96eb4_FUN_1ff96eb4.c`](../../../src/agb_arm11_boot/c/1ff96eb4_FUN_1ff96eb4.c) |

## Signature

```c
undefined4 FUN_1ff96eb4(int *param_1,uint param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `1ff9d660 FUN_1ff9d660`
- `1ff9faec FUN_1ff9faec`
- `1ff9d31c FUN_1ff9d31c`
- `1ff9f3bc FUN_1ff9f3bc`

## Referenced data

- `1ff96f10 undefined4`
- `1ff96f14 undefined4`

## Decompiled body

```c
undefined4 FUN_1ff96eb4(int *param_1,uint param_2,undefined4 param_3,undefined4 param_4)

{
  int iVar1;
  uint uVar2;
  int iVar3;
  int iVar4;
  undefined4 uStack_18;
  
  iVar3 = (param_2 * 4 - 1 >> 0xc) + 1;
  uStack_18 = param_4;
  iVar1 = FUN_1ff9d31c(*param_1,iVar3,0,DAT_1ff96f10);
  if (iVar1 != 0) {
    param_1[3] = iVar1;
    for (uVar2 = 0; uVar2 < param_2; uVar2 = uVar2 + 1) {
      *(undefined4 *)(param_1[3] + uVar2 * 4) = 0;
    }
    iVar4 = *param_1;
    FUN_1ff9faec(&uStack_18,iVar4 + 0x48);
    FUN_1ff9d660(iVar4 + 0x30,iVar1,iVar3);
    FUN_1ff9f3bc(&uStack_18);
    return 0;
  }
  return DAT_1ff96f14;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
