# `FUN_1ffa4e84`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa4e84` |
| Size | `0x4c` bytes |
| Kind | wrapper (single call) |
| Source | [`1ffa4e84_FUN_1ffa4e84.c`](../../../src/agb_arm11_boot/c/1ffa4e84_FUN_1ffa4e84.c) |

## Signature

```c
undefined4 FUN_1ffa4e84(undefined2 *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `1ff9a1c6 FUN_1ff9a1c6`

## Decompiled body

```c
undefined4
FUN_1ffa4e84(undefined2 *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4)

{
  bool bVar1;
  int iVar2;
  undefined4 local_10;
  
  local_10 = param_4;
  do {
    local_10 = CONCAT22(local_10._2_2_,*param_1);
    iVar2 = FUN_1ff9a1c6(param_2,&local_10);
    if (iVar2 == 0) {
      ClearExclusiveLocal();
      return 0;
    }
    bVar1 = (bool)hasExclusiveAccess(param_1);
  } while (!bVar1);
  *param_1 = (undefined2)local_10;
  return 1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
