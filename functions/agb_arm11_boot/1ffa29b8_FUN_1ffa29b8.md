# `FUN_1ffa29b8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa29b8` |
| Size | `0x4c` bytes |
| Kind | regular |
| Source | [`1ffa29b8_FUN_1ffa29b8.c`](../../../src/agb_arm11_boot/c/1ffa29b8_FUN_1ffa29b8.c) |

## Signature

```c
undefined4 FUN_1ffa29b8(int param_1);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `1ffa57d0 FUN_1ffa57d0`
- `1ff9ef4c FUN_1ff9ef4c`
- `1ff9ef5c FUN_1ff9ef5c`
- `1ff9ef8c FUN_1ff9ef8c`
- `1ff9ef7c FUN_1ff9ef7c`

## Referenced data

- `1ffa2a04 undefined4`

## Decompiled body

```c
undefined4 FUN_1ffa29b8(int param_1)

{
  int *piVar1;
  int iVar2;
  int iVar3;
  
  piVar1 = DAT_1ffa2a04;
  if (*(int *)(param_1 + 4) != 0) {
    iVar3 = *DAT_1ffa2a04;
    if (*(int *)(param_1 + 4) == iVar3) {
      iVar2 = DAT_1ffa2a04[-4];
      if (iVar2 != iVar3) {
        FUN_1ff9ef4c();
      }
      FUN_1ff9ef5c(*(undefined4 *)(iVar3 + 0x88));
      if (iVar2 != iVar3) {
        FUN_1ffa57d0();
      }
      FUN_1ff9ef7c(piVar1,0);
    }
    FUN_1ff9ef8c();
    *(undefined4 *)(param_1 + 4) = 0;
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
