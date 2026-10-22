# `FUN_1ff9c4d8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9c4d8` |
| Size | `0x30` bytes |
| Kind | regular |
| Source | [`1ff9c4d8_FUN_1ff9c4d8.c`](../../../src/agb_arm11_boot/c/1ff9c4d8_FUN_1ff9c4d8.c) |

## Signature

```c
void FUN_1ff9c4d8(int param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `1ffa0c7c FUN_1ffa0c7c`
- `1ff9f5c4 FUN_1ff9f5c4`

## Callees

- `1ff9e3b8 FUN_1ff9e3b8`
- `1ffa5508 FUN_1ffa5508`
- `1ff9e730 FUN_1ff9e730`
- `1ff9db3c FUN_1ff9db3c`

## Decompiled body

```c
void FUN_1ff9c4d8(int param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4)

{
  undefined4 uVar1;
  undefined4 local_18;
  undefined4 local_14;
  
  local_18 = param_3;
  local_14 = param_4;
  uVar1 = FUN_1ff9e730();
  FUN_1ffa5508(param_1 + 8,&local_18,0);
  local_14 = local_18;
  if (*(char *)(param_1 + 0xc) != '\0') {
    FUN_1ff9db3c(param_1,0);
  }
  FUN_1ff9e3b8(uVar1);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
