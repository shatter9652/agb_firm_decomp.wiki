# `FUN_1ff9eb18`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9eb18` |
| Size | `0x3c` bytes |
| Kind | regular |
| Source | [`1ff9eb18_FUN_1ff9eb18.c`](../../../src/agb_arm11_boot/c/1ff9eb18_FUN_1ff9eb18.c) |

## Signature

```c
void FUN_1ff9eb18(uint param_1,uint param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `1ffa1454 FUN_1ffa1454`
- `1ff9eb06 FUN_1ff9eb06`
- `1ff9ea90 FUN_1ff9ea90`
- `1ffa15d4 FUN_1ffa15d4`

## Callees

- `1ff9eba4 FUN_1ff9eba4`
- `1ff9f3f8 FUN_1ff9f3f8`
- `1ffa54a8 FUN_1ffa54a8`
- `1ffa0fe8 FUN_1ffa0fe8`
- `1ff9eb54 FUN_1ff9eb54`

## Decompiled body

```c
void FUN_1ff9eb18(uint param_1,uint param_2,undefined4 param_3,undefined4 param_4)

{
  uint uVar1;
  undefined4 uStack_10;
  
  uStack_10 = param_4;
  if (param_2 < 0x4000) {
    uVar1 = param_1 + param_2 + 0x1f & 0xffffffe0;
    FUN_1ff9eb54(&uStack_10,1,param_1 & 0xffffffe0,uVar1);
    FUN_1ffa54a8(param_1 & 0xffffffe0,uVar1);
    FUN_1ff9eba4(&uStack_10);
  }
  else {
    FUN_1ffa0fe8();
  }
  FUN_1ff9f3f8();
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
