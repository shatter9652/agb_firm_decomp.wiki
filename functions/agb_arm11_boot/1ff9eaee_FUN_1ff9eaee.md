# `FUN_1ff9eaee`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9eaee` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`1ff9eaee_FUN_1ff9eaee.c`](../../../src/agb_arm11_boot/c/1ff9eaee_FUN_1ff9eaee.c) |

## Signature

```c
void FUN_1ff9eaee(int *param_1,uint param_2,undefined4 param_3,uint param_4);
```

## Callers

- `1ffa1564 FUN_1ffa1564`
- `1ff9dd28 FUN_1ff9dd28`
- `1ff9fe7c FUN_1ff9fe7c`
- `1ff9ded6 FUN_1ff9ded6`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ff9eaee(int *param_1,uint param_2,undefined4 param_3,uint param_4)

{
  uint uVar1;
  int iVar2;
  
  param_2 = param_2 >> 0x14;
  for (uVar1 = 0; uVar1 < param_4; uVar1 = uVar1 + 1) {
    iVar2 = param_2 * 4;
    param_2 = param_2 + 1;
    *(undefined4 *)(*param_1 + iVar2) = param_3;
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
