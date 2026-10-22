# `FUN_0803fbac`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0803fbac` |
| Size | `0x1e` bytes |
| Kind | leaf |
| Source | [`0803fbac_FUN_0803fbac.c`](../../../src/Process9/c/0803fbac_FUN_0803fbac.c) |

## Signature

```c
undefined4 FUN_0803fbac(int *param_1,int *param_2);
```

## Callers

- `0804063c FUN_0804063c`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_0803fbac(int *param_1,int *param_2)

{
  int iVar1;
  
  iVar1 = param_2[2];
  if (param_2 != (int *)0x0) {
    (**(code **)(*param_2 + 4))();
  }
  (**(code **)(*param_1 + 0xc))(param_1,iVar1);
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
