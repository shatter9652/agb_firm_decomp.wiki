# `FUN_1ffab074`

| | |
|---|---|
| Module | [`agb_arm11_entry`](../../processes/agb_arm11_entry.md) |
| Address | `1ffab074` |
| Size | `0x2a` bytes |
| Kind | leaf |
| Source | [`1ffab074_FUN_1ffab074.c`](../../../src/agb_arm11_entry/c/1ffab074_FUN_1ffab074.c) |

## Signature

```c
undefined4 FUN_1ffab074(undefined4 param_1,undefined4 param_2);
```

## Callers

- `1ffab2ec FUN_1ffab2ec`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ffab074(undefined4 param_1,undefined4 param_2)

{
  int iVar1;
  undefined4 uVar2;
  undefined1 auStack_18 [8];
  uint local_10;
  int local_c;
  undefined1 auStack_8 [8];
  
  iVar1 = func_0x1fefdd80(param_1,auStack_18,auStack_8,param_2);
  if (((iVar1 < 0) || (-1 < local_c << 0x13)) || ((~local_10 & 3) != 0)) {
    uVar2 = 0;
  }
  else {
    uVar2 = 1;
  }
  return uVar2;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
