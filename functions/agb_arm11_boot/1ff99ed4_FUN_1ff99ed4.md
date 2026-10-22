# `FUN_1ff99ed4`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff99ed4` |
| Size | `0x62` bytes |
| Kind | regular |
| Source | [`1ff99ed4_FUN_1ff99ed4.c`](../../../src/agb_arm11_boot/c/1ff99ed4_FUN_1ff99ed4.c) |

## Signature

```c
undefined4 FUN_1ff99ed4(int param_1,int *param_2,int param_3,int param_4);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `1ff9b3e0 FUN_1ff9b3e0`
- `1ff9b3d8 FUN_1ff9b3d8`
- `1ff9b3e8 FUN_1ff9b3e8`
- `1ff9f3bc FUN_1ff9f3bc`
- `1ff9efb6 FUN_1ff9efb6`

## Referenced data

- `1ff99f38 undefined4`

## Decompiled body

```c
undefined4 FUN_1ff99ed4(int param_1,int *param_2,int param_3,int param_4)

{
  int iVar1;
  int iVar2;
  undefined1 auStack_38 [8];
  undefined4 *local_30;
  undefined1 auStack_2c [8];
  int iStack_24;
  int *piStack_20;
  int local_1c;
  int iStack_18;
  
  iStack_24 = param_1;
  piStack_20 = param_2;
  local_1c = param_3;
  iStack_18 = param_4;
  FUN_1ff9b3e8(auStack_38,DAT_1ff99f38);
  FUN_1ff9b3d8(auStack_2c,auStack_38);
  iVar2 = 0;
  FUN_1ff9b3e0(&local_30,auStack_38);
  while (iVar1 = FUN_1ff9efb6(&local_30,auStack_2c), iVar1 != 0) {
    if (*(int *)(local_30[2] + 0x80) == param_1) {
      if (iVar2 < param_4) {
        *(undefined4 *)(local_1c + iVar2 * 4) = *(undefined4 *)(local_30[2] + 0x84);
      }
      iVar2 = iVar2 + 1;
    }
    local_30 = (undefined4 *)*local_30;
  }
  *param_2 = iVar2;
  FUN_1ff9f3bc(auStack_38);
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
