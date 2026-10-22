# `FUN_1ffa2a68`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa2a68` |
| Size | `0x82` bytes |
| Kind | regular |
| Source | [`1ffa2a68_FUN_1ffa2a68.c`](../../../src/agb_arm11_boot/c/1ffa2a68_FUN_1ffa2a68.c) |

## Signature

```c
undefined8 FUN_1ffa2a68(undefined4 param_1,int param_2,undefined4 *param_3,int param_4);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `1ff9c1fc FUN_1ff9c1fc`
- `1ff9f55c FUN_1ff9f55c`
- `1ff9f2d0 FUN_1ff9f2d0`
- `1ffa438c FUN_1ffa438c`
- `1ff9f5c4 FUN_1ff9f5c4`
- `1ff9f3bc FUN_1ff9f3bc`
- `1ff9efb6 FUN_1ff9efb6`

## Referenced data

- `1ffa2aec undefined4`
- `1ffa2af0 undefined4`

## Decompiled body

```c
undefined8 FUN_1ffa2a68(undefined4 param_1,int param_2,undefined4 *param_3,int param_4)

{
  int iVar1;
  int iVar2;
  undefined4 uVar3;
  undefined4 uStack_18;
  int local_14;
  undefined4 *local_10;
  int local_c;
  
  uStack_18 = param_1;
  local_14 = param_2;
  local_10 = param_3;
  local_c = param_4;
  FUN_1ffa438c(&uStack_18);
  FUN_1ff9f55c(DAT_1ffa2aec);
  local_10 = (undefined4 *)0x0;
  local_c = local_14 + 4;
  iVar1 = FUN_1ff9f2d0();
  local_10 = *(undefined4 **)(local_14 + 4);
  do {
    iVar2 = FUN_1ff9efb6(&local_10,&local_c);
    if (iVar2 == 0) {
      FUN_1ff9f5c4(DAT_1ffa2aec);
      FUN_1ff9f3bc(&uStack_18);
      return CONCAT44(local_14,uStack_18);
    }
    iVar2 = local_10[2];
    if (((*(byte *)(iVar2 + 0x34) & 0xf) != 2) && (*(int *)(iVar2 + 0x70) == iVar1)) {
      if (*(int *)(iVar2 + 0x80) == 0) {
        if ((*(int *)(iVar2 + 0x6c) == 0x40) &&
           (*(int *)(iVar2 + 0x70) != *(int *)(DAT_1ffa2af0 + 8))) {
          uVar3 = 0x3e;
          goto LAB_1ffa2ac6;
        }
      }
      else if ((*(uint *)(*(int *)(iVar2 + 0x80) + 0x68) >> 7 & 1) == 0) {
        uVar3 = 0x3f;
LAB_1ffa2ac6:
        FUN_1ff9c1fc(iVar2,uVar3);
      }
    }
    local_10 = (undefined4 *)*local_10;
  } while( true );
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
