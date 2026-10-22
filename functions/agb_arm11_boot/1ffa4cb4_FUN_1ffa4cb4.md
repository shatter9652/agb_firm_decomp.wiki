# `FUN_1ffa4cb4`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa4cb4` |
| Size | `0x4c` bytes |
| Kind | wrapper (single call) |
| Source | [`1ffa4cb4_FUN_1ffa4cb4.c`](../../../src/agb_arm11_boot/c/1ffa4cb4_FUN_1ffa4cb4.c) |

## Signature

```c
undefined4 FUN_1ffa4cb4(undefined4 *param_1,undefined4 param_2);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `1ff979e0 FUN_1ff979e0`

## Decompiled body

```c
undefined4 FUN_1ffa4cb4(undefined4 *param_1,undefined4 param_2)

{
  bool bVar1;
  int iVar2;
  undefined4 local_10;
  
  do {
    local_10 = *param_1;
    iVar2 = FUN_1ff979e0(param_2,&local_10);
    if (iVar2 == 0) {
      ClearExclusiveLocal();
      return 0;
    }
    bVar1 = (bool)hasExclusiveAccess(param_1);
  } while (!bVar1);
  *param_1 = local_10;
  return 1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
