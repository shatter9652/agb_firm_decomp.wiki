# `FUN_1ffa0bac`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa0bac` |
| Size | `0xcc` bytes |
| Kind | regular |
| Source | [`1ffa0bac_FUN_1ffa0bac.c`](../../../src/agb_arm11_boot/c/1ffa0bac_FUN_1ffa0bac.c) |

## Signature

```c
undefined4 FUN_1ffa0bac(int param_1,int param_2);
```

## Callers

- `1ff9db3c FUN_1ff9db3c`

## Callees

- `1ffa57a0 FUN_1ffa57a0`
- `1ff9e8fc FUN_1ff9e8fc`
- `1ffa1204 FUN_1ffa1204`
- `1ff9e3f0 FUN_1ff9e3f0`
- `1ffa12ae FUN_1ffa12ae`
- `1ff9f4b0 FUN_1ff9f4b0`

## Referenced data

- `1ffa0c78 undefined4`

## Decompiled body

```c
undefined4 FUN_1ffa0bac(int param_1,int param_2)

{
  int *piVar1;
  int iVar2;
  int iVar3;
  undefined4 uVar4;
  int iVar5;
  bool bVar6;
  
  piVar1 = DAT_1ffa0c78;
  bVar6 = param_2 == 0;
  iVar5 = *DAT_1ffa0c78;
  if (*(char *)(param_1 + 0xf) != '\0') {
    *(undefined1 *)(param_1 + 0xf) = 0;
    uVar4 = *(undefined4 *)(piVar1[3] + 0xc);
    iVar2 = FUN_1ff9e8fc(uVar4);
    if (iVar2 == 0) {
      FUN_1ff9f4b0(uVar4,1);
    }
  }
  if (*(int *)(param_1 + 0x24) != 0) {
    FUN_1ffa1204(param_1);
  }
  if (param_2 == 0) {
    do {
      param_2 = FUN_1ff9e3f0(param_1);
    } while (param_2 == 0);
    if (((*(int **)(param_2 + 0x48) != (int *)0x0) &&
        (iVar2 = **(int **)(param_2 + 0x48), iVar2 != 0)) &&
       ((*(int *)(iVar2 + 0x70) != (int)*(short *)(param_1 + 0x10) ||
        (iVar3 = FUN_1ff9e8fc(iVar2), param_2 = iVar2, iVar3 != 1)))) {
      param_2 = FUN_1ffa12ae(param_1);
    }
    if (param_2 == iVar5) {
      iVar5 = *(int *)(iVar5 + 0x80);
      if ((iVar5 != 0) && (iVar5 != DAT_1ffa0c78[1])) {
        DAT_1ffa0c78[1] = iVar5;
      }
      if (*(int *)(param_2 + 0x74) == 0) {
        return 0;
      }
    }
  }
  if (((bVar6) && (iVar5 = *(int *)(param_2 + 0x80), iVar5 != 0)) && (iVar5 != DAT_1ffa0c78[1])) {
    DAT_1ffa0c78[1] = iVar5;
  }
  *DAT_1ffa0c78 = param_2;
  FUN_1ffa57a0(*(undefined4 *)(param_2 + 0x94));
  return *(undefined4 *)(param_2 + 0x88);
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
