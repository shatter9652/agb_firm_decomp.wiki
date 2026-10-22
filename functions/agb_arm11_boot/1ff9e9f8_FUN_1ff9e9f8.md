# `FUN_1ff9e9f8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9e9f8` |
| Size | `0xe` bytes |
| Kind | leaf |
| Source | [`1ff9e9f8_FUN_1ff9e9f8.c`](../../../src/agb_arm11_boot/c/1ff9e9f8_FUN_1ff9e9f8.c) |

## Signature

```c
void FUN_1ff9e9f8(int *param_1,int param_2);
```

## Callers

- `1ff9ed48 FUN_1ff9ed48`
- `1ffa1378 FUN_1ffa1378`
- `1ff9b6dc FUN_1ff9b6dc`
- `1ffa0a90 FUN_1ffa0a90`
- `1ff9b68c FUN_1ff9b68c`
- `1ff9e18c FUN_1ff9e18c`
- `1ffa0ac8 FUN_1ffa0ac8`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ff9e9f8(int *param_1,int param_2)

{
  *param_1 = param_2 + 4;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
