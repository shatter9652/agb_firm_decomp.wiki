# `FUN_1ff97ec0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff97ec0` |
| Size | `0xc0` bytes |
| Kind | regular |
| Source | [`1ff97ec0_FUN_1ff97ec0.c`](../../../src/agb_arm11_boot/c/1ff97ec0_FUN_1ff97ec0.c) |

## Signature

```c
int FUN_1ff97ec0(undefined4 param_1,undefined4 param_2);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `1ff9d260 FUN_1ff9d260`
- `1ff9f446 FUN_1ff9f446`
- `1ff998d0 FUN_1ff998d0`
- `1ff9cbb0 FUN_1ff9cbb0`
- `1ff9d284 FUN_1ff9d284`
- `1ff9d230 FUN_1ff9d230`
- `1ff9d254 FUN_1ff9d254`
- `1ff9cbe6 FUN_1ff9cbe6`

## Referenced data

- `1ff97f80 undefined4`
- `1ff97f84 undefined4`
- `1ff97f88 undefined4`
- `1ff97f8c undefined4`
- `1ff97f90 undefined4`

## Decompiled body

```c
int FUN_1ff97ec0(undefined4 param_1,undefined4 param_2)

{
  undefined4 uVar1;
  undefined1 uVar2;
  int *piVar3;
  int *piVar4;
  int iVar5;
  int iVar6;
  int local_28 [2];
  char local_20;
  undefined4 local_1c;
  undefined4 local_18;
  
  iVar6 = *DAT_1ff97f80;
  local_28[0] = *(int *)(iVar6 + 0x3c);
  local_28[1] = 3;
  local_1c = param_1;
  local_18 = param_2;
  if (local_28[0] == 0) {
    local_20 = '\x01';
  }
  else {
    local_20 = FUN_1ff9cbb0(local_28[0],3,1);
  }
  iVar5 = DAT_1ff97f90;
  if (local_20 == '\0') {
    FUN_1ff9cbe6(local_28);
  }
  else {
    piVar3 = (int *)FUN_1ff9f446(DAT_1ff97f84);
    if (piVar3 != (int *)0x0) {
      if (piVar3 != (int *)0x0) {
        piVar4 = (int *)FUN_1ff9d230();
        piVar4[6] = 0;
        piVar4[7] = -1;
        iVar5 = DAT_1ff97f88;
        piVar4[5] = DAT_1ff97f88 + 0x4c;
        *piVar4 = iVar5;
      }
      FUN_1ff9d254(piVar3);
    }
    if (piVar3 == (int *)0x0) {
      iVar5 = DAT_1ff97f90 + -0xe;
    }
    else {
      FUN_1ff998d0(piVar3,iVar6,local_18);
      local_28[0] = 0;
      iVar5 = FUN_1ff9d260(DAT_1ff97f8c,piVar3);
      uVar1 = local_1c;
      if (-1 < iVar5) {
        uVar2 = (**(code **)(*piVar3 + 0x1c))(piVar3);
        iVar5 = FUN_1ff9d284(iVar6 + 0x94,uVar1,piVar3,uVar2);
      }
      (**(code **)(*piVar3 + 0x10))(piVar3);
    }
    FUN_1ff9cbe6(local_28);
  }
  return iVar5;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
