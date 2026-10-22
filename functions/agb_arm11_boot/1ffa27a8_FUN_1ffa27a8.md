# `FUN_1ffa27a8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa27a8` |
| Size | `0x30` bytes |
| Kind | wrapper (single call) |
| Source | [`1ffa27a8_FUN_1ffa27a8.c`](../../../src/agb_arm11_boot/c/1ffa27a8_FUN_1ffa27a8.c) |

## Signature

```c
void FUN_1ffa27a8(int param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `1ff9ef28 FUN_1ff9ef28`

## Decompiled body

```c
void FUN_1ffa27a8(int param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4)

{
  int iVar1;
  undefined1 local_10;
  undefined1 local_f;
  
  iVar1 = FUN_1ff9ef28(param_1,3,param_3,param_4,param_1,param_2);
  if (iVar1 == 0) {
    **(byte **)(param_1 + 0xc) = (byte)param_2 | 0x54;
    local_10 = (undefined1)param_3;
    *(undefined1 *)(*(int *)(param_1 + 0xc) + 1) = local_10;
    local_f = (undefined1)((uint)param_3 >> 8);
    *(undefined1 *)(*(int *)(param_1 + 0xc) + 2) = local_f;
    *(int *)(param_1 + 0xc) = *(int *)(param_1 + 0xc) + 3;
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
