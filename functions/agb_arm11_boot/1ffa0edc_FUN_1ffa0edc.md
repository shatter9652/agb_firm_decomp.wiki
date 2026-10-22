# `FUN_1ffa0edc`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa0edc` |
| Size | `0x2e` bytes |
| Kind | regular |
| Source | [`1ffa0edc_FUN_1ffa0edc.c`](../../../src/agb_arm11_boot/c/1ffa0edc_FUN_1ffa0edc.c) |

## Signature

```c
void FUN_1ffa0edc(undefined4 param_1,undefined4 param_2);
```

## Callers

- `1ffa0314 FUN_1ffa0314`

## Callees

- `1ff9f2d0 FUN_1ff9f2d0`
- `1ff9e464 FUN_1ff9e464`
- `1ffa57a8 FUN_1ffa57a8`
- `1ff9e420 FUN_1ff9e420`

## Referenced data

- `1ffa0f0c undefined4`

## Decompiled body

```c
void FUN_1ffa0edc(undefined4 param_1,undefined4 param_2)

{
  int iVar1;
  int iVar2;
  
  iVar2 = FUN_1ff9f2d0();
  iVar1 = DAT_1ffa0f0c;
  if (iVar2 != 0) {
    FUN_1ff9e420(DAT_1ffa0f0c,3);
    *(undefined4 *)(iVar1 + 4) = param_1;
    *(undefined4 *)(iVar1 + 8) = param_2;
    FUN_1ff9e464(iVar1,0);
  }
  FUN_1ffa57a8(param_2);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
