# `FUN_1ff9d12c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9d12c` |
| Size | `0x42` bytes |
| Kind | regular |
| Source | [`1ff9d12c_FUN_1ff9d12c.c`](../../../src/agb_arm11_boot/c/1ff9d12c_FUN_1ff9d12c.c) |

## Signature

```c
undefined4 FUN_1ff9d12c(undefined4 *param_1,int param_2);
```

## Callers

- `1ff99654 FUN_1ff99654`

## Callees

- `1ff9eddc FUN_1ff9eddc`
- `1ff9f608 FUN_1ff9f608`

## Decompiled body

```c
undefined4 FUN_1ff9d12c(undefined4 *param_1,int param_2)

{
  undefined4 uVar1;
  int iVar2;
  int iVar3;
  
  iVar3 = 0;
  iVar2 = 0;
  if (param_2 != 0) {
    iVar3 = FUN_1ff9eddc(param_1[2]);
    iVar2 = FUN_1ff9eddc(param_2);
    param_1[2] = param_2;
  }
  param_1[3] = param_1[2];
  uVar1 = FUN_1ff9f608(param_1[4] + 0x1c);
  *param_1 = uVar1;
  if ((iVar3 != iVar2) && ((iVar3 < 8 || (iVar2 < 8)))) {
    return 0;
  }
  return 1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
