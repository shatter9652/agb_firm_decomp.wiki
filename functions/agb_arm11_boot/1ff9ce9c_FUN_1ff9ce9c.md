# `FUN_1ff9ce9c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9ce9c` |
| Size | `0x28` bytes |
| Kind | leaf |
| Source | [`1ff9ce9c_FUN_1ff9ce9c.c`](../../../src/agb_arm11_boot/c/1ff9ce9c_FUN_1ff9ce9c.c) |

## Signature

```c
void FUN_1ff9ce9c(int param_1,uint param_2,int param_3,uint param_4,uint param_5);
```

## Callers

- `1ff9ca2c FUN_1ff9ca2c`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ff9ce9c(int param_1,uint param_2,int param_3,uint param_4,uint param_5)

{
  uint *puVar1;
  uint uVar2;
  
  puVar1 = (uint *)((param_2 >> 0x14) * 4 + param_1);
  do {
    if (param_3 - 1U <= param_2) {
      return;
    }
    param_2 = param_2 + 0x100000;
    uVar2 = param_4 & 0xfff00000;
    param_4 = param_4 + 0x100000;
    *puVar1 = uVar2 | param_5;
    puVar1 = puVar1 + 1;
  } while (param_2 != 0);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
