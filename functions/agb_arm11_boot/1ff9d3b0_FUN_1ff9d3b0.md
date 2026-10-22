# `FUN_1ff9d3b0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9d3b0` |
| Size | `0x3c` bytes |
| Kind | regular |
| Source | [`1ff9d3b0_FUN_1ff9d3b0.c`](../../../src/agb_arm11_boot/c/1ff9d3b0_FUN_1ff9d3b0.c) |

## Signature

```c
undefined4 FUN_1ff9d3b0(int param_1,uint param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `1ff985e0 FUN_1ff985e0`
- `1ff9a20c FUN_1ff9a20c`
- `1ff9935c FUN_1ff9935c`
- `1ff98450 FUN_1ff98450`
- `1ff9a97c FUN_1ff9a97c`
- `1ff98730 FUN_1ff98730`

## Callees

- `1ff9d410 FUN_1ff9d410`
- `1ff9b198 FUN_1ff9b198`
- `1ff9faec FUN_1ff9faec`
- `1ff9f3bc FUN_1ff9f3bc`

## Decompiled body

```c
undefined4 FUN_1ff9d3b0(int param_1,uint param_2,undefined4 param_3,undefined4 param_4)

{
  int iVar1;
  undefined4 uVar2;
  undefined4 uStack_10;
  
  uStack_10 = param_4;
  FUN_1ff9faec(&uStack_10,param_1 + 0x10);
  if ((param_2 >> 0x1e == 0) && (iVar1 = FUN_1ff9b198(param_1,param_2), iVar1 != 0)) {
    FUN_1ff9d410(*(undefined4 *)(iVar1 + 4));
    uVar2 = *(undefined4 *)(iVar1 + 4);
    FUN_1ff9f3bc(&uStack_10);
    return uVar2;
  }
  FUN_1ff9f3bc(&uStack_10);
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
