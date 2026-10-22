# `FUN_1ff9db22`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9db22` |
| Size | `0x1a` bytes |
| Kind | leaf |
| Source | [`1ff9db22_FUN_1ff9db22.c`](../../../src/agb_arm11_boot/c/1ff9db22_FUN_1ff9db22.c) |

## Signature

```c
void FUN_1ff9db22(uint *param_1,int param_2,uint param_3,int param_4,uint param_5);
```

## Callers

- `1ff9cd00 FUN_1ff9cd00`
- `1ff9f3a6 FUN_1ff9f3a6`
- `1ff9ec28 FUN_1ff9ec28`
- `1ff9b724 FUN_1ff9b724`
- `1ff9b920 FUN_1ff9b920`
- `1ff9a2e0 FUN_1ff9a2e0`
- `1ff9be2c FUN_1ff9be2c`
- `1ff9b678 FUN_1ff9b678`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ff9db22(uint *param_1,int param_2,uint param_3,int param_4,uint param_5)

{
  *param_1 = param_2 << 0x1b | (param_3 & 0x3f) << 0x15 | param_4 << 10 | param_5 & 0x3ff;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
