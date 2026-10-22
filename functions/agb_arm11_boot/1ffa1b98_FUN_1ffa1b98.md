# `FUN_1ffa1b98`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa1b98` |
| Size | `0x14` bytes |
| Kind | wrapper (single call) |
| Source | [`1ffa1b98_FUN_1ffa1b98.c`](../../../src/agb_arm11_boot/c/1ffa1b98_FUN_1ffa1b98.c) |

## Signature

```c
void FUN_1ffa1b98(int param_1);
```

## Callers

- `1ff9f38e FUN_1ff9f38e`

## Callees

- `1ffa1c30 FUN_1ffa1c30`

## Decompiled body

```c
void FUN_1ffa1b98(int param_1)

{
  undefined4 local_c;
  int local_8 [2];
  
  local_8[0] = param_1 + 4;
  local_c = *(undefined4 *)(param_1 + 4);
  FUN_1ffa1c30(param_1,&local_c,local_8);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
