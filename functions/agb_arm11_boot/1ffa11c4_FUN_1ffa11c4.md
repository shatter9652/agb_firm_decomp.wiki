# `FUN_1ffa11c4`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa11c4` |
| Size | `0xc` bytes |
| Kind | leaf |
| Source | [`1ffa11c4_FUN_1ffa11c4.c`](../../../src/agb_arm11_boot/c/1ffa11c4_FUN_1ffa11c4.c) |

## Signature

```c
undefined4 FUN_1ffa11c4(int *param_1,int *param_2);
```

## Callers

- `1ffa5508 FUN_1ffa5508`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ffa11c4(int *param_1,int *param_2)

{
  int iVar1;
  
  iVar1 = *param_2;
  *param_2 = iVar1 + -1;
  *param_1 = iVar1 + -1;
  return 1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
