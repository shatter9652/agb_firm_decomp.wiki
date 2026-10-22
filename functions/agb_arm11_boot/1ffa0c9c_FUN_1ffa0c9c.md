# `FUN_1ffa0c9c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa0c9c` |
| Size | `0x1e` bytes |
| Kind | regular |
| Source | [`1ffa0c9c_FUN_1ffa0c9c.c`](../../../src/agb_arm11_boot/c/1ffa0c9c_FUN_1ffa0c9c.c) |

## Signature

```c
void FUN_1ffa0c9c(undefined4 param_1,int param_2,uint param_3);
```

## Callers

- `1ff9e148 FUN_1ff9e148`
- `1ff9f4b0 FUN_1ff9f4b0`

## Callees

- `1ff9e890 FUN_1ff9e890`
- `1ffa12fe FUN_1ffa12fe`

## Decompiled body

```c
void FUN_1ffa0c9c(undefined4 param_1,int param_2,uint param_3)

{
  if (*(byte *)(param_2 + 0x34) != param_3) {
    if (param_3 == 1) {
      FUN_1ffa12fe();
      return;
    }
    if (*(byte *)(param_2 + 0x34) == 1) {
      FUN_1ff9e890();
    }
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
