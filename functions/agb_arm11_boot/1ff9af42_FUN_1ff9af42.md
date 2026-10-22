# `FUN_1ff9af42`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9af42` |
| Size | `0x34` bytes |
| Kind | leaf |
| Source | [`1ff9af42_FUN_1ff9af42.c`](../../../src/agb_arm11_boot/c/1ff9af42_FUN_1ff9af42.c) |

## Signature

```c
void FUN_1ff9af42(int param_1,int param_2);
```

## Callers

- `1ff99ad8 FUN_1ff99ad8`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ff9af42(int param_1,int param_2)

{
  int iVar1;
  uint uVar2;
  uint *puVar3;
  
  uVar2 = (param_1 % 0x10) * 2;
  puVar3 = (uint *)(((int)(((uint)(param_1 >> 0x1f) >> 0x1c) + param_1) >> 4) * 4 + -0x10400);
  if (param_2 == 0) {
    iVar1 = 3;
  }
  else {
    iVar1 = 1;
  }
  *puVar3 = iVar1 << (uVar2 & 0xff) | *puVar3 & ~(3 << (uVar2 & 0xff));
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
