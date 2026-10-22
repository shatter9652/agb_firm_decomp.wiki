# `FUN_1ff9f32c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9f32c` |
| Size | `0x4e` bytes |
| Kind | regular |
| Source | [`1ff9f32c_FUN_1ff9f32c.c`](../../../src/agb_arm11_boot/c/1ff9f32c_FUN_1ff9f32c.c) |

## Signature

```c
void FUN_1ff9f32c(int param_1);
```

## Callers

- `1ffa2f28 FUN_1ffa2f28`
- `1ff9f41e FUN_1ff9f41e`
- `1ff9d768 FUN_1ff9d768`

## Callees

- `1ffa0fc0 FUN_1ffa0fc0`
- `1ffa5750 FUN_1ffa5750`
- `1ff9f2dc FUN_1ff9f2dc`

## Referenced data

- `1ff9f37c undefined4`

## Decompiled body

```c
void FUN_1ff9f32c(int param_1)

{
  int iVar1;
  uint uVar2;
  uint uVar3;
  int iVar4;
  undefined4 uVar5;
  undefined8 uVar6;
  
  FUN_1ffa0fc0();
  iVar1 = *(int *)(param_1 + 0x14);
  if (iVar1 != 0) {
    iVar4 = *(int *)(iVar1 + 0xc);
    uVar2 = *(uint *)(iVar1 + 8);
    uVar6 = FUN_1ff9f2dc(param_1);
    uVar3 = uVar2 - (uint)uVar6;
    iVar1 = (iVar4 - (int)((ulonglong)uVar6 >> 0x20)) - (uint)(uVar2 < (uint)uVar6);
    uVar5 = 1;
    if ((int)((iVar1 + -1) - (uint)(uVar3 < 0xfffffffe)) < 0 ==
        (SBORROW4(iVar1,1) != SBORROW4(iVar1 + -1,(uint)(uVar3 < 0xfffffffe)))) {
      uVar5 = 0xffffffff;
    }
    else if ((int)(-(uint)(2 < uVar3) - iVar1) < 0 !=
             (SBORROW4(0,iVar1) != SBORROW4(-iVar1,(uint)(2 < uVar3)))) {
      uVar5 = FUN_1ffa5750(uVar3,iVar1,2,0);
    }
    iVar1 = DAT_1ff9f37c;
    *(undefined4 *)(DAT_1ff9f37c + 4) = uVar5;
    *(undefined4 *)(iVar1 + 8) = 5;
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
