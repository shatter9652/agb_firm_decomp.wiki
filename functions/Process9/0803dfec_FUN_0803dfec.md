# `FUN_0803dfec`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0803dfec` |
| Size | `0x2a` bytes |
| Kind | wrapper (single call) |
| Source | [`0803dfec_FUN_0803dfec.c`](../../../src/Process9/c/0803dfec_FUN_0803dfec.c) |

## Signature

```c
undefined4 * FUN_0803dfec(undefined4 *param_1);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `0803d956 FUN_0803d956`

## Referenced data

- `0803e018 undefined4`
- `08051ba4 undefined *`

## Decompiled body

```c
undefined4 * FUN_0803dfec(undefined4 *param_1)

{
  *param_1 = DAT_0803e018;
  FUN_0803d956(param_1,0);
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
