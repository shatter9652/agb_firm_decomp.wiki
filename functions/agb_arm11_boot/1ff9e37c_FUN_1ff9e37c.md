# `FUN_1ff9e37c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9e37c` |
| Size | `0x3a` bytes |
| Kind | regular |
| Source | [`1ff9e37c_FUN_1ff9e37c.c`](../../../src/agb_arm11_boot/c/1ff9e37c_FUN_1ff9e37c.c) |

## Signature

```c
void FUN_1ff9e37c(int param_1,int *param_2,undefined4 *param_3,int param_4);
```

## Callers

- `1ffa0a2a FUN_1ffa0a2a`
- `1ff9b920 FUN_1ff9b920`

## Callees

- `1ff9e832 FUN_1ff9e832`
- `1ff9e374 FUN_1ff9e374`
- `1ffa113a FUN_1ffa113a`
- `1ffa10fe FUN_1ffa10fe`

## Decompiled body

```c
void FUN_1ff9e37c(int param_1,int *param_2,undefined4 *param_3,int param_4)

{
  int iVar1;
  int local_20;
  int *piStack_1c;
  undefined4 *puStack_18;
  int iStack_14;
  
  local_20 = param_1;
  piStack_1c = param_2;
  puStack_18 = param_3;
  iStack_14 = param_4;
  iVar1 = FUN_1ffa10fe(param_1 + 0x10,param_4);
  if ((param_2 == (int *)0x0) || (iVar1 == 0)) {
    FUN_1ffa113a(param_1 + 0x10);
    FUN_1ff9e374();
  }
  else {
    FUN_1ff9e832(&local_20);
    *param_2 = local_20;
    param_2[1] = (int)piStack_1c;
    param_2[2] = (int)puStack_18;
    param_2[3] = iStack_14;
    *param_3 = 0;
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
