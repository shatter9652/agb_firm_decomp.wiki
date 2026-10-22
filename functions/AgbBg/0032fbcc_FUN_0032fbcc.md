# `FUN_0032fbcc`

| | |
|---|---|
| Module | [`AgbBg`](../../processes/AgbBg.md) |
| Address | `0032fbcc` |
| Size | `0x6` bytes |
| Kind | leaf |
| Source | [`0032fbcc_FUN_0032fbcc.c`](../../../src/AgbBg/c/0032fbcc_FUN_0032fbcc.c) |

## Signature

```c
void FUN_0032fbcc(undefined2 param_1);
```

## Callers

- `00330f18 FUN_00330f18`

## Callees

_Leaf: no resolved direct calls._

## Referenced data

- `0032fbd4 undefined4`

## Decompiled body

```c
void FUN_0032fbcc(undefined2 param_1)

{
  *(undefined2 *)(DAT_0032fbd4 + 8) = param_1;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
