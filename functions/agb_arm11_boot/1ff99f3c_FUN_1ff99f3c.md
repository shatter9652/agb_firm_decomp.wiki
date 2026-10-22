# `FUN_1ff99f3c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff99f3c` |
| Size | `0x52` bytes |
| Kind | regular |
| Source | [`1ff99f3c_FUN_1ff99f3c.c`](../../../src/agb_arm11_boot/c/1ff99f3c_FUN_1ff99f3c.c) |

## Signature

```c
undefined4 FUN_1ff99f3c(int param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `1ffa34c0 FUN_1ffa34c0`
- `1ff9c8ec FUN_1ff9c8ec`

## Callees

- `1ff9a70c FUN_1ff9a70c`
- `1ffa5208 FUN_1ffa5208`
- `1ff9aecc FUN_1ff9aecc`
- `1ff9aae0 FUN_1ff9aae0`

## Referenced data

- `1ff99f90 undefined4`
- `1ff99f94 undefined4`

## Decompiled body

```c
undefined4 FUN_1ff99f3c(int param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4)

{
  int iVar1;
  undefined4 uVar2;
  uint uVar3;
  undefined4 uStack_18;
  
  uStack_18 = param_4;
  iVar1 = FUN_1ffa5208(param_1 + 0x40,&uStack_18,0);
  uVar2 = 0;
  if (iVar1 != 0) {
    FUN_1ff9aae0(param_1,*DAT_1ff99f90);
    uVar2 = DAT_1ff99f94;
    uVar3 = 0;
    do {
      if ((*(uint *)((uVar3 >> 5) * 4 + param_1 + 0x84) & 1 << (uVar3 & 0x1f)) != 0) {
        FUN_1ff9aecc(uVar2,uVar3);
      }
      uVar3 = uVar3 + 1;
    } while ((int)uVar3 < 0x80);
    FUN_1ff9a70c(param_1 + 0x94);
    uVar2 = 1;
  }
  return uVar2;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
