# `FUN_1ff9dabc`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9dabc` |
| Size | `0x66` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9dabc_FUN_1ff9dabc.c`](../../../src/agb_arm11_boot/c/1ff9dabc_FUN_1ff9dabc.c) |

## Signature

```c
int FUN_1ff9dabc(uint *param_1,int param_2);
```

## Callers

- `1ff9d580 FUN_1ff9d580`
- `1ff9f000 FUN_1ff9f000`

## Callees

- `1ff9e3c0 FUN_1ff9e3c0`

## Decompiled body

```c
int FUN_1ff9dabc(uint *param_1,int param_2)

{
  uint uVar1;
  uint uVar2;
  uint uVar3;
  int iVar4;
  uint uVar5;
  int iVar6;
  
  iVar4 = 0;
  if (((char)param_1[1] == '\0') && (param_2 != 0)) {
    uVar2 = param_1[3];
    uVar5 = *param_1;
    if (param_2 < 1) {
      do {
        iVar6 = (uVar5 - 1 & 0xfff) + 1;
        iVar4 = iVar4 - iVar6;
        if (iVar4 <= param_2) {
          return param_2;
        }
        uVar1 = FUN_1ff9e3c0(uVar2 + iVar4);
        uVar3 = uVar5 - iVar6;
        uVar5 = uVar1;
      } while (uVar3 == uVar1);
    }
    else {
      do {
        iVar6 = 0x1000 - (uVar5 & 0xfff);
        iVar4 = iVar4 + iVar6;
        if (param_2 <= iVar4) {
          return param_2;
        }
        uVar1 = FUN_1ff9e3c0(uVar2 + iVar4);
        uVar3 = uVar5 + iVar6;
        uVar5 = uVar1;
      } while (uVar3 == uVar1);
    }
    return iVar4;
  }
  return param_2;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
