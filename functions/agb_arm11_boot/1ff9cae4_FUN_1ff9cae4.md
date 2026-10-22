# `FUN_1ff9cae4`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9cae4` |
| Size | `0x4a` bytes |
| Kind | regular |
| Source | [`1ff9cae4_FUN_1ff9cae4.c`](../../../src/agb_arm11_boot/c/1ff9cae4_FUN_1ff9cae4.c) |

## Signature

```c
void FUN_1ff9cae4(void);
```

## Callers

- `1ff981b4 FUN_1ff981b4`

## Callees

- `1ff9c92c FUN_1ff9c92c`
- `1ff9d230 FUN_1ff9d230`

## Referenced data

- `1ff9cb30 undefined4`
- `1ff9cb34 undefined4`

## Decompiled body

```c
void FUN_1ff9cae4(void)

{
  int *piVar1;
  int iVar2;
  
  piVar1 = (int *)FUN_1ff9d230();
  iVar2 = DAT_1ff9cb30;
  piVar1[6] = 0;
  piVar1[10] = 0;
  *piVar1 = iVar2;
  piVar1[0xc] = 0;
  piVar1[5] = iVar2 + 0x54;
  piVar1[9] = iVar2 + 0x60;
  piVar1[0xb] = iVar2 + 0x6c;
  iVar2 = DAT_1ff9cb34;
  *(undefined1 *)((int)piVar1 + 0x36) = 0;
  piVar1[0x12] = 0;
  piVar1[0x11] = iVar2;
  iVar2 = FUN_1ff9c92c(piVar1 + 0x14);
  *(undefined4 *)(iVar2 + 0xc) = 0;
  iVar2 = FUN_1ff9c92c(iVar2 + 0x10);
  *(undefined1 *)(iVar2 + 0x1e) = 0;
  *(undefined4 *)(iVar2 + 0x20) = 0;
  *(undefined4 *)(iVar2 + 0x28) = 0;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
