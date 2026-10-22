# `FUN_1ff9a1d0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9a1d0` |
| Size | `0x16` bytes |
| Kind | leaf |
| Source | [`1ff9a1d0_FUN_1ff9a1d0.c`](../../../src/agb_arm11_boot/c/1ff9a1d0_FUN_1ff9a1d0.c) |

## Signature

```c
int * FUN_1ff9a1d0(int *param_1);
```

## Callers

- `1ff98450 FUN_1ff98450`

## Callees

_Leaf: no resolved direct calls._

## Referenced data

- `1ff9a1e8 undefined4`

## Decompiled body

```c
int * FUN_1ff9a1d0(int *param_1)

{
  int iVar1;
  int *piVar2;
  
  iVar1 = (**(code **)(*param_1 + 0x18))(param_1,*DAT_1ff9a1e8);
  piVar2 = (int *)0x0;
  if (iVar1 != 0) {
    piVar2 = param_1;
  }
  return piVar2;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
