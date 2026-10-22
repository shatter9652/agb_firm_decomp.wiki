# `FUN_1ff9dbcc`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9dbcc` |
| Size | `0x32` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9dbcc_FUN_1ff9dbcc.c`](../../../src/agb_arm11_boot/c/1ff9dbcc_FUN_1ff9dbcc.c) |

## Signature

```c
void FUN_1ff9dbcc(undefined4 *param_1);
```

## Callers

- `1ff9fbf8 FUN_1ff9fbf8`
- `1ff9b5cc FUN_1ff9b5cc`
- `1ff9c5b8 FUN_1ff9c5b8`
- `1ff9fbe4 FUN_1ff9fbe4`
- `1ff9c60c FUN_1ff9c60c`
- `1ff9c5f8 FUN_1ff9c5f8`

## Callees

- `1ff9f8ae FUN_1ff9f8ae`

## Referenced data

- `1ff9dc00 undefined4`

## Decompiled body

```c
void FUN_1ff9dbcc(undefined4 *param_1)

{
  int iVar1;
  
  *param_1 = DAT_1ff9dc00;
  param_1[1] = 0;
  param_1[2] = 0;
  param_1[3] = 0;
  param_1[4] = 0;
  *(undefined2 *)(param_1 + 5) = 0;
  *(undefined2 *)((int)param_1 + 0x16) = 0;
  *(undefined1 *)(param_1 + 6) = 1;
  *(undefined1 *)((int)param_1 + 0x1a) = 0;
  *(undefined1 *)((int)param_1 + 0x1b) = 0;
  *(undefined1 *)(param_1 + 7) = 0;
  *(undefined1 *)((int)param_1 + 0x1d) = 0;
  *(undefined1 *)((int)param_1 + 0x1e) = 0xff;
  *(undefined1 *)((int)param_1 + 0x1f) = 0;
  iVar1 = FUN_1ff9f8ae(param_1 + 8);
  *(undefined4 *)(iVar1 + 0x1c) = 0;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
