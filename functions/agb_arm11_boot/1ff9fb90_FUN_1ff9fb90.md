# `FUN_1ff9fb90`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9fb90` |
| Size | `0x18` bytes |
| Kind | regular |
| Source | [`1ff9fb90_FUN_1ff9fb90.c`](../../../src/agb_arm11_boot/c/1ff9fb90_FUN_1ff9fb90.c) |

## Signature

```c
void FUN_1ff9fb90(undefined4 param_1,int param_2,undefined4 param_3,int param_4);
```

## Callers

- `1ff9e6ec FUN_1ff9e6ec`
- `1ffa0700 FUN_1ffa0700`
- `1ff9e9d8 FUN_1ff9e9d8`
- `1ffa0974 FUN_1ffa0974`
- `1ff9fb28 FUN_1ff9fb28`
- `1ff9e70c FUN_1ff9e70c`
- `1ffa0b24 FUN_1ffa0b24`
- `1ffa429c FUN_1ffa429c`

## Callees

- `1ffa5ae0 FUN_1ffa5ae0`
- `1ff9f4f0 FUN_1ff9f4f0`

## Decompiled body

```c
void FUN_1ff9fb90(undefined4 param_1,int param_2,undefined4 param_3,int param_4)

{
  int local_8 [2];
  
  if (param_2 != 0) {
    local_8[0] = param_2;
    FUN_1ffa5ae0(param_1,local_8,0);
    return;
  }
  local_8[0] = param_4;
  FUN_1ff9f4f0();
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
