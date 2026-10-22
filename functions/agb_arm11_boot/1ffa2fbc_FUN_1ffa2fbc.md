# `FUN_1ffa2fbc`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa2fbc` |
| Size | `0x40` bytes |
| Kind | regular |
| Source | [`1ffa2fbc_FUN_1ffa2fbc.c`](../../../src/agb_arm11_boot/c/1ffa2fbc_FUN_1ffa2fbc.c) |

## Signature

```c
undefined4 FUN_1ffa2fbc(int param_1,int param_2,int param_3);
```

## Callers

- `1ffa3000 FUN_1ffa3000`

## Callees

- `1ff9f3a6 FUN_1ff9f3a6`
- `1ff9f39a FUN_1ff9f39a`

## Referenced data

- `1ffa2ffc undefined4`

## Decompiled body

```c
undefined4 FUN_1ffa2fbc(int param_1,int param_2,int param_3)

{
  undefined4 uVar1;
  int *piVar2;
  
  piVar2 = (int *)(param_3 * 0x100 + param_1 + param_2 * 8);
  if (*piVar2 == 0) {
    uVar1 = FUN_1ff9f3a6(0xb,1,DAT_1ffa2ffc);
    return uVar1;
  }
  if (((char)piVar2[1] != '\0') && (*(char *)((int)piVar2 + 5) != '\0')) {
    *(undefined1 *)((int)piVar2 + 5) = 0;
    FUN_1ff9f39a(param_2,(int)*(char *)((int)piVar2 + 6));
    return 0;
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
