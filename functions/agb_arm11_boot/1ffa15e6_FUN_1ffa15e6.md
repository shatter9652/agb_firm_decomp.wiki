# `FUN_1ffa15e6`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa15e6` |
| Size | `0x62` bytes |
| Kind | wrapper (single call) |
| Source | [`1ffa15e6_FUN_1ffa15e6.c`](../../../src/agb_arm11_boot/c/1ffa15e6_FUN_1ffa15e6.c) |

## Signature

```c
undefined4 FUN_1ffa15e6(uint *param_1,undefined4 *param_2,uint param_3,uint param_4);
```

## Callers

- `1ff9e60c FUN_1ff9e60c`
- `1ff9e670 FUN_1ff9e670`

## Callees

- `1ffa1648 FUN_1ffa1648`

## Decompiled body

```c
undefined4 FUN_1ffa15e6(uint *param_1,undefined4 *param_2,uint param_3,uint param_4)

{
  undefined4 uVar1;
  undefined4 *puVar2;
  
  if ((param_3 & 3) == 1) {
    puVar2 = (undefined4 *)(((param_4 & 0xfffff) >> 0xc) * 4 + (param_3 & 0xfffffc00) + 0xd0000000);
    *param_2 = puVar2;
    uVar1 = FUN_1ffa1648(param_1,*puVar2,param_4);
    return uVar1;
  }
  if ((param_3 & 3) == 2) {
    *param_2 = 0;
    if ((int)(param_3 << 0xd) < 0) {
      *param_1 = param_3 & 0xff000000 | param_4 & 0xffffff;
      return 0x1000;
    }
    *param_1 = param_3 & 0xfff00000 | param_4 & 0xfffff;
  }
  else {
    *param_2 = 0;
    *param_1 = 0;
  }
  return 0x100;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
