# `FUN_1ff993bc`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff993bc` |
| Size | `0x86` bytes |
| Kind | leaf |
| Source | [`1ff993bc_FUN_1ff993bc.c`](../../../src/agb_arm11_boot/c/1ff993bc_FUN_1ff993bc.c) |

## Signature

```c
undefined4 FUN_1ff993bc(int param_1,uint param_2,uint param_3,uint param_4,uint param_5,int param_6);
```

## Callers

- `1ff9cd00 FUN_1ff9cd00`

## Callees

_Leaf: no resolved direct calls._

## Referenced data

- `1ff99444 undefined4`
- `1ff99448 undefined4`

## Decompiled body

```c
undefined4 FUN_1ff993bc(int param_1,uint param_2,uint param_3,uint param_4,uint param_5,int param_6)

{
  undefined4 uVar1;
  uint *puVar2;
  int iVar3;
  uint *puVar4;
  undefined4 uVar5;
  uint uVar6;
  
  uVar1 = DAT_1ff99448;
  uVar5 = DAT_1ff99444;
  if (param_3 == 0) {
    return 0;
  }
  puVar4 = (uint *)(param_3 & 0xfffffff8);
  if (param_6 == 0) {
    if (param_2 == 0) {
      uVar5 = 0;
      goto LAB_1ff99412;
    }
    puVar4[-1] = param_2;
    uVar5 = uVar1;
  }
  else {
    uVar6 = 0;
    if ((param_2 & 1) != 0) {
      uVar6 = 0x20;
    }
    puVar4[-1] = uVar6 | 0x10;
    puVar4[-2] = param_2;
    puVar4[-3] = 0;
    iVar3 = 0xc;
    puVar4[-4] = param_4 & 0xfffffff8;
    puVar2 = puVar4 + -4;
    do {
      puVar4 = puVar2;
      iVar3 = iVar3 + -1;
      puVar4[-1] = 0;
      puVar2 = puVar4 + -1;
    } while (0 < iVar3);
  }
  puVar4 = puVar4 + -2;
  *puVar4 = param_5;
LAB_1ff99412:
  *(undefined4 *)(param_1 + 0x24) = uVar5;
  uVar6 = 0;
  *(uint **)(param_1 + 0x20) = puVar4;
  do {
    iVar3 = uVar6 * 4;
    uVar6 = uVar6 + 1;
    *(undefined4 *)(param_1 + iVar3) = 0;
  } while (uVar6 < 8);
  *(undefined4 *)(param_1 + 0xac) = 0x3c00000;
  *(undefined4 *)(param_1 + 0xa8) = 0;
  uVar6 = 0;
  do {
    iVar3 = uVar6 * 4;
    uVar6 = uVar6 + 1;
    *(undefined4 *)(iVar3 + param_1 + 0x28) = 0;
  } while (uVar6 < 0x20);
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
