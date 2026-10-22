# `FUN_0804effe`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0804effe` |
| Size | `0x8` bytes |
| Kind | leaf |
| Source | [`0804effe_FUN_0804effe.c`](../../../src/Process9/c/0804effe_FUN_0804effe.c) |

## Signature

```c
void FUN_0804effe(int param_1);
```

## Callers

- `0804f198 FUN_0804f198`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_0804effe(int param_1)

{
                    /* WARNING: Could not recover jumptable at 0x0804f004. Too many branches */
                    /* WARNING: Treating indirect jump as call */
  (**(code **)(**(int **)(param_1 + 4) + 0xc))();
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
