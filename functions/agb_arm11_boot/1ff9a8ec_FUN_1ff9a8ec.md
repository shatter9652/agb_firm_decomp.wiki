# `FUN_1ff9a8ec`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9a8ec` |
| Size | `0x40` bytes |
| Kind | regular |
| Source | [`1ff9a8ec_FUN_1ff9a8ec.c`](../../../src/agb_arm11_boot/c/1ff9a8ec_FUN_1ff9a8ec.c) |

## Signature

```c
int FUN_1ff9a8ec(int *param_1);
```

## Callers

- `1ff99fac FUN_1ff99fac`

## Callees

- `1ff9f55c FUN_1ff9f55c`
- `1ff9f5c4 FUN_1ff9f5c4`

## Referenced data

- `1ff9a92c undefined4`

## Decompiled body

```c
int FUN_1ff9a8ec(int *param_1)

{
  int iVar1;
  int iVar2;
  
  FUN_1ff9f55c(DAT_1ff9a92c);
  iVar1 = 0;
  do {
    if (*(char *)((int)param_1 + iVar1 + 0xc) != '\0') {
      *(undefined1 *)((int)param_1 + iVar1 + 0xc) = 0;
      param_1[2] = param_1[2] + 1;
      iVar2 = *param_1;
      FUN_1ff9f5c4(DAT_1ff9a92c);
      return iVar2 + iVar1 * 0x200;
    }
    iVar1 = iVar1 + 1;
  } while (iVar1 < 8);
  FUN_1ff9f5c4(DAT_1ff9a92c);
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
