# `FUN_1ffa545c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa545c` |
| Size | `0x4c` bytes |
| Kind | wrapper (single call) |
| Source | [`1ffa545c_FUN_1ffa545c.c`](../../../src/agb_arm11_boot/c/1ffa545c_FUN_1ffa545c.c) |

## Signature

```c
undefined4 FUN_1ffa545c(undefined2 *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `1ff99f98 FUN_1ff99f98`
- `1ff9c4c4 FUN_1ff9c4c4`

## Callees

- `1ffa0a84 FUN_1ffa0a84`

## Decompiled body

```c
undefined4
FUN_1ffa545c(undefined2 *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4)

{
  bool bVar1;
  int iVar2;
  undefined4 local_10;
  
  local_10 = param_4;
  do {
    local_10 = CONCAT22(local_10._2_2_,*param_1);
    iVar2 = FUN_1ffa0a84(param_2,&local_10);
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
