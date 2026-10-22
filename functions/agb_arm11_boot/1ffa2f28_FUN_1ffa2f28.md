# `FUN_1ffa2f28`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa2f28` |
| Size | `0x5e` bytes |
| Kind | regular |
| Source | [`1ffa2f28_FUN_1ffa2f28.c`](../../../src/agb_arm11_boot/c/1ffa2f28_FUN_1ffa2f28.c) |

## Signature

```c
void FUN_1ffa2f28(int param_1,int param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `1ff9f55c FUN_1ff9f55c`
- `1ffa3000 FUN_1ffa3000`
- `1ff9f32c FUN_1ff9f32c`
- `1ff9f2dc FUN_1ff9f2dc`
- `1ff9f380 FUN_1ff9f380`

## Referenced data

- `1ffa2f88 undefined4`

## Decompiled body

```c
void FUN_1ffa2f28(int param_1,int param_2,undefined4 param_3,undefined4 param_4)

{
  int iVar1;
  undefined4 *puVar2;
  bool bVar3;
  undefined8 uVar4;
  int local_20;
  int local_1c;
  undefined4 uStack_18;
  
  local_20 = param_2;
  local_1c = param_3;
  uStack_18 = param_4;
  uVar4 = FUN_1ff9f2dc();
  local_1c = (int)((ulonglong)uVar4 >> 0x20);
  do {
    local_20 = param_1 + 0x20;
    FUN_1ff9f55c(param_1 + 0x20);
    puVar2 = *(undefined4 **)(param_1 + 0x14);
    if (puVar2 == (undefined4 *)0x0) {
LAB_1ffa2f5a:
      FUN_1ff9f380(&local_20);
      FUN_1ffa3000(DAT_1ffa2f88,0x1d,0);
      return;
    }
    iVar1 = puVar2[3];
    bVar3 = (uint)uVar4 < (uint)puVar2[2];
    if ((int)((local_1c - iVar1) - (uint)bVar3) < 0 !=
        (SBORROW4(local_1c,iVar1) != SBORROW4(local_1c - iVar1,(uint)bVar3))) {
      FUN_1ff9f32c(param_1);
      goto LAB_1ffa2f5a;
    }
    iVar1 = *(int *)(param_1 + 0x14);
    *(undefined4 *)(param_1 + 0x14) = *(undefined4 *)(iVar1 + 4);
    *(undefined4 *)(iVar1 + 4) = 0;
    FUN_1ff9f380(&local_20);
    (**(code **)*puVar2)(puVar2);
  } while( true );
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
