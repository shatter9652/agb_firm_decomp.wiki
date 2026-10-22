# `FUN_1ffa50c8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa50c8` |
| Size | `0x4c` bytes |
| Kind | wrapper (single call) |
| Source | [`1ffa50c8_FUN_1ffa50c8.c`](../../../src/agb_arm11_boot/c/1ffa50c8_FUN_1ffa50c8.c) |

## Signature

```c
undefined4 FUN_1ffa50c8(undefined1 *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `1ff98dda FUN_1ff98dda`
- `1ff9a1a0 FUN_1ff9a1a0`

## Callees

- `1ff9b20c FUN_1ff9b20c`

## Decompiled body

```c
undefined4
FUN_1ffa50c8(undefined1 *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4)

{
  bool bVar1;
  int iVar2;
  undefined4 local_10;
  
  local_10 = param_4;
  do {
    local_10 = CONCAT31(local_10._1_3_,*param_1);
    iVar2 = FUN_1ff9b20c(param_2,&local_10);
    if (iVar2 == 0) {
      ClearExclusiveLocal();
      return 0;
    }
    bVar1 = (bool)hasExclusiveAccess(param_1);
  } while (!bVar1);
  *param_1 = (undefined1)local_10;
  return 1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
