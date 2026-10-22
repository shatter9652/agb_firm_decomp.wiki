# `FUN_1ff9fbf8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9fbf8` |
| Size | `0x10` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9fbf8_FUN_1ff9fbf8.c`](../../../src/agb_arm11_boot/c/1ff9fbf8_FUN_1ff9fbf8.c) |

## Signature

```c
void FUN_1ff9fbf8(void);
```

## Callers

- `1ff9b5cc FUN_1ff9b5cc`

## Callees

- `1ff9dbcc FUN_1ff9dbcc`

## Referenced data

- `1ff9fc08 undefined4`

## Decompiled body

```c
void FUN_1ff9fbf8(void)

{
  undefined4 *puVar1;
  
  puVar1 = (undefined4 *)FUN_1ff9dbcc();
  *puVar1 = DAT_1ff9fc08;
  *(undefined1 *)((int)puVar1 + 0x19) = 5;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
