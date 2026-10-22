# `FUN_1ffa5ae0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa5ae0` |
| Size | `0x4c` bytes |
| Kind | wrapper (single call) |
| Source | [`1ffa5ae0_FUN_1ffa5ae0.c`](../../../src/agb_arm11_boot/c/1ffa5ae0_FUN_1ffa5ae0.c) |

## Signature

```c
undefined4 FUN_1ffa5ae0(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `1ff9fb90 FUN_1ff9fb90`

## Callees

- `1ffa1c68 FUN_1ffa1c68`

## Decompiled body

```c
undefined4 FUN_1ffa5ae0(undefined4 *param_1,undefined4 param_2)

{
  bool bVar1;
  int iVar2;
  undefined4 local_10;
  
  do {
    local_10 = *param_1;
    iVar2 = FUN_1ffa1c68(param_2,&local_10);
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
