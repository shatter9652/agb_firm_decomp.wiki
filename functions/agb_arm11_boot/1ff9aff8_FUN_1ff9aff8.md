# `FUN_1ff9aff8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9aff8` |
| Size | `0x3e` bytes |
| Kind | regular |
| Source | [`1ff9aff8_FUN_1ff9aff8.c`](../../../src/agb_arm11_boot/c/1ff9aff8_FUN_1ff9aff8.c) |

## Signature

```c
undefined4 FUN_1ff9aff8(undefined4 param_1,int param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `1ff9d850 FUN_1ff9d850`

## Callees

- `1ff9c054 FUN_1ff9c054`
- `1ff9bd2c FUN_1ff9bd2c`
- `1ff9bdb8 FUN_1ff9bdb8`
- `1ff9ec10 switch8_r3`

## Referenced data

- `1ff9b02a undefined1`
- `1ff9b035 undefined1`

## Decompiled body

```c
/* WARNING: Function: switch8_r3 replaced with injection: switch8_r3 */
/* WARNING (jumptable): Removing unreachable block (ram,0x1ff9b026) */
/* WARNING: Removing unreachable block (ram,0x1ff9b026) */

undefined4 FUN_1ff9aff8(undefined4 param_1,int param_2,undefined4 param_3,undefined4 param_4)

{
  byte *pbVar1;
  int iVar2;
  undefined4 uVar3;
  
  uVar3 = param_4;
  FUN_1ff9bdb8();
  iVar2 = FUN_1ff9c054(param_1,param_2,param_3,param_4,uVar3);
  if (iVar2 != 0) {
    return 0;
  }
  if ((param_2 != 8) && (param_2 != 7)) {
                    /* WARNING: Could not recover jumptable at 0x1ff9b026. Too many branches */
                    /* WARNING: Treating indirect jump as call */
    if (param_2 - 3U < (uint)DAT_1ff9b02a) {
      pbVar1 = (byte *)(param_2 + 0x1ff9b028);
    }
    else {
      pbVar1 = (byte *)(DAT_1ff9b02a + 0x1ff9b02b);
    }
    uVar3 = (*(code *)((uint)*pbVar1 * 2 + 0x1ff9b02b))();
    return uVar3;
  }
  uVar3 = FUN_1ff9bd2c(param_1,param_2,param_3);
  return uVar3;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
