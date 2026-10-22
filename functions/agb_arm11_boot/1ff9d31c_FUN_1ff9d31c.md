# `FUN_1ff9d31c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9d31c` |
| Size | `0x70` bytes |
| Kind | regular |
| Source | [`1ff9d31c_FUN_1ff9d31c.c`](../../../src/agb_arm11_boot/c/1ff9d31c_FUN_1ff9d31c.c) |

## Signature

```c
undefined4 FUN_1ff9d31c(int param_1,int param_2,undefined4 param_3,uint param_4);
```

## Callers

- `1ff9a80c FUN_1ff9a80c`
- `1ff96eb4 FUN_1ff96eb4`

## Callees

- `1ff9b3c0 FUN_1ff9b3c0`
- `1ff9c9bc FUN_1ff9c9bc`
- `1ff9f4f0 FUN_1ff9f4f0`
- `1ff9faec FUN_1ff9faec`
- `1ff9f3bc FUN_1ff9f3bc`

## Decompiled body

```c
undefined4 FUN_1ff9d31c(int param_1,int param_2,undefined4 param_3,uint param_4)

{
  undefined4 uVar1;
  uint uStack_18;
  
  uStack_18 = param_4;
  FUN_1ff9faec(&uStack_18,param_1 + 0x48);
  if ((int)param_4 < 0) {
    FUN_1ff9b3c0(param_1,param_2 << 0xc);
  }
  param_4 = param_4 & 0xf00;
  if (param_4 != 0x100) {
    if (param_4 == 0x200) {
      param_1 = param_1 + 0x10;
    }
    else {
      if (param_4 != 0x300) {
        FUN_1ff9f4f0();
        FUN_1ff9f3bc(&uStack_18);
        return 0;
      }
      param_1 = param_1 + 0x20;
    }
  }
  uVar1 = FUN_1ff9c9bc(param_1,param_2,param_3);
  FUN_1ff9f3bc(&uStack_18);
  return uVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
