# `FUN_1ff9b5cc`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9b5cc` |
| Size | `0xa8` bytes |
| Kind | regular |
| Source | [`1ff9b5cc_FUN_1ff9b5cc.c`](../../../src/agb_arm11_boot/c/1ff9b5cc_FUN_1ff9b5cc.c) |

## Signature

```c
void FUN_1ff9b5cc(void);
```

## Callers

- `1ff99654 FUN_1ff99654`

## Callees

- `1ff9fbf8 FUN_1ff9fbf8`
- `1ff9c5b8 FUN_1ff9c5b8`
- `1ff9fbe4 FUN_1ff9fbe4`
- `1ff9dbcc FUN_1ff9dbcc`
- `1ff9c60c FUN_1ff9c60c`
- `1ff9c5f8 FUN_1ff9c5f8`

## Referenced data

- `1ff9b674 undefined4`

## Decompiled body

```c
void FUN_1ff9b5cc(void)

{
  undefined4 *puVar1;
  int iVar2;
  
  puVar1 = (undefined4 *)FUN_1ff9dbcc();
  *puVar1 = DAT_1ff9b674;
  iVar2 = FUN_1ff9c5b8(puVar1 + 0x10);
  iVar2 = FUN_1ff9c5f8(iVar2 + 0x50);
  iVar2 = FUN_1ff9fbe4(iVar2 + 0x40);
  iVar2 = FUN_1ff9c60c(iVar2 + 0x40);
  iVar2 = FUN_1ff9fbf8(iVar2 + 0x40);
  iVar2 = FUN_1ff9c5b8(iVar2 + 0x40);
  iVar2 = FUN_1ff9c5b8(iVar2 + 0x50);
  iVar2 = FUN_1ff9c5f8(iVar2 + 0x50);
  iVar2 = FUN_1ff9c5f8(iVar2 + 0x40);
  iVar2 = FUN_1ff9fbe4(iVar2 + 0x40);
  iVar2 = FUN_1ff9fbe4(iVar2 + 0x40);
  iVar2 = FUN_1ff9c60c(iVar2 + 0x40);
  iVar2 = FUN_1ff9c60c(iVar2 + 0x40);
  iVar2 = FUN_1ff9fbf8(iVar2 + 0x40);
  iVar2 = FUN_1ff9fbf8(iVar2 + 0x40);
  *(undefined4 *)(iVar2 + 0x40) = 0;
  *(undefined1 *)(iVar2 + -0x3d7) = 6;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
