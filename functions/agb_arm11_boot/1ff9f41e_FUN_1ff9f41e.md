# `FUN_1ff9f41e`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9f41e` |
| Size | `0x28` bytes |
| Kind | regular |
| Source | [`1ff9f41e_FUN_1ff9f41e.c`](../../../src/agb_arm11_boot/c/1ff9f41e_FUN_1ff9f41e.c) |

## Signature

```c
void FUN_1ff9f41e(int param_1,undefined4 param_2);
```

## Callers

- `1ff9b42c FUN_1ff9b42c`
- `1ff9cc40 FUN_1ff9cc40`
- `1ffa2e64 FUN_1ffa2e64`

## Callees

- `1ff9f55c FUN_1ff9f55c`
- `1ffa0fc0 FUN_1ffa0fc0`
- `1ff9f32c FUN_1ff9f32c`
- `1ffa03ae FUN_1ffa03ae`
- `1ff9f380 FUN_1ff9f380`

## Decompiled body

```c
void FUN_1ff9f41e(int param_1,undefined4 param_2)

{
  int local_10;
  
  local_10 = param_1 + 0x20;
  FUN_1ff9f55c();
  FUN_1ffa0fc0();
  FUN_1ffa03ae(param_1,param_2);
  FUN_1ff9f32c(param_1);
  FUN_1ff9f380(&local_10);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
