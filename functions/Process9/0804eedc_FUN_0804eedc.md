# `FUN_0804eedc`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0804eedc` |
| Size | `0x22` bytes |
| Kind | leaf |
| Source | [`0804eedc_FUN_0804eedc.c`](../../../src/Process9/c/0804eedc_FUN_0804eedc.c) |

## Signature

```c
void FUN_0804eedc(int param_1,undefined4 param_2,undefined4 param_3);
```

## Callers

- `08042ef8 FUN_08042ef8`
- `08035eac FUN_08035eac`
- `08042fa4 FUN_08042fa4`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_0804eedc(int param_1,undefined4 param_2,undefined4 param_3)

{
  undefined4 *puVar1;
  
  puVar1 = (undefined4 *)(((*(int *)(param_1 + 0x40) + *(int *)(param_1 + 0x44)) % 8) * 8 + param_1)
  ;
  *puVar1 = param_2;
  puVar1[1] = param_3;
  *(int *)(param_1 + 0x44) = *(int *)(param_1 + 0x44) + 1;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
