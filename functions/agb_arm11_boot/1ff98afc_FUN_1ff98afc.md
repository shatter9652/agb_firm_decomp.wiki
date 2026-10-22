# `FUN_1ff98afc`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff98afc` |
| Size | `0x44` bytes |
| Kind | regular |
| Source | [`1ff98afc_FUN_1ff98afc.c`](../../../src/agb_arm11_boot/c/1ff98afc_FUN_1ff98afc.c) |

## Signature

```c
undefined4 FUN_1ff98afc(int param_1,int param_2,int param_3,int param_4,uint param_5,undefined1 param_6);
```

## Callers

- `1ff9c85c FUN_1ff9c85c`

## Callees

- `1ff99c34 FUN_1ff99c34`
- `1ff9f3ca FUN_1ff9f3ca`
- `1ff9f3d8 FUN_1ff9f3d8`

## Referenced data

- `1ff98b40 undefined4`

## Decompiled body

```c
undefined4
FUN_1ff98afc(int param_1,int param_2,int param_3,int param_4,uint param_5,undefined1 param_6)

{
  int *piVar1;
  undefined4 uVar2;
  
  piVar1 = (int *)(param_4 * 0x100 + param_1 + param_3 * 8);
  uVar2 = DAT_1ff98b40;
  if (param_5 < 0xf) {
    if (*piVar1 == 0) {
      *(undefined1 *)(piVar1 + 1) = param_6;
      *piVar1 = param_2;
      *(char *)((int)piVar1 + 6) = (char)param_5;
      *(undefined1 *)((int)piVar1 + 5) = 0;
      FUN_1ff9f3d8(param_3);
      FUN_1ff99c34(param_3,param_5);
      return 0;
    }
    uVar2 = 0x3f0;
  }
  uVar2 = FUN_1ff9f3ca(uVar2);
  return uVar2;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
