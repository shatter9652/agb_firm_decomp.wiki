# `FUN_1ff9c85c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9c85c` |
| Size | `0x60` bytes |
| Kind | regular |
| Source | [`1ff9c85c_FUN_1ff9c85c.c`](../../../src/agb_arm11_boot/c/1ff9c85c_FUN_1ff9c85c.c) |

## Signature

```c
undefined4 FUN_1ff9c85c(int param_1,undefined4 param_2,uint param_3,undefined4 param_4,undefined4 param_5,undefined4 param_6,undefined4 param_7);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `1ff98afc FUN_1ff98afc`
- `1ff9f3ca FUN_1ff9f3ca`
- `1ff99ad8 FUN_1ff99ad8`
- `1ff9faec FUN_1ff9faec`
- `1ff9f3bc FUN_1ff9f3bc`

## Referenced data

- `1ff9c8bc undefined4`

## Decompiled body

```c
undefined4
FUN_1ff9c85c(int param_1,undefined4 param_2,uint param_3,undefined4 param_4,undefined4 param_5,
            undefined4 param_6,undefined4 param_7)

{
  undefined4 uVar1;
  undefined1 auStack_2c [8];
  int iStack_24;
  undefined4 local_20;
  uint uStack_1c;
  undefined4 local_18;
  
  iStack_24 = param_1;
  local_20 = param_2;
  uStack_1c = param_3;
  local_18 = param_4;
  FUN_1ff9faec(auStack_2c,param_1 + 0x400);
  if (param_3 < 0x20) {
    uVar1 = FUN_1ff98afc(param_1,local_20,param_3,local_18,param_5,param_6);
  }
  else if (param_3 - 0x20 < 0x60) {
    uVar1 = FUN_1ff99ad8(param_1,local_20,param_3,local_18,param_5,param_6,param_7);
  }
  else {
    uVar1 = FUN_1ff9f3ca(DAT_1ff9c8bc);
  }
  FUN_1ff9f3bc(auStack_2c);
  return uVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
