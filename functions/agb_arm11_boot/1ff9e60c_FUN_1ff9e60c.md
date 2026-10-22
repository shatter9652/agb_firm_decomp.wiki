# `FUN_1ff9e60c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9e60c` |
| Size | `0x64` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9e60c_FUN_1ff9e60c.c`](../../../src/agb_arm11_boot/c/1ff9e60c_FUN_1ff9e60c.c) |

## Signature

```c
void FUN_1ff9e60c(int *param_1,int param_2,undefined4 *param_3,uint param_4);
```

## Callers

- `1ff9fe7c FUN_1ff9fe7c`
- `1ff9ded6 FUN_1ff9ded6`

## Callees

- `1ffa15e6 FUN_1ffa15e6`

## Decompiled body

```c
void FUN_1ff9e60c(int *param_1,int param_2,undefined4 *param_3,uint param_4)

{
  int iVar1;
  undefined4 *puVar2;
  
  puVar2 = (undefined4 *)(*param_1 + (param_4 >> 0x14) * 4);
  *param_3 = puVar2;
  iVar1 = FUN_1ffa15e6(param_2,param_3 + 1,*puVar2);
  *(int *)(param_2 + 4) = iVar1 << 0xc;
  if (iVar1 == 1) {
    iVar1 = param_3[1] + 4;
  }
  else {
    if (iVar1 != 0x10) {
      if (iVar1 == 0x100) {
        puVar2 = puVar2 + 1;
      }
      else if (iVar1 == 0x1000) {
        puVar2 = puVar2 + (0x10 - ((param_4 & 0xffffff) >> 0x14));
      }
      goto LAB_1ff9e66c;
    }
    iVar1 = (0x10 - ((param_4 & 0xffff) >> 0xc)) * 4 + param_3[1];
  }
  puVar2 = puVar2 + 1;
  param_3[1] = iVar1;
LAB_1ff9e66c:
  *param_3 = puVar2;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
