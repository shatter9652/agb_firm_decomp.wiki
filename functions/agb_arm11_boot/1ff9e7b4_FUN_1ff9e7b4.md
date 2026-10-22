# `FUN_1ff9e7b4`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9e7b4` |
| Size | `0x30` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9e7b4_FUN_1ff9e7b4.c`](../../../src/agb_arm11_boot/c/1ff9e7b4_FUN_1ff9e7b4.c) |

## Signature

```c
void FUN_1ff9e7b4(int param_1);
```

## Callers

- `1ff9f248 FUN_1ff9f248`
- `1ff9f1ac FUN_1ff9f1ac`
- `1ff9da50 FUN_1ff9da50`

## Callees

- `1ff9e77c FUN_1ff9e77c`

## Referenced data

- `1ff9e7e4 undefined4`

## Decompiled body

```c
void FUN_1ff9e7b4(int param_1)

{
  int iVar1;
  
  if (*(int *)(param_1 + 0x5c) == 0) {
    iVar1 = 0x3f;
  }
  else {
    iVar1 = *(int *)(*(int *)(param_1 + 0x5c) + 0x10);
  }
  if (*(int *)(param_1 + 0x3c) <= iVar1) {
    iVar1 = *(int *)(param_1 + 0x3c);
  }
  if (*(int *)(param_1 + 0x6c) != iVar1) {
    *(int *)(param_1 + 0x6c) = iVar1;
    FUN_1ff9e77c(*(undefined4 *)(DAT_1ff9e7e4 + 8),param_1);
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
