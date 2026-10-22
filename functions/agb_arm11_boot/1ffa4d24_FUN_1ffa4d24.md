# `FUN_1ffa4d24`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa4d24` |
| Size | `0x94` bytes |
| Kind | leaf |
| Source | [`1ffa4d24_FUN_1ffa4d24.c`](../../../src/agb_arm11_boot/c/1ffa4d24_FUN_1ffa4d24.c) |

## Signature

```c
void FUN_1ffa4d24(int param_1);
```

## Callers

- `1ff96db0 FUN_1ff96db0`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ffa4d24(int param_1)

{
  bool bVar1;
  undefined1 *puVar2;
  ushort uVar3;
  undefined1 *puVar4;
  ushort *puVar5;
  byte *pbVar6;
  byte bVar7;
  int iVar8;
  int iVar9;
  
  if (param_1 != 0) {
    puVar4 = (undefined1 *)(param_1 + *(int *)(param_1 + -4));
    puVar5 = (ushort *)(param_1 - (*(uint *)(param_1 + -8) >> 0x18));
    param_1 = param_1 - (*(uint *)(param_1 + -8) & 0xffffff);
    while (param_1 < (int)puVar5) {
      puVar5 = (ushort *)((int)puVar5 + -1);
      bVar7 = *(byte *)puVar5;
      iVar8 = 8;
      while (0 < iVar8) {
        if ((bVar7 & 0x80) == 0) {
          puVar5 = (ushort *)((int)puVar5 + -1);
          puVar4 = puVar4 + -1;
          *puVar4 = *(undefined1 *)puVar5;
        }
        else {
          pbVar6 = (byte *)((int)puVar5 + -1);
          puVar5 = puVar5 + -1;
          uVar3 = *puVar5;
          iVar9 = *pbVar6 + 0x20;
          do {
            puVar2 = puVar4 + (uVar3 & 0xffff0fff) + 2;
            puVar4 = puVar4 + -1;
            *puVar4 = *puVar2;
            bVar1 = 0xf < iVar9;
            iVar9 = iVar9 + -0x10;
          } while (bVar1);
        }
        bVar7 = bVar7 << 1;
        iVar8 = iVar8 + -1;
        if ((int)puVar5 <= param_1) {
          return;
        }
      }
    }
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
