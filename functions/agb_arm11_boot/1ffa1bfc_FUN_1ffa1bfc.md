# `FUN_1ffa1bfc`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa1bfc` |
| Size | `0x20` bytes |
| Kind | leaf |
| Source | [`1ffa1bfc_FUN_1ffa1bfc.c`](../../../src/agb_arm11_boot/c/1ffa1bfc_FUN_1ffa1bfc.c) |

## Signature

```c
void FUN_1ffa1bfc(int *param_1,int param_2);
```

## Callers

- `1ffa1944 FUN_1ffa1944`
- `1ffa19ac FUN_1ffa19ac`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ffa1bfc(int *param_1,int param_2)

{
  int iVar1;
  int *piVar2;
  
  iVar1 = *param_1;
  piVar2 = param_1;
  if (iVar1 != 0) {
    piVar2 = (int *)(iVar1 + 0xa0);
  }
  *(undefined4 *)(param_2 + 0xa4) = 0;
  *(int *)(param_2 + 0xa0) = iVar1;
  piVar2[1] = param_2;
  *param_1 = param_2;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
