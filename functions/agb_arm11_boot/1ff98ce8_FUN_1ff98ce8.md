# `FUN_1ff98ce8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff98ce8` |
| Size | `0x2a` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff98ce8_FUN_1ff98ce8.c`](../../../src/agb_arm11_boot/c/1ff98ce8_FUN_1ff98ce8.c) |

## Signature

```c
void FUN_1ff98ce8(int param_1,undefined4 param_2,uint param_3);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `1ff99b30 FUN_1ff99b30`

## Referenced data

- `1ff98d14 undefined4`

## Decompiled body

```c
void FUN_1ff98ce8(int param_1,undefined4 param_2,uint param_3)

{
  int iVar1;
  
  iVar1 = FUN_1ff99b30(DAT_1ff98d14);
  if (-1 < iVar1) {
    param_1 = (param_3 >> 5) * 4 + param_1;
    *(uint *)(param_1 + 0x84) = *(uint *)(param_1 + 0x84) & ~(1 << (param_3 & 0x1f));
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
