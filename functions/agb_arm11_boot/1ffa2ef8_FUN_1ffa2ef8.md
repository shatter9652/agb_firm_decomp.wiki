# `FUN_1ffa2ef8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa2ef8` |
| Size | `0x1c` bytes |
| Kind | regular |
| Source | [`1ffa2ef8_FUN_1ffa2ef8.c`](../../../src/agb_arm11_boot/c/1ffa2ef8_FUN_1ffa2ef8.c) |

## Signature

```c
void FUN_1ffa2ef8(int param_1);
```

## Callers

- `1ffa2ea4 FUN_1ffa2ea4`

## Callees

- `1ffa5bc0 FUN_1ffa5bc0`
- `1ffa5bd8 FUN_1ffa5bd8`

## Decompiled body

```c
void FUN_1ffa2ef8(int param_1)

{
  uint uVar1;
  
  uVar1 = FUN_1ffa5bd8();
  if (uVar1 == *(byte *)(param_1 + 0x28)) {
    FUN_1ffa5bc0(0,0x40000000);
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
