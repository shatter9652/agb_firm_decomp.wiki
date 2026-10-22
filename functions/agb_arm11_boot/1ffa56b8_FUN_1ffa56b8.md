# `FUN_1ffa56b8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa56b8` |
| Size | `0x4c` bytes |
| Kind | wrapper (single call) |
| Source | [`1ffa56b8_FUN_1ffa56b8.c`](../../../src/agb_arm11_boot/c/1ffa56b8_FUN_1ffa56b8.c) |

## Signature

```c
undefined4 FUN_1ffa56b8(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `1ffa11d0 FUN_1ffa11d0`

## Callees

- `1ffa129c FUN_1ffa129c`

## Decompiled body

```c
undefined4 FUN_1ffa56b8(undefined4 *param_1,undefined4 param_2)

{
  bool bVar1;
  int iVar2;
  undefined4 local_10;
  
  do {
    local_10 = *param_1;
    iVar2 = FUN_1ffa129c(param_2,&local_10);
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
