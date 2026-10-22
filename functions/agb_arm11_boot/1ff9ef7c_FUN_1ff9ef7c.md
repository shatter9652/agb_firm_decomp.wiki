# `FUN_1ff9ef7c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9ef7c` |
| Size | `0xe` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9ef7c_FUN_1ff9ef7c.c`](../../../src/agb_arm11_boot/c/1ff9ef7c_FUN_1ff9ef7c.c) |

## Signature

```c
void FUN_1ff9ef7c(undefined4 param_1,undefined4 param_2);
```

## Callers

- `1ffa13a8 FUN_1ffa13a8`
- `1ff9aa84 FUN_1ff9aa84`
- `1ffa29b8 FUN_1ffa29b8`

## Callees

- `1ffa51bc FUN_1ffa51bc`

## Decompiled body

```c
void FUN_1ff9ef7c(undefined4 param_1,undefined4 param_2)

{
  undefined4 local_8 [2];
  
  local_8[0] = param_2;
  FUN_1ffa51bc(param_1,local_8,0);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
