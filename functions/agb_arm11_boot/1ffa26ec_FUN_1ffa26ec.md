# `FUN_1ffa26ec`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa26ec` |
| Size | `0x44` bytes |
| Kind | regular |
| Source | [`1ffa26ec_FUN_1ffa26ec.c`](../../../src/agb_arm11_boot/c/1ffa26ec_FUN_1ffa26ec.c) |

## Signature

```c
int FUN_1ffa26ec(int param_1,int param_2);
```

## Callers

- `1ffa3210 FUN_1ffa3210`

## Callees

- `1ffa5704 FUN_1ffa5704`
- `1ff9b920 FUN_1ff9b920`

## Referenced data

- `1ffa2734 undefined4`
- `1ffa2730 undefined4`

## Decompiled body

```c
int FUN_1ffa26ec(int param_1,int param_2)

{
  int iVar1;
  undefined4 local_30;
  undefined4 uStack_2c;
  undefined4 uStack_28;
  undefined4 local_24;
  int local_1c;
  int iStack_18;
  
  local_30 = *(undefined4 *)(DAT_1ffa2734 + 0xc);
  uStack_2c = *(undefined4 *)(DAT_1ffa2734 + 0x10);
  uStack_28 = *(undefined4 *)(DAT_1ffa2734 + 0x14);
  local_24 = 0x300;
  local_1c = param_1;
  iStack_18 = param_2;
  iVar1 = FUN_1ff9b920(DAT_1ffa2730,param_2 + -0x1000,1,0);
  if (-1 < iVar1) {
    local_30 = 0x1000;
    FUN_1ffa5704(local_1c + 0x20,&local_30,0);
  }
  return iVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
