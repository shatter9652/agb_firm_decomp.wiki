# `FUN_1ffa13a8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa13a8` |
| Size | `0x3e` bytes |
| Kind | regular |
| Source | [`1ffa13a8_FUN_1ffa13a8.c`](../../../src/agb_arm11_boot/c/1ffa13a8_FUN_1ffa13a8.c) |

## Signature

```c
void FUN_1ffa13a8(int param_1);
```

## Callers

- `1ffa1050 FUN_1ffa1050`

## Callees

- `1ff9f2d0 FUN_1ff9f2d0`
- `1ffa57d0 FUN_1ffa57d0`
- `1ff9ef4c FUN_1ff9ef4c`
- `1ff9ef5c FUN_1ff9ef5c`
- `1ffa55b8 FUN_1ffa55b8`
- `1ff9ef7c FUN_1ff9ef7c`

## Referenced data

- `1ffa13e8 undefined4`
- `1ffa13ec undefined4`

## Decompiled body

```c
void FUN_1ffa13a8(int param_1)

{
  int *piVar1;
  int iVar2;
  int iVar3;
  
  piVar1 = DAT_1ffa13e8;
  iVar3 = *DAT_1ffa13e8;
  if (iVar3 != 0) {
    iVar2 = FUN_1ff9f2d0();
    if (iVar2 == param_1) {
      FUN_1ff9ef4c();
      FUN_1ff9ef5c(*(undefined4 *)(iVar3 + 0x88));
      FUN_1ffa57d0();
      FUN_1ff9ef7c(piVar1,0);
      return;
    }
    FUN_1ffa55b8(param_1 * 8 + DAT_1ffa13ec,param_1,iVar3);
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
