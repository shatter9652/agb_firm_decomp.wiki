# `FUN_1ff9ed62`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9ed62` |
| Size | `0x34` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9ed62_FUN_1ff9ed62.c`](../../../src/agb_arm11_boot/c/1ff9ed62_FUN_1ff9ed62.c) |

## Signature

```c
void FUN_1ff9ed62(int param_1,int param_2,int param_3,int param_4);
```

## Callers

- `1ffa22ca FUN_1ffa22ca`

## Callees

- `1ffa1f30 FUN_1ffa1f30`

## Decompiled body

```c
void FUN_1ff9ed62(int param_1,int param_2,int param_3,int param_4)

{
  undefined4 uVar1;
  
  uVar1 = 0;
  if (param_2 != 0) {
    uVar1 = FUN_1ffa1f30();
  }
  *(undefined4 *)(param_1 + 4) = uVar1;
  if (param_3 == 0) {
    uVar1 = 0;
  }
  else {
    uVar1 = FUN_1ffa1f30(param_3);
  }
  *(undefined4 *)(param_1 + 8) = uVar1;
  if (param_4 == 0) {
    uVar1 = 0;
  }
  else {
    uVar1 = FUN_1ffa1f30(param_4);
  }
  *(undefined4 *)(param_1 + 0xc) = uVar1;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
