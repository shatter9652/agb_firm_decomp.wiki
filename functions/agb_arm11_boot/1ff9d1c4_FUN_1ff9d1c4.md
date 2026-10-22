# `FUN_1ff9d1c4`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9d1c4` |
| Size | `0x2a` bytes |
| Kind | leaf |
| Source | [`1ff9d1c4_FUN_1ff9d1c4.c`](../../../src/agb_arm11_boot/c/1ff9d1c4_FUN_1ff9d1c4.c) |

## Signature

```c
undefined4 FUN_1ff9d1c4(int param_1,int param_2,uint param_3);
```

## Callers

- `1ff99654 FUN_1ff99654`
- `1ff9a434 FUN_1ff9a434`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ff9d1c4(int param_1,int param_2,uint param_3)

{
  uint uVar1;
  
  uVar1 = *(uint *)(param_1 + 0xc);
  if ((uVar1 != 0) &&
     ((*(char *)(param_1 + 4) != '\0' ||
      ((((int)param_3 < 1 || (uVar1 - 1 <= ~param_3)) &&
       ((-1 < param_2 || ((uint)-param_2 < uVar1)))))))) {
    return 1;
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
