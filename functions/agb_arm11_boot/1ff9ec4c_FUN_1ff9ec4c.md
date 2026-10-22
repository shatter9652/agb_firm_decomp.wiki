# `FUN_1ff9ec4c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9ec4c` |
| Size | `0x60` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9ec4c_FUN_1ff9ec4c.c`](../../../src/agb_arm11_boot/c/1ff9ec4c_FUN_1ff9ec4c.c) |

## Signature

```c
void FUN_1ff9ec4c(undefined4 *param_1,int param_2,int param_3,undefined4 param_4);
```

## Callers

- `1ff9a70c FUN_1ff9a70c`
- `1ffa1ce0 FUN_1ffa1ce0`
- `1ffa0cc8 FUN_1ffa0cc8`

## Callees

- `1ff9c620 FUN_1ff9c620`

## Decompiled body

```c
void FUN_1ff9ec4c(undefined4 *param_1,int param_2,int param_3,undefined4 param_4)

{
  int iVar1;
  int *piVar2;
  int iVar3;
  uint uVar4;
  uint uVar5;
  
  uVar4 = (uint)(param_2 - param_1[1]) >> 0xc;
  param_3 = uVar4 + param_3;
  uVar5 = 0;
  iVar3 = 0;
  for (; (int)uVar4 < param_3; uVar4 = uVar4 + 1) {
    piVar2 = (int *)(param_1[3] + uVar4 * 4);
    iVar1 = *piVar2 + -1;
    *piVar2 = iVar1;
    if (iVar1 == 0) {
      if (iVar3 < 1) {
        iVar3 = 1;
        uVar5 = uVar4;
      }
      else {
        iVar3 = iVar3 + 1;
      }
    }
    else if (0 < iVar3) {
      FUN_1ff9c620(*param_1,param_1[1] + uVar5 * 0x1000,iVar3,param_4);
      iVar3 = 0;
    }
  }
  if (0 < iVar3) {
    FUN_1ff9c620(*param_1,param_1[1] + uVar5 * 0x1000,iVar3,param_4);
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
