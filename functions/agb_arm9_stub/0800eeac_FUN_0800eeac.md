# `FUN_0800eeac`

| | |
|---|---|
| Module | [`agb_arm9_stub`](../../processes/agb_arm9_stub.md) |
| Address | `0800eeac` |
| Size | `0x28` bytes |
| Kind | wrapper (single call) |
| Source | [`0800eeac_FUN_0800eeac.c`](../../../src/agb_arm9_stub/c/0800eeac_FUN_0800eeac.c) |

## Signature

```c
void FUN_0800eeac(int param_1,byte param_2,char param_3);
```

## Callers

- `0800f7f6 FUN_0800f7f6`

## Callees

- `0800c118 FUN_0800c118`

## Decompiled body

```c
void FUN_0800eeac(int param_1,byte param_2,char param_3)

{
  int iVar1;
  
  iVar1 = FUN_0800c118(param_1,2);
  if (iVar1 == 0) {
    **(byte **)(param_1 + 0xc) = param_2 | 0x25;
    *(char *)(*(int *)(param_1 + 0xc) + 1) = param_3 << 3;
    *(int *)(param_1 + 0xc) = *(int *)(param_1 + 0xc) + 2;
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
