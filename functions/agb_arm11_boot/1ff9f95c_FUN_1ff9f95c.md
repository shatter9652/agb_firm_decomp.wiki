# `FUN_1ff9f95c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9f95c` |
| Size | `0x17c` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9f95c_FUN_1ff9f95c.c`](../../../src/agb_arm11_boot/c/1ff9f95c_FUN_1ff9f95c.c) |

## Signature

```c
undefined8 FUN_1ff9f95c(uint param_1,uint param_2);
```

## Callers

- `1ffa3ea2 FUN_1ffa3ea2`
- `1ffa1fb2 FUN_1ffa1fb2`
- `1ffa22ca FUN_1ffa22ca`
- `1ff9a434 FUN_1ff9a434`
- `1ff9b2bc FUN_1ff9b2bc`
- `1ffa4194 FUN_1ffa4194`
- `1ff9c39e FUN_1ff9c39e`
- `1ff9d43a FUN_1ff9d43a`

## Callees

- `1ffa1bdc FUN_1ffa1bdc`

## Decompiled body

```c
undefined8 FUN_1ff9f95c(uint param_1,uint param_2)

{
  undefined4 uVar1;
  int iVar2;
  uint uVar3;
  uint uVar4;
  uint uVar5;
  bool bVar6;
  bool bVar7;
  bool bVar8;
  bool bVar9;
  
  if ((int)(param_1 | param_2) < 0) {
    uVar3 = param_2 & 0x80000000;
    if ((int)uVar3 < 0) {
      param_2 = -param_2;
    }
    uVar5 = uVar3 ^ (int)param_1 >> 0x20;
    if (SUB41(param_1 >> 0x1f,0)) {
      param_1 = -param_1;
    }
    if (param_1 >> 4 < param_2) goto LAB_1ff9fa7c;
    uVar4 = param_2;
    if (param_1 >> 8 < param_2) goto LAB_1ff9fa4c;
LAB_1ff9fa0c:
    param_2 = uVar4 << 6;
    uVar3 = 0xfc000000;
    if (param_1 >> 8 < param_2) goto LAB_1ff9fa4c;
    param_2 = uVar4 << 0xc;
    uVar3 = 0xfff00000;
    if (param_1 >> 8 < param_2) goto LAB_1ff9fa4c;
    param_2 = uVar4 << 0x12;
    uVar3 = 0xffffc000;
    if (param_2 <= param_1 >> 8) {
      param_2 = uVar4 << 0x18;
      uVar3 = 0xffffff00;
    }
    bVar6 = false;
    if (param_2 == 0) {
      if ((int)uVar5 >> 0x1f < 0) {
        param_1 = -param_1;
      }
      uVar1 = FUN_1ffa1bdc(0,0,uVar3,0);
      return CONCAT44(param_1,uVar1);
    }
    do {
      if (bVar6) {
        param_2 = param_2 >> 6;
      }
LAB_1ff9fa4c:
      bVar6 = param_2 <= param_1 >> 7;
      if (bVar6) {
        param_1 = param_1 + param_2 * -0x80;
      }
      bVar7 = param_2 <= param_1 >> 6;
      if (bVar7) {
        param_1 = param_1 + param_2 * -0x40;
      }
      bVar8 = param_2 <= param_1 >> 5;
      if (bVar8) {
        param_1 = param_1 + param_2 * -0x20;
      }
      bVar9 = param_2 <= param_1 >> 4;
      if (bVar9) {
        param_1 = param_1 + param_2 * -0x10;
      }
      uVar3 = (((uVar3 * 2 + (uint)bVar6) * 2 + (uint)bVar7) * 2 + (uint)bVar8) * 2 + (uint)bVar9;
LAB_1ff9fa7c:
      bVar6 = param_2 <= param_1 >> 3;
      if (bVar6) {
        param_1 = param_1 + param_2 * -8;
      }
      uVar4 = uVar3 * 2 + (uint)bVar6;
      bVar7 = param_2 <= param_1 >> 2;
      if (bVar7) {
        param_1 = param_1 + param_2 * -4;
      }
      uVar3 = uVar4 * 2 + (uint)bVar7;
      bVar6 = true;
    } while (CARRY4(uVar4,uVar4) || CARRY4(uVar4 * 2,(uint)bVar7));
    bVar6 = param_2 <= param_1 >> 1;
    if (bVar6) {
      param_1 = param_1 + param_2 * -2;
    }
    uVar4 = param_1 - param_2;
    if (param_2 > param_1) {
      uVar4 = param_1;
    }
    iVar2 = (uVar3 * 2 + (uint)bVar6) * 2 + (uint)(param_2 <= param_1);
    if ((int)uVar5 >> 0x1f < 0) {
      iVar2 = -iVar2;
    }
    if ((bool)((byte)(uVar5 >> 0x1e) & 1)) {
      uVar4 = -uVar4;
    }
    return CONCAT44(uVar4,iVar2);
  }
  iVar2 = 0;
  if (param_2 <= param_1 >> 1) {
    if (param_2 <= param_1 >> 4) {
      if (param_2 <= param_1 >> 8) {
        uVar5 = 0;
        uVar4 = param_2;
        goto LAB_1ff9fa0c;
      }
      bVar6 = param_2 <= param_1 >> 7;
      if (bVar6) {
        param_1 = param_1 + param_2 * -0x80;
      }
      bVar7 = param_2 <= param_1 >> 6;
      if (bVar7) {
        param_1 = param_1 + param_2 * -0x40;
      }
      bVar8 = param_2 <= param_1 >> 5;
      if (bVar8) {
        param_1 = param_1 + param_2 * -0x20;
      }
      bVar9 = param_2 <= param_1 >> 4;
      if (bVar9) {
        param_1 = param_1 + param_2 * -0x10;
      }
      iVar2 = (((uint)bVar6 * 2 + (uint)bVar7) * 2 + (uint)bVar8) * 2 + (uint)bVar9;
    }
    bVar6 = param_2 <= param_1 >> 3;
    if (bVar6) {
      param_1 = param_1 + param_2 * -8;
    }
    bVar7 = param_2 <= param_1 >> 2;
    if (bVar7) {
      param_1 = param_1 + param_2 * -4;
    }
    bVar8 = param_2 <= param_1 >> 1;
    if (bVar8) {
      param_1 = param_1 + param_2 * -2;
    }
    iVar2 = ((iVar2 * 2 + (uint)bVar6) * 2 + (uint)bVar7) * 2 + (uint)bVar8;
  }
  uVar3 = param_1 - param_2;
  if (param_2 > param_1) {
    uVar3 = param_1;
  }
  return CONCAT44(uVar3,iVar2 * 2 + (uint)(param_2 <= param_1));
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
