# `FUN_1ff9aa22`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9aa22` |
| Size | `0x1a` bytes |
| Kind | leaf |
| Source | [`1ff9aa22_FUN_1ff9aa22.c`](../../../src/agb_arm11_boot/c/1ff9aa22_FUN_1ff9aa22.c) |

## Signature

```c
void FUN_1ff9aa22(int param_1);
```

## Callers

- `1ff99654 FUN_1ff99654`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ff9aa22(int param_1)

{
  undefined1 *puVar1;
  
  puVar1 = *(undefined1 **)(param_1 + 0x20);
  if (puVar1 != (undefined1 *)0x0) {
    *puVar1 = 0x18;
    puVar1[1] = 0x18;
    if (puVar1[2] == '5') {
      puVar1[2] = '\x18';
      puVar1[3] = 0x18;
    }
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
