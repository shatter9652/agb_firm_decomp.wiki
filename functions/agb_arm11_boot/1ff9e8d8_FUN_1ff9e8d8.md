# `FUN_1ff9e8d8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9e8d8` |
| Size | `0x1e` bytes |
| Kind | regular |
| Source | [`1ff9e8d8_FUN_1ff9e8d8.c`](../../../src/agb_arm11_boot/c/1ff9e8d8_FUN_1ff9e8d8.c) |

## Signature

```c
void FUN_1ff9e8d8(undefined4 *param_1);
```

## Callers

- `1ff9d5c8 FUN_1ff9d5c8`
- `1ffa1204 FUN_1ffa1204`
- `1ff9d708 FUN_1ff9d708`
- `1ff9d72c FUN_1ff9d72c`
- `1ff9f380 FUN_1ff9f380`
- `1ffa0690 FUN_1ffa0690`

## Callees

- `1ffa0c7c FUN_1ffa0c7c`
- `1ff9ef8c FUN_1ff9ef8c`

## Referenced data

- `1ff9e8f8 undefined4`

## Decompiled body

```c
void FUN_1ff9e8d8(undefined4 *param_1)

{
  int iVar1;
  
  iVar1 = param_1[1];
  param_1[1] = iVar1 + -1;
  if (iVar1 + -1 == 0) {
    FUN_1ff9ef8c();
    *param_1 = 0;
    FUN_1ffa0c7c(*(undefined4 *)(DAT_1ff9e8f8 + 8));
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
