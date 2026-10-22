# `FUN_1ffa33dc`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa33dc` |
| Size | `0x2a` bytes |
| Kind | regular |
| Source | [`1ffa33dc_FUN_1ffa33dc.c`](../../../src/agb_arm11_boot/c/1ffa33dc_FUN_1ffa33dc.c) |

## Signature

```c
void FUN_1ffa33dc(int param_1,undefined4 param_2,uint param_3,undefined4 param_4);
```

## Callers

- `1ffa3210 FUN_1ffa3210`

## Callees

- `1ffa34c0 FUN_1ffa34c0`
- `1ffa5554 FUN_1ffa5554`

## Decompiled body

```c
void FUN_1ffa33dc(int param_1,undefined4 param_2,uint param_3,undefined4 param_4)

{
  uint local_10;
  undefined4 local_c;
  
  local_10 = param_3;
  local_c = param_4;
  FUN_1ffa5554(param_1 + 0x44,&local_10,0);
  local_c = CONCAT22((short)((uint)local_c >> 0x10),(short)local_10);
  if ((short)local_10 < 1) {
    local_10 = local_10 & 0xffff;
    FUN_1ffa34c0(param_1);
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
