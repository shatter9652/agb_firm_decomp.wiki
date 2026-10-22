# `FUN_0802cede`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802cede` |
| Size | `0xa` bytes |
| Kind | wrapper (single call) |
| Source | [`0802cede_FUN_0802cede.c`](../../../src/Process9/c/0802cede_FUN_0802cede.c) |

## Signature

```c
void FUN_0802cede(int param_1);
```

## Callers

- `08037268 FUN_08037268`

## Callees

- `080351cc FUN_080351cc`

## Decompiled body

```c
void FUN_0802cede(int param_1)

{
  FUN_080351cc(param_1 + 0x44);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
