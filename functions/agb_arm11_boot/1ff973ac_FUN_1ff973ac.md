# `FUN_1ff973ac`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff973ac` |
| Size | `0x90` bytes |
| Kind | regular |
| Source | [`1ff973ac_FUN_1ff973ac.c`](../../../src/agb_arm11_boot/c/1ff973ac_FUN_1ff973ac.c) |

## Signature

```c
undefined4 FUN_1ff973ac(int param_1,uint param_2);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `1ff9944c FUN_1ff9944c`
- `1ff9d3ec FUN_1ff9d3ec`
- `1ff9d850 FUN_1ff9d850`

## Referenced data

- `1ff9743c undefined4`
- `1ff97440 undefined4`
- `1ff97444 undefined4`
- `1ff97448 undefined4`
- `1ff9744c undefined4`

## Decompiled body

```c
undefined4 FUN_1ff973ac(int param_1,uint param_2)

{
  int iVar1;
  int iVar2;
  int iVar3;
  undefined4 uVar4;
  
  iVar1 = FUN_1ff9944c(param_2,0,DAT_1ff9743c);
  if (-1 < iVar1) {
    iVar1 = DAT_1ff97440;
    if (param_2 <= -param_1 - 1U) {
      iVar1 = 0;
    }
    if (-1 < iVar1) {
      iVar2 = FUN_1ff9d3ec(param_1,param_2,0,0x20000000);
      iVar1 = DAT_1ff97448;
      iVar3 = DAT_1ff97448;
      if (iVar2 != 0) {
        iVar3 = 0;
      }
      if (iVar3 < 0) {
        iVar2 = FUN_1ff9d3ec(param_1,param_2,0x8000000,0x14000000);
        iVar3 = iVar1;
        if (iVar2 != 0) {
          iVar3 = 0;
        }
        if (iVar3 < 0) {
          iVar3 = FUN_1ff9d3ec(param_1,param_2,0,0x100000);
          if (iVar3 == 0) {
            iVar1 = 0;
          }
          if (iVar1 < 0) {
            return DAT_1ff9744c;
          }
        }
      }
      uVar4 = FUN_1ff9d850(0xb,param_1,param_2 & 0x7fffffff);
      return uVar4;
    }
  }
  return DAT_1ff97444;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
