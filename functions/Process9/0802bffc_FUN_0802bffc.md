# `FUN_0802bffc`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802bffc` |
| Size | `0x1a` bytes |
| Kind | wrapper (single call) |
| Source | [`0802bffc_FUN_0802bffc.c`](../../../src/Process9/c/0802bffc_FUN_0802bffc.c) |

## Signature

```c
undefined4 FUN_0802bffc(int param_1,int param_2);
```

## Callers

- `0802b7a8 FUN_0802b7a8`

## Callees

- `08035e4c FUN_08035e4c`

## Decompiled body

```c
undefined4 FUN_0802bffc(int param_1,int param_2)

{
  undefined4 uVar1;
  
  if ((*(int *)(param_1 + 0x2c) == 8) && (*(int *)(param_2 + 8) == *(int *)(param_1 + 0x30))) {
    return 0;
  }
  uVar1 = FUN_08035e4c();
  return uVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
