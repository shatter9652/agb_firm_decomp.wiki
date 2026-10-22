# `FUN_0800eefc`

| | |
|---|---|
| Module | [`agb_arm9_stub`](../../processes/agb_arm9_stub.md) |
| Address | `0800eefc` |
| Size | `0x1c` bytes |
| Kind | wrapper (single call) |
| Source | [`0800eefc_FUN_0800eefc.c`](../../../src/agb_arm9_stub/c/0800eefc_FUN_0800eefc.c) |

## Signature

```c
void FUN_0800eefc(int param_1);
```

## Callers

- `0800f7f6 FUN_0800f7f6`

## Callees

- `0800c118 FUN_0800c118`

## Decompiled body

```c
void FUN_0800eefc(int param_1)

{
  int iVar1;
  
  iVar1 = FUN_0800c118(param_1,1);
  if (iVar1 == 0) {
    **(undefined1 **)(param_1 + 0xc) = 0x12;
    *(int *)(param_1 + 0xc) = *(int *)(param_1 + 0xc) + 1;
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
