# `FUN_1ffa10fe`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa10fe` |
| Size | `0x3c` bytes |
| Kind | regular |
| Source | [`1ffa10fe_FUN_1ffa10fe.c`](../../../src/agb_arm11_boot/c/1ffa10fe_FUN_1ffa10fe.c) |

## Signature

```c
undefined4 FUN_1ffa10fe(undefined4 param_1,undefined4 param_2,undefined4 *param_3,undefined4 param_4);
```

## Callers

- `1ff9e37c FUN_1ff9e37c`

## Callees

- `1ff9e848 FUN_1ff9e848`
- `1ff9e80c FUN_1ff9e80c`
- `1ff9e824 FUN_1ff9e824`
- `1ff9e856 FUN_1ff9e856`

## Decompiled body

```c
undefined4
FUN_1ffa10fe(undefined4 param_1,undefined4 param_2,undefined4 *param_3,undefined4 param_4)

{
  int iVar1;
  undefined4 *local_18;
  undefined4 local_14;
  
  local_18 = param_3;
  local_14 = param_4;
  local_18 = (undefined4 *)FUN_1ff9e824();
  while( true ) {
    local_14 = FUN_1ff9e848(param_1);
    iVar1 = FUN_1ff9e856(&local_18,&local_14);
    if (iVar1 == 0) {
      return 0;
    }
    iVar1 = FUN_1ff9e80c(local_18[2],param_2);
    if (iVar1 != 0) break;
    local_18 = (undefined4 *)*local_18;
  }
  return local_18[2];
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
