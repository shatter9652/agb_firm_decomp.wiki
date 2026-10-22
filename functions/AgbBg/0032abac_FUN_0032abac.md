# `FUN_0032abac`

| | |
|---|---|
| Module | [`AgbBg`](../../processes/AgbBg.md) |
| Address | `0032abac` |
| Size | `0x16` bytes |
| Kind | leaf |
| Source | [`0032abac_FUN_0032abac.c`](../../../src/AgbBg/c/0032abac_FUN_0032abac.c) |

## Signature

```c
void FUN_0032abac(int param_1);
```

## Callers

- `0032990c FUN_0032990c`

## Callees

_Leaf: no resolved direct calls._

## Referenced data

- `0032abc4 undefined4`

## Decompiled body

```c
void FUN_0032abac(int param_1)

{
  byte *pbVar1;
  
  pbVar1 = (byte *)(param_1 * 0x24 + DAT_0032abc4 + 0x240);
  *pbVar1 = *pbVar1 | 2;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
