# `FUN_1ff9c4b0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9c4b0` |
| Size | `0x14` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9c4b0_FUN_1ff9c4b0.c`](../../../src/agb_arm11_boot/c/1ff9c4b0_FUN_1ff9c4b0.c) |

## Signature

```c
uint FUN_1ff9c4b0(undefined4 param_1,undefined4 param_2,undefined4 param_3,uint param_4);
```

## Callers

- `1ff9e934 FUN_1ff9e934`

## Callees

- `1ffa5554 FUN_1ffa5554`

## Decompiled body

```c
uint FUN_1ff9c4b0(undefined4 param_1,undefined4 param_2,undefined4 param_3,uint param_4)

{
  uint local_c;
  
  local_c = param_4;
  FUN_1ffa5554(param_1,&local_c,0,param_4,param_3);
  return local_c & 0xffff;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
