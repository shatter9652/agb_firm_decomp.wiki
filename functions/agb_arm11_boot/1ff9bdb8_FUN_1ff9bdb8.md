# `FUN_1ff9bdb8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9bdb8` |
| Size | `0x1a` bytes |
| Kind | regular |
| Source | [`1ff9bdb8_FUN_1ff9bdb8.c`](../../../src/agb_arm11_boot/c/1ff9bdb8_FUN_1ff9bdb8.c) |

## Signature

```c
void FUN_1ff9bdb8(undefined4 param_1,uint param_2);
```

## Callers

- `1ff9aff8 FUN_1ff9aff8`

## Callees

- `1ff9d99c FUN_1ff9d99c`
- `1ff9ec10 switch8_r3`

## Referenced data

- `1ff9bdf4 undefined4`
- `1ff9bdd0 undefined1`
- `1ff9bddd undefined1`

## Decompiled body

```c
/* WARNING: Function: switch8_r3 replaced with injection: switch8_r3 */
/* WARNING (jumptable): Removing unreachable block (ram,0x1ff9bdcc) */
/* WARNING: Removing unreachable block (ram,0x1ff9bdcc) */

void FUN_1ff9bdb8(undefined4 param_1,uint param_2)

{
  int iVar1;
  
  iVar1 = FUN_1ff9d99c(*DAT_1ff9bdf4);
  if (iVar1 != 0) {
                    /* WARNING: Could not recover jumptable at 0x1ff9bdcc. Too many branches */
                    /* WARNING: Treating indirect jump as call */
    if (DAT_1ff9bdd0 <= param_2) {
      param_2 = (uint)DAT_1ff9bdd0;
    }
    (*(code *)((uint)*(byte *)(param_2 + 0x1ff9bdd1) * 2 + 0x1ff9bdd1))();
    return;
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
