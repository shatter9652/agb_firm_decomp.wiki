# `FUN_1ffa18c2`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa18c2` |
| Size | `0x80` bytes |
| Kind | wrapper (single call) |
| Source | [`1ffa18c2_FUN_1ffa18c2.c`](../../../src/agb_arm11_boot/c/1ffa18c2_FUN_1ffa18c2.c) |

## Signature

```c
void FUN_1ffa18c2(int *param_1,int param_2,int param_3);
```

## Callers

- `1ff9f248 FUN_1ff9f248`

## Callees

- `1ffa1bea FUN_1ffa1bea`

## Decompiled body

```c
/* WARNING: Globals starting with '_' overlap smaller symbols at the same address */

void FUN_1ffa18c2(int *param_1,int param_2,int param_3)

{
  int iVar1;
  int iVar2;
  int iVar3;
  
  iVar3 = param_3 + 0x14;
  iVar1 = iVar3;
  if (param_3 == 0) {
    iVar1 = 0;
  }
  if (param_2 == 0) {
    param_2 = 0;
  }
  else {
    param_2 = param_2 + 0x14;
  }
  iVar2 = *param_1;
  if (iVar2 == param_2) {
    iVar1 = iVar3;
    if (param_3 == 0) {
      iVar1 = 0;
    }
    if (iVar2 == 0) {
      if (param_3 != 0) {
        *(int *)(param_3 + 0x18) = iVar3;
LAB_1ffa1934:
        *(int *)(param_3 + 0x14) = iVar3;
        goto LAB_1ffa18fe;
      }
      goto LAB_1ffa193c;
    }
    FUN_1ffa1bea(iVar2,iVar1);
    if (param_3 != 0) goto LAB_1ffa18fe;
  }
  else {
    if (param_2 != 0) {
LAB_1ffa1928:
      FUN_1ffa1bea(param_2,iVar1);
      return;
    }
    iVar1 = iVar3;
    if (param_3 == 0) {
      iVar1 = 0;
    }
    param_2 = iVar2;
    if (iVar2 != 0) goto LAB_1ffa1928;
    if (param_3 != 0) {
      *(int *)(param_3 + 0x18) = iVar3;
      goto LAB_1ffa1934;
    }
LAB_1ffa193c:
    _IRQ = 0;
    *(undefined4 *)(param_3 + 0x14) = 0;
  }
  iVar3 = 0;
LAB_1ffa18fe:
  *param_1 = iVar3;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
