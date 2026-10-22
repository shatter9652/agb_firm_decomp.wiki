# `FUN_1ff9cc7c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9cc7c` |
| Size | `0x4c` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9cc7c_FUN_1ff9cc7c.c`](../../../src/agb_arm11_boot/c/1ff9cc7c_FUN_1ff9cc7c.c) |

## Signature

```c
undefined4 FUN_1ff9cc7c(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `1ff98f38 FUN_1ff98f38`

## Callees

- `1ff9a1b0 FUN_1ff9a1b0`

## Decompiled body

```c
undefined4 FUN_1ff9cc7c(undefined4 *param_1,undefined4 param_2)

{
  bool bVar1;
  int iVar2;
  undefined4 local_10;
  
  do {
    local_10 = *param_1;
    iVar2 = FUN_1ff9a1b0(param_2,&local_10);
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
