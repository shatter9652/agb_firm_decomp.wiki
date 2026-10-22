# `FUN_1ff9fe04`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9fe04` |
| Size | `0x70` bytes |
| Kind | regular |
| Source | [`1ff9fe04_FUN_1ff9fe04.c`](../../../src/agb_arm11_boot/c/1ff9fe04_FUN_1ff9fe04.c) |

## Signature

```c
void FUN_1ff9fe04(int param_1);
```

## Callers

- `1ff9b920 FUN_1ff9b920`
- `1ffa0314 FUN_1ffa0314`

## Callees

- `1ff9f2d0 FUN_1ff9f2d0`
- `1ffa5610 FUN_1ffa5610`
- `1ff9e464 FUN_1ff9e464`
- `1ff9e420 FUN_1ff9e420`
- `1ffa55f8 FUN_1ffa55f8`

## Referenced data

- `1ff9fe74 undefined4`
- `1ff9fe78 undefined4`

## Decompiled body

```c
void FUN_1ff9fe04(int param_1)

{
  int iVar1;
  int iVar2;
  
  iVar2 = FUN_1ff9f2d0();
  iVar1 = DAT_1ff9fe74;
  if (*(char *)(param_1 + 0x29) == '\0') {
    *(undefined1 *)(param_1 + 8) = 1;
    if ((*DAT_1ff9fe78 == param_1) && (iVar2 != 0)) {
      FUN_1ff9e420(iVar1,1);
      *(int *)(iVar1 + 4) = param_1;
      FUN_1ff9e464(iVar1,0);
    }
    if (DAT_1ff9fe78[iVar2] == param_1) {
      *(undefined1 *)(iVar2 * 4 + param_1 + 8) = 0;
      FUN_1ffa55f8(*(undefined1 *)(param_1 + 0x28));
      return;
    }
  }
  else {
    if (iVar2 != 0) {
      FUN_1ff9e420(DAT_1ff9fe74,2);
      *(int *)(iVar1 + 4) = param_1;
      FUN_1ff9e464(iVar1,0);
    }
    FUN_1ffa5610();
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
