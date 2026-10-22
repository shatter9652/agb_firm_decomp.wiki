# `FUN_1ff9f2dc`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9f2dc` |
| Size | `0x4a` bytes |
| Kind | regular |
| Source | [`1ff9f2dc_FUN_1ff9f2dc.c`](../../../src/agb_arm11_boot/c/1ff9f2dc_FUN_1ff9f2dc.c) |

## Signature

```c
undefined8 FUN_1ff9f2dc(int param_1);
```

## Callers

- `1ffa2f28 FUN_1ffa2f28`
- `1ff9d680 FUN_1ff9d680`
- `1ff9f32c FUN_1ff9f32c`

## Callees

- `1ff9e3b8 FUN_1ff9e3b8`
- `1ff9e730 FUN_1ff9e730`

## Referenced data

- `1ff9f328 undefined4`

## Decompiled body

```c
undefined8 FUN_1ff9f2dc(int param_1)

{
  undefined4 uVar1;
  int iVar2;
  int iVar3;
  int iVar4;
  uint uVar5;
  uint uVar6;
  int iVar7;
  
  uVar1 = FUN_1ff9e730();
  iVar2 = *(int *)(param_1 + 0xc);
  iVar4 = *(int *)(param_1 + 8);
  uVar6 = *(uint *)(DAT_1ff9f328 + 0x24);
  iVar3 = *(int *)(DAT_1ff9f328 + 0x2c);
  iVar7 = *(int *)(param_1 + 8);
  uVar5 = *(uint *)(DAT_1ff9f328 + 0x24);
  FUN_1ff9e3b8(uVar1);
  if (((uVar6 <= uVar5) || (iVar7 != iVar4)) || ((iVar3 != 0 && (iVar7 == iVar2)))) {
    iVar4 = iVar4 + 1;
  }
  uVar5 = ~uVar5;
  return CONCAT44(iVar4 * 2 + (uint)CARRY4(uVar5,uVar5),uVar5 * 2);
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
