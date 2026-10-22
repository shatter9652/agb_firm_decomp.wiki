# `FUN_1ff9bc0c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9bc0c` |
| Size | `0x40` bytes |
| Kind | regular |
| Source | [`1ff9bc0c_FUN_1ff9bc0c.c`](../../../src/agb_arm11_boot/c/1ff9bc0c_FUN_1ff9bc0c.c) |

## Signature

```c
undefined4 FUN_1ff9bc0c(int param_1,int param_2);
```

## Callers

- `1ff9ae88 FUN_1ff9ae88`
- `1ffa3000 FUN_1ffa3000`

## Callees

- `1ff9f3a6 FUN_1ff9f3a6`
- `1ffa0688 FUN_1ffa0688`

## Referenced data

- `1ff9bc4c undefined4`

## Decompiled body

```c
undefined4 FUN_1ff9bc0c(int param_1,int param_2)

{
  undefined4 uVar1;
  
  param_1 = param_2 * 8 + -0x100 + param_1;
  if (*(int *)(param_1 + 0x100) == 0) {
    uVar1 = FUN_1ff9f3a6(0xb,1,DAT_1ff9bc4c);
    return uVar1;
  }
  if ((*(char *)(param_1 + 0x104) != '\0') && (*(char *)(param_1 + 0x105) != '\0')) {
    *(undefined1 *)(param_1 + 0x105) = 0;
    FUN_1ffa0688(param_2);
    return 0;
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
