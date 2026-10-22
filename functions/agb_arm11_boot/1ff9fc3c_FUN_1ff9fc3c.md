# `FUN_1ff9fc3c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9fc3c` |
| Size | `0x40` bytes |
| Kind | regular |
| Source | [`1ff9fc3c_FUN_1ff9fc3c.c`](../../../src/agb_arm11_boot/c/1ff9fc3c_FUN_1ff9fc3c.c) |

## Signature

```c
void FUN_1ff9fc3c(int param_1,undefined4 param_2,int param_3,undefined4 param_4);
```

## Callers

- `1ff9b814 FUN_1ff9b814`

## Callees

- `1ffa0e98 FUN_1ffa0e98`
- `1ffa0e7c FUN_1ffa0e7c`
- `1ff9faec FUN_1ff9faec`
- `1ff9f3bc FUN_1ff9f3bc`

## Referenced data

- `1ff9fc7c undefined4`
- `1ff9fc80 undefined4`

## Decompiled body

```c
void FUN_1ff9fc3c(int param_1,undefined4 param_2,int param_3,undefined4 param_4)

{
  int iVar1;
  uint uVar2;
  undefined4 uStack_18;
  
  uStack_18 = param_4;
  FUN_1ff9faec(&uStack_18,DAT_1ff9fc7c);
  FUN_1ffa0e98();
  FUN_1ffa0e7c(param_1);
  iVar1 = DAT_1ff9fc80;
  if (param_3 == 0) {
    uVar2 = 0;
  }
  else {
    uVar2 = 2;
  }
  *(uint *)(DAT_1ff9fc80 + 8) = param_1 << 0x18 | (uVar2 | 0xa0) << 0x10;
  *(undefined4 *)(iVar1 + 0xc) = param_2;
  *(undefined4 *)(iVar1 + 4) = 0;
  FUN_1ff9f3bc(&uStack_18);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
