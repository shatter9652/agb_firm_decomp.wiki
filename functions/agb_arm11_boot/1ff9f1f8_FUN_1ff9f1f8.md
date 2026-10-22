# `FUN_1ff9f1f8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9f1f8` |
| Size | `0x4e` bytes |
| Kind | regular |
| Source | [`1ff9f1f8_FUN_1ff9f1f8.c`](../../../src/agb_arm11_boot/c/1ff9f1f8_FUN_1ff9f1f8.c) |

## Signature

```c
void FUN_1ff9f1f8(int param_1,undefined4 param_2,undefined4 param_3,undefined4 *param_4);
```

## Callers

- `1ff9da50 FUN_1ff9da50`

## Callees

- `1ff9f248 FUN_1ff9f248`
- `1ff9ed48 FUN_1ff9ed48`
- `1ff9f1ac FUN_1ff9f1ac`

## Decompiled body

```c
void FUN_1ff9f1f8(int param_1,undefined4 param_2,undefined4 param_3,undefined4 *param_4)

{
  int iVar1;
  undefined4 *local_10;
  undefined4 *local_c;
  
  local_10 = *(undefined4 **)(param_1 + 0xc);
  local_c = param_4;
  FUN_1ff9ed48(&local_c,param_1);
  iVar1 = 0x3f;
  for (; local_10 != local_c; local_10 = (undefined4 *)*local_10) {
    if (*(int *)(local_10[2] + 0x6c) < iVar1) {
      iVar1 = *(int *)(local_10[2] + 0x6c);
    }
  }
  if (*(int *)(param_1 + 0x24) != iVar1) {
    *(int *)(param_1 + 0x24) = iVar1;
    if (*(int *)(param_1 + 0x20) != 0) {
      FUN_1ff9f1ac(*(int *)(param_1 + 0x20),param_1);
      FUN_1ff9f248(*(undefined4 *)(param_1 + 0x20),param_1);
    }
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
