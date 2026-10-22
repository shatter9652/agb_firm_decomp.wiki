# `FUN_1ffa03ae`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa03ae` |
| Size | `0x1e` bytes |
| Kind | leaf |
| Source | [`1ffa03ae_FUN_1ffa03ae.c`](../../../src/agb_arm11_boot/c/1ffa03ae_FUN_1ffa03ae.c) |

## Signature

```c
void FUN_1ffa03ae(int param_1,int param_2);
```

## Callers

- `1ff9f41e FUN_1ff9f41e`
- `1ff9d768 FUN_1ff9d768`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ffa03ae(int param_1,int param_2)

{
  int iVar1;
  int iVar2;
  
  iVar2 = param_1 + 0x10;
  do {
    iVar1 = iVar2;
    if (iVar1 == 0) {
      return;
    }
    iVar2 = *(int *)(iVar1 + 4);
  } while (iVar2 != param_2);
  *(undefined4 *)(iVar1 + 4) = *(undefined4 *)(iVar2 + 4);
  *(undefined4 *)(iVar2 + 4) = 0;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
