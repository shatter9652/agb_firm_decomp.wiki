# `FUN_1ff9a97c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9a97c` |
| Size | `0x42` bytes |
| Kind | regular |
| Source | [`1ff9a97c_FUN_1ff9a97c.c`](../../../src/agb_arm11_boot/c/1ff9a97c_FUN_1ff9a97c.c) |

## Signature

```c
int * FUN_1ff9a97c(undefined4 param_1,int param_2);
```

## Callers

- `1ff982b4 FUN_1ff982b4`

## Callees

- `1ff9d3b0 FUN_1ff9d3b0`
- `1ff9d410 FUN_1ff9d410`

## Referenced data

- `1ff9a9c0 undefined4`
- `1ff9a9c4 undefined4`
- `1ff9a9c8 undefined4`

## Decompiled body

```c
int * FUN_1ff9a97c(undefined4 param_1,int param_2)

{
  int *piVar1;
  int iVar2;
  int *piVar3;
  
  if (param_2 != *DAT_1ff9a9c0) {
    piVar1 = (int *)FUN_1ff9d3b0();
    piVar3 = (int *)0x0;
    if ((piVar1 != (int *)0x0) &&
       (iVar2 = (**(code **)(*piVar1 + 0x18))(piVar1,*DAT_1ff9a9c8), piVar3 = piVar1, iVar2 == 0)) {
      (**(code **)(*piVar1 + 0x10))(piVar1);
      piVar3 = (int *)0x0;
    }
    return piVar3;
  }
  piVar3 = (int *)*DAT_1ff9a9c4;
  FUN_1ff9d410(piVar3);
  return piVar3;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
