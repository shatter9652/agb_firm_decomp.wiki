# `FUN_0800aacc`

| | |
|---|---|
| Module | [`agb_arm9_stub`](../../processes/agb_arm9_stub.md) |
| Address | `0800aacc` |
| Size | `0x5a` bytes |
| Kind | regular |
| Source | [`0800aacc_FUN_0800aacc.c`](../../../src/agb_arm9_stub/c/0800aacc_FUN_0800aacc.c) |

## Signature

```c
void FUN_0800aacc(int param_1,int param_2);
```

## Callers

- `08008bf0 FUN_08008bf0`
- `08009e28 FUN_08009e28`

## Callees

- `0800d294 FUN_0800d294`
- `0800c9b0 FUN_0800c9b0`
- `0800d2a8 FUN_0800d2a8`

## Referenced data

- `0800ab28 undefined4`
- `0800ab2c undefined4`

## Decompiled body

```c
void FUN_0800aacc(int param_1,int param_2)

{
  undefined4 *puVar1;
  undefined4 uVar2;
  undefined4 uVar3;
  int iVar4;
  undefined4 extraout_r1;
  undefined4 extraout_r1_00;
  int *piVar5;
  
  uVar2 = DAT_0800ab2c;
  puVar1 = DAT_0800ab28;
  piVar5 = (int *)(param_1 + 0x10);
  if (param_2 == 0) {
    while( true ) {
      uVar3 = FUN_0800d294();
      if (*piVar5 < 1) break;
      FUN_0800d2a8(uVar3);
      FUN_0800c9b0(*puVar1,extraout_r1_00,uVar2,0);
    }
    iVar4 = *piVar5 + -1;
  }
  else {
    while( true ) {
      uVar3 = FUN_0800d294();
      if (-1 < *piVar5) break;
      FUN_0800d2a8(uVar3);
      FUN_0800c9b0(*puVar1,extraout_r1,uVar2,0);
    }
    iVar4 = *piVar5 + 1;
  }
  *piVar5 = iVar4;
  FUN_0800d2a8(uVar3);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
