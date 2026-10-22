# `FUN_0802ddbc`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802ddbc` |
| Size | `0x46` bytes |
| Kind | leaf |
| Source | [`0802ddbc_FUN_0802ddbc.c`](../../../src/Process9/c/0802ddbc_FUN_0802ddbc.c) |

## Signature

```c
void FUN_0802ddbc(int *param_1,uint param_2);
```

## Callers

- `0802c6e0 FUN_0802c6e0`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_0802ddbc(int *param_1,uint param_2)

{
  int iVar1;
  int iVar2;
  
  if (param_2 < 0x2000) {
    if (*param_1 == 0) {
      iVar2 = (int)(((uint)((int)param_2 >> 0x1f) >> 0x1d) + param_2) >> 3;
      if (iVar2 < 0x200) {
        iVar1 = param_1[3];
      }
      else {
        iVar1 = param_1[4];
        iVar2 = iVar2 + -0x200;
      }
      *(byte *)(iVar1 + iVar2) = *(byte *)(iVar1 + iVar2) | (byte)(1 << (param_2 & 7));
      return;
    }
    *(undefined1 *)(*param_1 + param_2) = 1;
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
