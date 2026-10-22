# `FUN_1ff9c4c4`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9c4c4` |
| Size | `0x14` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9c4c4_FUN_1ff9c4c4.c`](../../../src/agb_arm11_boot/c/1ff9c4c4_FUN_1ff9c4c4.c) |

## Signature

```c
uint FUN_1ff9c4c4(undefined4 param_1,undefined4 param_2,undefined4 param_3,uint param_4);
```

## Callers

- `1ff9e934 FUN_1ff9e934`

## Callees

- `1ffa545c FUN_1ffa545c`

## Decompiled body

```c
uint FUN_1ff9c4c4(undefined4 param_1,undefined4 param_2,undefined4 param_3,uint param_4)

{
  uint local_c;
  
  local_c = param_4;
  FUN_1ffa545c(param_1,&local_c,0,param_4,param_3);
  return local_c & 0xffff;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
