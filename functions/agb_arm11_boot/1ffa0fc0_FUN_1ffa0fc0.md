# `FUN_1ffa0fc0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa0fc0` |
| Size | `0xc` bytes |
| Kind | leaf |
| Source | [`1ffa0fc0_FUN_1ffa0fc0.c`](../../../src/agb_arm11_boot/c/1ffa0fc0_FUN_1ffa0fc0.c) |

## Signature

```c
void FUN_1ffa0fc0(void);
```

## Callers

- `1ff9f41e FUN_1ff9f41e`
- `1ff9f32c FUN_1ff9f32c`

## Callees

_Leaf: no resolved direct calls._

## Referenced data

- `1ffa0fcc undefined4`

## Decompiled body

```c
void FUN_1ffa0fc0(void)

{
  int iVar1;
  
  iVar1 = DAT_1ffa0fcc;
  *(undefined4 *)(DAT_1ffa0fcc + 8) = 0;
  *(undefined4 *)(iVar1 + 0xc) = 1;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
