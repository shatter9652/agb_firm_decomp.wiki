# `FUN_1ff9ea60`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9ea60` |
| Size | `0x16` bytes |
| Kind | leaf |
| Source | [`1ff9ea60_FUN_1ff9ea60.c`](../../../src/agb_arm11_boot/c/1ff9ea60_FUN_1ff9ea60.c) |

## Signature

```c
void FUN_1ff9ea60(uint param_1,int param_2,undefined4 param_3,uint param_4);
```

## Callers

- `1ffa1454 FUN_1ffa1454`
- `1ff9dd28 FUN_1ff9dd28`
- `1ff9fe7c FUN_1ff9fe7c`
- `1ff9ded6 FUN_1ff9ded6`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ff9ea60(uint param_1,int param_2,undefined4 param_3,uint param_4)

{
  uint uVar1;
  undefined4 *puVar2;
  
  puVar2 = (undefined4 *)(((param_1 & 0xfffff) >> 0xc) * 4 + param_2);
  for (uVar1 = 0; uVar1 < param_4; uVar1 = uVar1 + 1) {
    *puVar2 = param_3;
    puVar2 = puVar2 + 1;
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
