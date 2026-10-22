# `FUN_1ffa1b04`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa1b04` |
| Size | `0x48` bytes |
| Kind | regular |
| Source | [`1ffa1b04_FUN_1ffa1b04.c`](../../../src/agb_arm11_boot/c/1ffa1b04_FUN_1ffa1b04.c) |

## Signature

```c
void FUN_1ffa1b04(int param_1,int param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `1ffa179c FUN_1ffa179c`

## Callees

- `1ffa1c1c FUN_1ffa1c1c`
- `1ff9ec28 FUN_1ff9ec28`
- `1ff9ec10 switch8_r3`
- `1ffa1c24 FUN_1ffa1c24`

## Referenced data

- `1ffa1b38 undefined1`
- `1ffa1b42 undefined1`
- `1ffa1b94 undefined4`

## Decompiled body

```c
/* WARNING: Function: switch8_r3 replaced with injection: switch8_r3 */
/* WARNING (jumptable): Removing unreachable block (ram,0x1ffa1b34) */
/* WARNING: Removing unreachable block (ram,0x1ffa1b34) */

void FUN_1ffa1b04(int param_1,int param_2,undefined4 param_3,undefined4 param_4)

{
  undefined4 uVar1;
  uint uVar2;
  
  if (*(char *)(param_1 + 0x81) != '\0') {
    if (*(int *)(param_1 + 0x88) == 0) {
      uVar1 = FUN_1ffa1c24(param_1,*(undefined4 *)(param_1 + 0x50));
    }
    else {
      uVar1 = FUN_1ffa1c1c(param_1);
    }
    *(undefined4 *)(param_2 + 0x10) = *(undefined4 *)(param_1 + 0x8c);
    *(undefined4 *)(param_2 + 0x18) = 0;
    *(undefined4 *)(param_2 + 0x14) = uVar1;
    uVar2 = *(uint *)(param_1 + 0x8c);
                    /* WARNING: Could not recover jumptable at 0x1ffa1b34. Too many branches */
                    /* WARNING: Treating indirect jump as call */
    if (DAT_1ffa1b38 <= uVar2) {
      uVar2 = (uint)DAT_1ffa1b38;
    }
    (*(code *)((uint)*(byte *)(uVar2 + 0x1ffa1b39) * 2 + 0x1ffa1b39))(1,0,2);
    return;
  }
  FUN_1ff9ec28(4,DAT_1ffa1b94,param_3,param_4,param_4);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
