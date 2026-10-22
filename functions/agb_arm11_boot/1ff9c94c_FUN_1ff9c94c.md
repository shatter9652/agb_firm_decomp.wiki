# `FUN_1ff9c94c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9c94c` |
| Size | `0x4c` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9c94c_FUN_1ff9c94c.c`](../../../src/agb_arm11_boot/c/1ff9c94c_FUN_1ff9c94c.c) |

## Signature

```c
undefined4 FUN_1ff9c94c(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `1ff9cd00 FUN_1ff9cd00`

## Callees

- `1ff9b214 FUN_1ff9b214`

## Decompiled body

```c
undefined4 FUN_1ff9c94c(undefined4 *param_1,undefined4 param_2)

{
  bool bVar1;
  int iVar2;
  undefined4 local_10;
  
  do {
    local_10 = *param_1;
    iVar2 = FUN_1ff9b214(param_2,&local_10);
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
