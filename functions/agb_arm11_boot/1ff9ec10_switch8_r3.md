# `switch8_r3`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9ec10` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`1ff9ec10_switch8_r3.c`](../../../src/agb_arm11_boot/c/1ff9ec10_switch8_r3.c) |

## Signature

```c
void switch8_r3(void);
```

## Callers

- `1ff9c054 FUN_1ff9c054`
- `1ff9aff8 FUN_1ff9aff8`
- `1ff9bdb8 FUN_1ff9bdb8`
- `1ffa0848 FUN_1ffa0848`
- `1ff98b44 FUN_1ff98b44`
- `1ff98450 FUN_1ff98450`
- `1ffa1b04 FUN_1ffa1b04`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
/* WARNING: This is an inlined function */

void switch8_r3(void)

{
  byte bVar1;
  uint in_r3;
  int in_lr;
  
  if (in_r3 < *(byte *)(in_lr + -1)) {
    bVar1 = *(byte *)(in_lr + in_r3);
  }
  else {
    bVar1 = *(byte *)(in_lr + (uint)*(byte *)(in_lr + -1));
  }
                    /* WARNING: Could not recover jumptable at 0x1ff9ec24. Too many branches */
                    /* WARNING: Treating indirect jump as call */
  (*(code *)(in_lr + (uint)bVar1 * 2))();
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
