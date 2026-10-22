# `FUN_1ffab116`

| | |
|---|---|
| Module | [`agb_arm11_entry`](../../processes/agb_arm11_entry.md) |
| Address | `1ffab116` |
| Size | `0x4e` bytes |
| Kind | wrapper (single call) |
| Source | [`1ffab116_FUN_1ffab116.c`](../../../src/agb_arm11_entry/c/1ffab116_FUN_1ffab116.c) |

## Signature

```c
undefined4 FUN_1ffab116(int param_1,undefined1 param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `1ffab09e FUN_1ffab09e`

## Referenced data

- `1ffab39c undefined4`

## Decompiled body

```c
undefined4 FUN_1ffab116(int param_1,undefined1 param_2,undefined4 param_3,undefined4 param_4)

{
  int iVar1;
  undefined1 local_30 [4];
  undefined4 local_2c;
  undefined4 local_28;
  undefined1 local_18;
  
  if (((*(uint *)(param_1 + 0x4c) & 0x1f) == 0x10 & *DAT_1ffab39c) != 0) {
    func_0x1ff017e8(local_30,0x18);
    local_30[0] = param_2;
    local_2c = param_3;
    local_28 = param_4;
    local_18 = param_2;
    iVar1 = FUN_1ffab09e(param_1,local_30);
    if (iVar1 != 0) {
      return 1;
    }
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
