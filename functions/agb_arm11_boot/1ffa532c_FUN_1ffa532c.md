# `FUN_1ffa532c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa532c` |
| Size | `0x4c` bytes |
| Kind | wrapper (single call) |
| Source | [`1ffa532c_FUN_1ffa532c.c`](../../../src/agb_arm11_boot/c/1ffa532c_FUN_1ffa532c.c) |

## Signature

```c
undefined4 FUN_1ffa532c(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `1ff9f446 FUN_1ff9f446`

## Callees

- `1ff9c5a6 FUN_1ff9c5a6`

## Decompiled body

```c
undefined4 FUN_1ffa532c(undefined4 *param_1,undefined4 param_2)

{
  bool bVar1;
  int iVar2;
  undefined4 local_10;
  
  do {
    local_10 = *param_1;
    iVar2 = FUN_1ff9c5a6(param_2,&local_10);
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
