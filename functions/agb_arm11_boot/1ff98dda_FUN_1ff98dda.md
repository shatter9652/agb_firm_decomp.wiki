# `FUN_1ff98dda`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff98dda` |
| Size | `0x12` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff98dda_FUN_1ff98dda.c`](../../../src/agb_arm11_boot/c/1ff98dda_FUN_1ff98dda.c) |

## Signature

```c
void FUN_1ff98dda(undefined4 param_1,undefined4 param_2);
```

## Callers

- `1ffa33be FUN_1ffa33be`

## Callees

- `1ffa50c8 FUN_1ffa50c8`

## Decompiled body

```c
void FUN_1ff98dda(undefined4 param_1,undefined4 param_2)

{
  undefined1 local_10 [4];
  undefined4 uStack_c;
  undefined4 local_8;
  
  local_8._0_1_ = (undefined1)param_2;
  local_10[0] = (undefined1)local_8;
  uStack_c = param_1;
  local_8 = param_2;
  FUN_1ffa50c8(param_1,local_10,0);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
