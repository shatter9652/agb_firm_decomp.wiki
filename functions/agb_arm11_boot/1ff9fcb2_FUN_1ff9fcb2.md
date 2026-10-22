# `FUN_1ff9fcb2`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9fcb2` |
| Size | `0x28` bytes |
| Kind | leaf |
| Source | [`1ff9fcb2_FUN_1ff9fcb2.c`](../../../src/agb_arm11_boot/c/1ff9fcb2_FUN_1ff9fcb2.c) |

## Signature

```c
void FUN_1ff9fcb2(int param_1,char param_2);
```

## Callers

- `1ff9f000 FUN_1ff9f000`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ff9fcb2(int param_1,char param_2)

{
  undefined1 *puVar1;
  
  **(undefined1 **)(param_1 + 0xc) = 0x13;
  puVar1 = (undefined1 *)(*(int *)(param_1 + 0xc) + 1);
  *(undefined1 **)(param_1 + 0xc) = puVar1;
  *puVar1 = 0x34;
  *(char *)(*(int *)(param_1 + 0xc) + 1) = param_2 << 3;
  puVar1 = (undefined1 *)(*(int *)(param_1 + 0xc) + 2);
  *(undefined1 **)(param_1 + 0xc) = puVar1;
  *puVar1 = 0;
  *(int *)(param_1 + 0xc) = *(int *)(param_1 + 0xc) + 1;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
