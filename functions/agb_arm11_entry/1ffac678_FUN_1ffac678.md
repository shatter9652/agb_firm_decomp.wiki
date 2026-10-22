# `FUN_1ffac678`

| | |
|---|---|
| Module | [`agb_arm11_entry`](../../processes/agb_arm11_entry.md) |
| Address | `1ffac678` |
| Size | `0x44` bytes |
| Kind | leaf |
| Source | [`1ffac678_FUN_1ffac678.c`](../../../src/agb_arm11_entry/c/1ffac678_FUN_1ffac678.c) |

## Signature

```c
void FUN_1ffac678(int param_1,uint param_2,int param_3,uint param_4,int param_5);
```

## Callers

- `1ffac264 FUN_1ffac264`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ffac678(int param_1,uint param_2,int param_3,uint param_4,int param_5)

{
  uint uVar1;
  uint *puVar2;
  
  puVar2 = (uint *)(param_1 + (param_2 >> 0x14) * 4);
  do {
    if (param_3 - 1U <= param_2) {
      return;
    }
    param_2 = param_2 + 0x100000;
    uVar1 = param_4 & 0xfffffc00;
    param_4 = param_4 + 0x400;
    *puVar2 = uVar1 | param_5 << 5 | 1;
    puVar2 = puVar2 + 1;
  } while (param_2 != 0);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
