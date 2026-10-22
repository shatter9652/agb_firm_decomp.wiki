# `FUN_1ffa507c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa507c` |
| Size | `0x4c` bytes |
| Kind | wrapper (single call) |
| Source | [`1ffa507c_FUN_1ffa507c.c`](../../../src/agb_arm11_boot/c/1ffa507c_FUN_1ffa507c.c) |

## Signature

```c
undefined4 FUN_1ffa507c(undefined1 *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `1ff98daa FUN_1ff98daa`

## Callees

- `1ff9b1ec FUN_1ff9b1ec`

## Decompiled body

```c
undefined4
FUN_1ffa507c(undefined1 *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4)

{
  bool bVar1;
  int iVar2;
  undefined4 local_10;
  
  local_10 = param_4;
  do {
    local_10 = CONCAT31(local_10._1_3_,*param_1);
    iVar2 = FUN_1ff9b1ec(param_2,&local_10);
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
