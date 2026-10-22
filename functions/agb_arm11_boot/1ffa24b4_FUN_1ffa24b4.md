# `FUN_1ffa24b4`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa24b4` |
| Size | `0x20` bytes |
| Kind | regular |
| Source | [`1ffa24b4_FUN_1ffa24b4.c`](../../../src/agb_arm11_boot/c/1ffa24b4_FUN_1ffa24b4.c) |

## Signature

```c
void FUN_1ffa24b4(undefined4 param_1,undefined4 param_2,undefined4 param_3);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `1ffa1fb2 FUN_1ffa1fb2`
- `1ffa22ca FUN_1ffa22ca`
- `1ff9ed96 FUN_1ff9ed96`

## Decompiled body

```c
void FUN_1ffa24b4(undefined4 param_1,undefined4 param_2,undefined4 param_3)

{
  FUN_1ffa22ca(param_1,param_3);
  FUN_1ff9ed96(param_1);
  FUN_1ffa1fb2(param_1,param_2,param_3);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
