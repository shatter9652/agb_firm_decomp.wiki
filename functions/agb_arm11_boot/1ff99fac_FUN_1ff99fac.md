# `FUN_1ff99fac`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff99fac` |
| Size | `0xc0` bytes |
| Kind | regular |
| Source | [`1ff99fac_FUN_1ff99fac.c`](../../../src/agb_arm11_boot/c/1ff99fac_FUN_1ff99fac.c) |

## Signature

```c
int FUN_1ff99fac(int param_1,int *param_2);
```

## Callers

- `1ff9cd00 FUN_1ff9cd00`

## Callees

- `1ff9a8ec FUN_1ff9a8ec`
- `1ff9f454 FUN_1ff9f454`
- `1ff9f55c FUN_1ff9f55c`
- `1ff9a890 FUN_1ff9a890`
- `1ff9f446 FUN_1ff9f446`
- `1ff9ec28 FUN_1ff9ec28`
- `1ff9b14c FUN_1ff9b14c`
- `1ff9a80c FUN_1ff9a80c`
- `1ff9f5c4 FUN_1ff9f5c4`

## Referenced data

- `1ff9a06c undefined4`
- `1ff9a070 undefined4`
- `1ff9a074 undefined4`
- `1ff9a078 undefined4`

## Decompiled body

```c
int FUN_1ff99fac(int param_1,int *param_2)

{
  int iVar1;
  undefined4 uVar2;
  int iVar3;
  undefined4 *puVar4;
  int local_30 [2];
  undefined4 *local_28 [5];
  
  FUN_1ff9f55c(DAT_1ff9a06c);
  local_28[0] = *(undefined4 **)(param_1 + 0x28);
  while( true ) {
    local_30[0] = param_1 + 0x28;
    iVar1 = FUN_1ff9b14c(local_28,local_30);
    if (iVar1 == 0) break;
    iVar1 = FUN_1ff9a8ec(local_28[0][2]);
    if (iVar1 != 0) {
      *param_2 = iVar1;
      goto LAB_1ff9a054;
    }
    local_28[0] = (undefined4 *)*local_28[0];
  }
  FUN_1ff9f5c4(DAT_1ff9a06c);
  iVar1 = FUN_1ff9f446(DAT_1ff9a070);
  if (iVar1 != 0) {
    uVar2 = FUN_1ff9a890(iVar1);
    iVar3 = FUN_1ff9a80c(iVar1,uVar2,param_1);
    if (iVar3 < 0) {
      return iVar3;
    }
    iVar3 = FUN_1ff9a8ec(iVar1);
    if (iVar3 != 0) {
      *param_2 = iVar3;
      FUN_1ff9f55c(DAT_1ff9a06c);
      puVar4 = (undefined4 *)FUN_1ff9f446(DAT_1ff9a074);
      if ((puVar4 != (undefined4 *)0x0) && (puVar4 != (undefined4 *)0x0)) {
        *puVar4 = 0;
        puVar4[1] = 0;
        puVar4[2] = 0;
      }
      puVar4[2] = iVar1;
      FUN_1ff9f454(param_1 + 0x24,param_1 + 0x28,puVar4);
LAB_1ff9a054:
      FUN_1ff9f5c4(DAT_1ff9a06c);
      return 0;
    }
  }
  iVar1 = FUN_1ff9ec28(3,DAT_1ff9a078);
  return iVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
