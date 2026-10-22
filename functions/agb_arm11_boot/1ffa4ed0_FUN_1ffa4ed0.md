# `FUN_1ffa4ed0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa4ed0` |
| Size | `0x4c` bytes |
| Kind | wrapper (single call) |
| Source | [`1ffa4ed0_FUN_1ffa4ed0.c`](../../../src/agb_arm11_boot/c/1ffa4ed0_FUN_1ffa4ed0.c) |

## Signature

```c
undefined4 FUN_1ffa4ed0(undefined4 *param_1,undefined4 param_2);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `1ff979e8 FUN_1ff979e8`

## Decompiled body

```c
undefined4 FUN_1ffa4ed0(undefined4 *param_1,undefined4 param_2)

{
  bool bVar1;
  int iVar2;
  undefined4 local_18;
  undefined4 uStack_14;
  
  do {
    local_18 = *param_1;
    uStack_14 = param_1[1];
    iVar2 = FUN_1ff979e8(param_2,&local_18);
    if (iVar2 == 0) {
      ClearExclusiveLocal();
      return 0;
    }
    bVar1 = (bool)hasExclusiveAccess(param_1);
  } while (!bVar1);
  *param_1 = local_18;
  param_1[1] = uStack_14;
  return 1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
