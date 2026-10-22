# `FUN_1ff9ab5c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9ab5c` |
| Size | `0x3c` bytes |
| Kind | regular |
| Source | [`1ff9ab5c_FUN_1ff9ab5c.c`](../../../src/agb_arm11_boot/c/1ff9ab5c_FUN_1ff9ab5c.c) |

## Signature

```c
longlong FUN_1ff9ab5c(uint *param_1,uint param_2,uint param_3,undefined4 param_4);
```

## Callers

- `1ff990bc FUN_1ff990bc`

## Callees

- `1ff9e3b8 FUN_1ff9e3b8`
- `1ffa5410 FUN_1ffa5410`
- `1ff9e3c0 FUN_1ff9e3c0`
- `1ff9e730 FUN_1ff9e730`

## Decompiled body

```c
longlong FUN_1ff9ab5c(uint *param_1,uint param_2,uint param_3,undefined4 param_4)

{
  undefined4 uVar1;
  int iVar2;
  uint local_20;
  uint local_1c;
  undefined4 uStack_18;
  
  local_20 = param_2;
  local_1c = param_3;
  uStack_18 = param_4;
  uVar1 = FUN_1ff9e730();
  iVar2 = FUN_1ff9e3c0(param_2);
  if (iVar2 != 0) {
    local_20 = param_3;
    FUN_1ffa5410(param_2,&local_20,0);
    *param_1 = local_1c;
    FUN_1ff9e3b8(uVar1);
    return CONCAT44(local_20,1);
  }
  FUN_1ff9e3b8(uVar1);
  return (ulonglong)local_20 << 0x20;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
