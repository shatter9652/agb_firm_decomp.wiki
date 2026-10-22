# `FUN_1ff9eb54`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9eb54` |
| Size | `0x4c` bytes |
| Kind | regular |
| Source | [`1ff9eb54_FUN_1ff9eb54.c`](../../../src/agb_arm11_boot/c/1ff9eb54_FUN_1ff9eb54.c) |

## Signature

```c
int * FUN_1ff9eb54(int *param_1,uint param_2,int param_3,int param_4);
```

## Callers

- `1ff9eb18 FUN_1ff9eb18`
- `1ff9d16e FUN_1ff9d16e`
- `1ff99c7e FUN_1ff99c7e`

## Callees

- `1ff9f2d0 FUN_1ff9f2d0`
- `1ffa171c FUN_1ffa171c`
- `1ffa1678 FUN_1ffa1678`

## Referenced data

- `1ff9eba0 undefined4`

## Decompiled body

```c
int * FUN_1ff9eb54(int *param_1,uint param_2,int param_3,int param_4)

{
  int iVar1;
  int iVar2;
  
  iVar2 = FUN_1ff9f2d0();
  *param_1 = iVar2;
  iVar1 = DAT_1ff9eba0;
  if (iVar2 != 0) {
    FUN_1ffa1678(DAT_1ff9eba0,param_2 | 4);
    *(int *)(iVar1 + 0x1c) = param_4;
    *(int *)(iVar1 + 0x18) = param_3;
    *(bool *)(iVar1 + 0x12) = (uint)(param_4 - param_3) < 0x201;
    FUN_1ffa171c(iVar1,0);
  }
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
