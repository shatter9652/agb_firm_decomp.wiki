# `FUN_1ff9f8d0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9f8d0` |
| Size | `0x8a` bytes |
| Kind | regular |
| Source | [`1ff9f8d0_FUN_1ff9f8d0.c`](../../../src/agb_arm11_boot/c/1ff9f8d0_FUN_1ff9f8d0.c) |

## Signature

```c
void FUN_1ff9f8d0(int param_1,undefined4 param_2,int param_3);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `1ffa2798 FUN_1ffa2798`
- `1ffa2860 FUN_1ffa2860`
- `1ff9f76c FUN_1ff9f76c`
- `1ff9f664 FUN_1ff9f664`

## Decompiled body

```c
void FUN_1ff9f8d0(int param_1,undefined4 param_2,int param_3)

{
  int iVar1;
  undefined4 uVar2;
  undefined4 uVar3;
  undefined4 uVar4;
  undefined4 uVar5;
  char *pcVar6;
  char *pcVar7;
  
  iVar1 = FUN_1ff9f76c((int)*(char *)(param_1 + 0x1e));
  if (param_3 == 0) {
    pcVar7 = (char *)(param_1 + 0x48);
    pcVar6 = (char *)(param_1 + 0x4c);
  }
  else {
    pcVar7 = (char *)(param_1 + 0x40);
    pcVar6 = (char *)(param_1 + 0x44);
  }
  uVar2 = FUN_1ff9f664((int)*pcVar6);
  uVar3 = FUN_1ffa2798((int)pcVar6[1]);
  uVar4 = FUN_1ff9f664((int)*pcVar7);
  uVar5 = FUN_1ffa2798((int)pcVar7[1]);
  FUN_1ffa2860(param_2,*(undefined1 *)(iVar1 + 0x22),0,2,uVar5,uVar4,*(char *)(iVar1 + 0x1c) == '\0'
               ,0,2,uVar3,uVar2,*(char *)(iVar1 + 0x1d) == '\0');
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
