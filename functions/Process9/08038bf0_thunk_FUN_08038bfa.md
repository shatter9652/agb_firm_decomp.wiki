# `thunk_FUN_08038bfa`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `08038bf0` |
| Size | `0x2` bytes |
| Kind | thunk |
| Source | [`08038bf0_thunk_FUN_08038bfa.c`](../../../src/Process9/c/08038bf0_thunk_FUN_08038bfa.c) |

## Signature

```c
void thunk_FUN_08038bfa(undefined1 *param_1,undefined1 *param_2,int param_3);
```

## Callers

- `0802669c FUN_0802669c`
- `08037980 FUN_08037980`
- `0802cd90 FUN_0802cd90`
- `0802b9e8 FUN_0802b9e8`
- `08026718 FUN_08026718`
- `0802b5ec FUN_0802b5ec`
- `0804c30c FUN_0804c30c`
- `0802bec4 FUN_0802bec4`
- `08028280 FUN_08028280`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void thunk_FUN_08038bfa(undefined1 *param_1,undefined1 *param_2,int param_3)

{
  undefined1 uVar1;
  bool bVar2;
  
  while (bVar2 = param_3 != 0, param_3 = param_3 + -1, bVar2) {
    uVar1 = *param_2;
    param_2 = param_2 + 1;
    *param_1 = uVar1;
    param_1 = param_1 + 1;
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
