# `FUN_0802fcca`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802fcca` |
| Size | `0x1e` bytes |
| Kind | wrapper (single call) |
| Source | [`0802fcca_FUN_0802fcca.c`](../../../src/Process9/c/0802fcca_FUN_0802fcca.c) |

## Signature

```c
uint FUN_0802fcca(undefined1 *param_1,undefined1 *param_2);
```

## Callers

- `0802f96a FUN_0802f96a`
- `0804c718 FUN_0804c718`

## Callees

- `0804b25a FUN_0804b25a`

## Decompiled body

```c
uint FUN_0802fcca(undefined1 *param_1,undefined1 *param_2)

{
  uint uVar1;
  
  uVar1 = FUN_0804b25a(*param_1,*param_2);
  if (param_2[0x2f2] != '\0') {
    uVar1 = uVar1 ^ 1;
  }
  return uVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
