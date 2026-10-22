# `FUN_0804dfca`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0804dfca` |
| Size | `0x16` bytes |
| Kind | leaf |
| Source | [`0804dfca_FUN_0804dfca.c`](../../../src/Process9/c/0804dfca_FUN_0804dfca.c) |

## Signature

```c
int FUN_0804dfca(int *param_1);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
int FUN_0804dfca(int *param_1)

{
  param_1 = (int *)*param_1;
  if ((*param_1 == 2) && (param_1[2] == 0xc)) {
    return param_1[1];
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
