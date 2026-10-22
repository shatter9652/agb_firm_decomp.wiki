# `FUN_1ff9f73c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9f73c` |
| Size | `0x1c` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9f73c_FUN_1ff9f73c.c`](../../../src/agb_arm11_boot/c/1ff9f73c_FUN_1ff9f73c.c) |

## Signature

```c
int FUN_1ff9f73c(undefined4 *param_1,undefined4 *param_2);
```

## Callers

- `1ffa1fb2 FUN_1ffa1fb2`
- `1ffa37a6 FUN_1ffa37a6`

## Callees

- `1ffa0cba FUN_1ffa0cba`

## Decompiled body

```c
int FUN_1ff9f73c(undefined4 *param_1,undefined4 *param_2)

{
  int iVar1;
  
  *param_1 = *param_2;
  iVar1 = FUN_1ffa0cba(param_1 + 1,param_2 + 1);
  iVar1 = FUN_1ffa0cba(iVar1 + 0xc,param_2 + 4);
  return iVar1 + -0x10;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
