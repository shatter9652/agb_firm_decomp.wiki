# `FUN_1ffa2ea4`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa2ea4` |
| Size | `0x50` bytes |
| Kind | regular |
| Source | [`1ffa2ea4_FUN_1ffa2ea4.c`](../../../src/agb_arm11_boot/c/1ffa2ea4_FUN_1ffa2ea4.c) |

## Signature

```c
void FUN_1ffa2ea4(int param_1,int param_2,undefined4 param_3,uint param_4);
```

## Callers

- `1ffa318c FUN_1ffa318c`

## Callees

- `1ff9f2d0 FUN_1ff9f2d0`
- `1ffa5610 FUN_1ffa5610`
- `1ffa2ef8 FUN_1ffa2ef8`
- `1ff9f4f0 FUN_1ff9f4f0`
- `1ffa57a8 FUN_1ffa57a8`
- `1ffa55f8 FUN_1ffa55f8`
- `1ffa5c08 FUN_1ffa5c08`

## Referenced data

- `1ffa2ef4 undefined4`

## Decompiled body

```c
void FUN_1ffa2ea4(int param_1,int param_2,undefined4 param_3,uint param_4)

{
  int iVar1;
  uint local_8 [2];
  
  local_8[0] = param_4;
  if (param_2 == 1) {
    FUN_1ffa55f8(*(undefined1 *)(param_1 + 0x28));
  }
  else if (param_2 == 2) {
    FUN_1ffa5610();
  }
  else if (param_2 == 3) {
    FUN_1ffa57a8(param_3);
  }
  else if (param_2 == 4) {
    FUN_1ffa2ef8();
  }
  else {
    FUN_1ff9f4f0();
  }
  iVar1 = FUN_1ff9f2d0();
  local_8[0] = local_8[0] & 0xffffff00;
  FUN_1ffa5c08(iVar1 * 0x10 + DAT_1ffa2ef4 + 0xc,local_8,0);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
