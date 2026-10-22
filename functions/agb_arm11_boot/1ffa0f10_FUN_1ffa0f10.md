# `FUN_1ffa0f10`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa0f10` |
| Size | `0x34` bytes |
| Kind | leaf |
| Source | [`1ffa0f10_FUN_1ffa0f10.c`](../../../src/agb_arm11_boot/c/1ffa0f10_FUN_1ffa0f10.c) |

## Signature

```c
void FUN_1ffa0f10(int param_1,int param_2);
```

## Callers

- `1ff9d768 FUN_1ff9d768`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ffa0f10(int param_1,int param_2)

{
  int iVar1;
  int iVar2;
  int iVar3;
  int iVar4;
  bool bVar5;
  
  iVar1 = *(int *)(param_2 + 0xc);
  iVar4 = param_1 + 0x10;
  do {
    iVar3 = iVar4;
    iVar4 = *(int *)(iVar3 + 4);
    if (iVar4 == 0) break;
    iVar2 = *(int *)(iVar4 + 0xc);
    bVar5 = *(uint *)(param_2 + 8) < *(uint *)(iVar4 + 8);
  } while ((int)((iVar1 - iVar2) - (uint)bVar5) < 0 ==
           (SBORROW4(iVar1,iVar2) != SBORROW4(iVar1 - iVar2,(uint)bVar5)));
  *(undefined4 *)(param_2 + 4) = *(undefined4 *)(iVar3 + 4);
  *(int *)(iVar3 + 4) = param_2;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
