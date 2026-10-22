# `FUN_1ff9d72c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9d72c` |
| Size | `0x34` bytes |
| Kind | regular |
| Source | [`1ff9d72c_FUN_1ff9d72c.c`](../../../src/agb_arm11_boot/c/1ff9d72c_FUN_1ff9d72c.c) |

## Signature

```c
int * FUN_1ff9d72c(int *param_1);
```

## Callers

- `1ff9b42c FUN_1ff9b42c`

## Callees

- `1ff9e8d8 FUN_1ff9e8d8`
- `1ff9d768 FUN_1ff9d768`
- `1ff9f5c4 FUN_1ff9f5c4`

## Referenced data

- `1ff9d760 undefined4`
- `1ff9d764 undefined4`

## Decompiled body

```c
int * FUN_1ff9d72c(int *param_1)

{
  int iVar1;
  int iVar2;
  int extraout_r1;
  int iVar3;
  int iVar4;
  
  iVar1 = DAT_1ff9d760;
  iVar3 = param_1[2];
  iVar4 = param_1[3];
  iVar2 = -iVar3;
  if ((int)(-(uint)(iVar3 != 0) - iVar4) < 0 !=
      (SBORROW4(0,iVar4) != SBORROW4(-iVar4,(uint)(iVar3 != 0)))) {
    iVar2 = *param_1;
    if (iVar2 != 0) {
      iVar2 = iVar2 + 0x14;
    }
    FUN_1ff9d768(DAT_1ff9d760,iVar2);
    FUN_1ff9e8d8(iVar1 + 0x20);
    iVar2 = extraout_r1;
  }
  FUN_1ff9f5c4(DAT_1ff9d764,iVar2);
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
