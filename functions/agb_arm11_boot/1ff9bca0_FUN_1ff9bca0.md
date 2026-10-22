# `FUN_1ff9bca0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9bca0` |
| Size | `0x28` bytes |
| Kind | regular |
| Source | [`1ff9bca0_FUN_1ff9bca0.c`](../../../src/agb_arm11_boot/c/1ff9bca0_FUN_1ff9bca0.c) |

## Signature

```c
void FUN_1ff9bca0(uint param_1,uint param_2);
```

## Callers

- `1ff9b814 FUN_1ff9b814`

## Callees

- `1ff9d798 FUN_1ff9d798`
- `1ff9d7ac FUN_1ff9d7ac`
- `1ff9f3f8 FUN_1ff9f3f8`

## Decompiled body

```c
void FUN_1ff9bca0(uint param_1,uint param_2)

{
  if (param_2 < 0x4000) {
    FUN_1ff9d798(param_1 & 0xffffffe0,param_1 + param_2 + 0x1f & 0xffffffe0);
  }
  else {
    FUN_1ff9d7ac();
  }
  FUN_1ff9f3f8();
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
