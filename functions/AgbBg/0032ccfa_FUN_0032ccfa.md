# `FUN_0032ccfa`

| | |
|---|---|
| Module | [`AgbBg`](../../processes/AgbBg.md) |
| Address | `0032ccfa` |
| Size | `0x16` bytes |
| Kind | wrapper (single call) |
| Source | [`0032ccfa_FUN_0032ccfa.c`](../../../src/AgbBg/c/0032ccfa_FUN_0032ccfa.c) |

## Signature

```c
int * FUN_0032ccfa(int *param_1);
```

## Callers

- `00332c3a FUN_00332c3a`

## Callees

- `0032f638 FUN_0032f638`

## Decompiled body

```c
int * FUN_0032ccfa(int *param_1)

{
  if (*param_1 != 0) {
    FUN_0032f638();
    *param_1 = 0;
  }
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
