# `FUN_1ff9e3f0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9e3f0` |
| Size | `0x1a` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9e3f0_FUN_1ff9e3f0.c`](../../../src/agb_arm11_boot/c/1ff9e3f0_FUN_1ff9e3f0.c) |

## Signature

```c
undefined4 FUN_1ff9e3f0(int param_1);
```

## Callers

- `1ffa0bac FUN_1ffa0bac`
- `1ff9c508 FUN_1ff9c508`

## Callees

- `1ffa19fe FUN_1ffa19fe`

## Decompiled body

```c
undefined4 FUN_1ff9e3f0(int param_1)

{
  int iVar1;
  
  iVar1 = FUN_1ffa19fe(param_1 + 0x14);
  if (iVar1 < 0x40) {
    return *(undefined4 *)(iVar1 * 8 + param_1 + 0x2c);
  }
  return *(undefined4 *)(param_1 + 0x1c);
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
