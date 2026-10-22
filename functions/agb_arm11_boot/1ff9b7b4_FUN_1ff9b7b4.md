# `FUN_1ff9b7b4`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9b7b4` |
| Size | `0x16` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9b7b4_FUN_1ff9b7b4.c`](../../../src/agb_arm11_boot/c/1ff9b7b4_FUN_1ff9b7b4.c) |

## Signature

```c
void FUN_1ff9b7b4(undefined4 param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `1ff9b0f0 FUN_1ff9b0f0`

## Callees

- `1ffa5378 FUN_1ffa5378`

## Referenced data

- `1ff9b7cc undefined4`

## Decompiled body

```c
void FUN_1ff9b7b4(undefined4 param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4)

{
  undefined4 local_10;
  undefined4 local_c;
  undefined4 uStack_8;
  
  local_c = 0;
  local_10 = param_1;
  uStack_8 = param_4;
  FUN_1ffa5378(DAT_1ff9b7cc,&local_10,0);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
