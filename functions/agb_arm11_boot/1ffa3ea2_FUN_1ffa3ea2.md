# `FUN_1ffa3ea2`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa3ea2` |
| Size | `0x32` bytes |
| Kind | wrapper (single call) |
| Source | [`1ffa3ea2_FUN_1ffa3ea2.c`](../../../src/agb_arm11_boot/c/1ffa3ea2_FUN_1ffa3ea2.c) |

## Signature

```c
undefined4 FUN_1ffa3ea2(int *param_1,int *param_2);
```

## Callers

- `1ffa4194 FUN_1ffa4194`

## Callees

- `1ff9f95c FUN_1ff9f95c`

## Decompiled body

```c
undefined4 FUN_1ffa3ea2(int *param_1,int *param_2)

{
  int iVar1;
  undefined4 uVar2;
  int iVar3;
  int iVar4;
  
  iVar1 = param_1[1] - *param_1;
  iVar4 = param_1[2] - *param_1;
  if ((iVar1 <= param_2[1]) && (param_2[2] <= iVar4)) {
    iVar3 = *param_2;
    if (iVar3 < 1) {
      iVar4 = iVar1 - (param_2[1] - iVar3);
    }
    else {
      iVar4 = iVar4 - (param_2[2] - iVar3);
    }
    uVar2 = FUN_1ff9f95c(iVar4);
    return uVar2;
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
