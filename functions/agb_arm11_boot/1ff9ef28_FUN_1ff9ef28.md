# `FUN_1ff9ef28`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9ef28` |
| Size | `0x22` bytes |
| Kind | leaf |
| Source | [`1ff9ef28_FUN_1ff9ef28.c`](../../../src/agb_arm11_boot/c/1ff9ef28_FUN_1ff9ef28.c) |

## Signature

```c
int FUN_1ff9ef28(int param_1,int param_2);
```

## Callers

- `1ff9fc84 FUN_1ff9fc84`
- `1ffa27a8 FUN_1ffa27a8`
- `1ffa2860 FUN_1ffa2860`
- `1ff9f612 FUN_1ff9f612`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
int FUN_1ff9ef28(int param_1,int param_2)

{
  if (*(char *)(param_1 + 0x19) == '\0') {
    *(bool *)(param_1 + 0x19) = *(int *)(param_1 + 8) - *(int *)(param_1 + 0xc) < param_2 + 4;
  }
  return (int)*(char *)(param_1 + 0x19);
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
