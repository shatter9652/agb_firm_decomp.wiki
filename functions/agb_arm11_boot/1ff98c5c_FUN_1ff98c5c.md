# `FUN_1ff98c5c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff98c5c` |
| Size | `0x48` bytes |
| Kind | regular |
| Source | [`1ff98c5c_FUN_1ff98c5c.c`](../../../src/agb_arm11_boot/c/1ff98c5c_FUN_1ff98c5c.c) |

## Signature

```c
void FUN_1ff98c5c(int param_1);
```

## Callers

- `1ff96fb0 FUN_1ff96fb0`

## Callees

- `1ff9cc40 FUN_1ff9cc40`
- `1ff9dbb8 FUN_1ff9dbb8`
- `1ff9e73c FUN_1ff9e73c`
- `1ff99d2c FUN_1ff99d2c`
- `1ff9f4f0 FUN_1ff9f4f0`
- `1ff9a1a0 FUN_1ff9a1a0`

## Referenced data

- `1ff98ca4 undefined4`

## Decompiled body

```c
void FUN_1ff98c5c(int param_1)

{
  byte bVar1;
  byte *pbVar2;
  
  if (*(char *)(param_1 + 0x36) != '\0') {
    FUN_1ff9e73c();
    FUN_1ff9cc40(param_1);
    FUN_1ff9f4f0();
  }
  if ((*(byte *)(*(int *)(param_1 + 0x8c) + -0xb8) & 1) != 0) {
    FUN_1ff99d2c(param_1);
  }
  pbVar2 = (byte *)(*(int *)(param_1 + 0x8c) + -0xb8);
  bVar1 = *pbVar2;
  FUN_1ff9a1a0(pbVar2,0);
  if ((int)((uint)bVar1 << 0x1e) < 0) {
    FUN_1ff9dbb8(*(undefined4 *)(DAT_1ff98ca4 + 8));
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
