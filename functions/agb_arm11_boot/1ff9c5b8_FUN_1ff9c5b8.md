# `FUN_1ff9c5b8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9c5b8` |
| Size | `0x2a` bytes |
| Kind | regular |
| Source | [`1ff9c5b8_FUN_1ff9c5b8.c`](../../../src/agb_arm11_boot/c/1ff9c5b8_FUN_1ff9c5b8.c) |

## Signature

```c
void FUN_1ff9c5b8(void);
```

## Callers

- `1ff9b5cc FUN_1ff9b5cc`

## Callees

- `1ff9edd2 FUN_1ff9edd2`
- `1ff9dbcc FUN_1ff9dbcc`

## Referenced data

- `1ff9c5e4 undefined4`

## Decompiled body

```c
void FUN_1ff9c5b8(void)

{
  undefined4 *puVar1;
  int iVar2;
  
  puVar1 = (undefined4 *)FUN_1ff9dbcc();
  *puVar1 = DAT_1ff9c5e4;
  iVar2 = FUN_1ff9edd2(puVar1 + 0x10);
  iVar2 = FUN_1ff9edd2(iVar2 + 4);
  iVar2 = FUN_1ff9edd2(iVar2 + 4);
  iVar2 = FUN_1ff9edd2(iVar2 + 4);
  *(undefined1 *)(iVar2 + -0x33) = 1;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
