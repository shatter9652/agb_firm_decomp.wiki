# `FUN_1ff9a70c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9a70c` |
| Size | `0x72` bytes |
| Kind | regular |
| Source | [`1ff9a70c_FUN_1ff9a70c.c`](../../../src/agb_arm11_boot/c/1ff9a70c_FUN_1ff9a70c.c) |

## Signature

```c
undefined4 FUN_1ff9a70c(int *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `1ff99f3c FUN_1ff99f3c`

## Callees

- `1ff9a788 FUN_1ff9a788`
- `1ff9ec4c FUN_1ff9ec4c`
- `1ff9faec FUN_1ff9faec`
- `1ff9f3bc FUN_1ff9f3bc`

## Referenced data

- `1ff9a780 undefined4`
- `1ff9a784 undefined4`

## Decompiled body

```c
undefined4 FUN_1ff9a70c(int *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4)

{
  int *piVar1;
  uint uVar2;
  int iVar3;
  int iVar4;
  undefined4 uStack_18;
  
  uStack_18 = param_4;
  FUN_1ff9faec(&uStack_18,param_1 + 4);
  for (iVar4 = 0; iVar4 < (short)param_1[1]; iVar4 = iVar4 + 1) {
    iVar3 = *param_1 + iVar4 * 8;
    piVar1 = *(int **)(iVar3 + 4);
    if (piVar1 != (int *)0x0) {
      (**(code **)(*piVar1 + 0x10))();
      FUN_1ff9a788(param_1,iVar3);
    }
  }
  FUN_1ff9f3bc(&uStack_18);
  iVar4 = DAT_1ff9a784;
  if (0x28 < (uint)(int)(short)param_1[1]) {
    uVar2 = (short)param_1[1] * 8 + DAT_1ff9a780;
    iVar3 = *param_1;
    FUN_1ff9faec(&uStack_18,DAT_1ff9a784 + 0x48);
    FUN_1ff9ec4c(iVar4 + 0x30,iVar3,uVar2 >> 0xc,0);
    FUN_1ff9f3bc(&uStack_18);
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
