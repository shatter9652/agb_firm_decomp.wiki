# `FUN_0800abac`

| | |
|---|---|
| Module | [`agb_arm9_stub`](../../processes/agb_arm9_stub.md) |
| Address | `0800abac` |
| Size | `0x8` bytes |
| Kind | leaf |
| Source | [`0800abac_FUN_0800abac.c`](../../../src/agb_arm9_stub/c/0800abac_FUN_0800abac.c) |

## Signature

```c
void FUN_0800abac(int *param_1,int param_2);
```

## Callers

- `0800a278 FUN_0800a278`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_0800abac(int *param_1,int param_2)

{
  *param_1 = *(int *)(param_2 + 4) + 4;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
