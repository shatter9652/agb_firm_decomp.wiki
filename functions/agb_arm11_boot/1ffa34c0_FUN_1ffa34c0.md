# `FUN_1ffa34c0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa34c0` |
| Size | `0x1c` bytes |
| Kind | regular |
| Source | [`1ffa34c0_FUN_1ffa34c0.c`](../../../src/agb_arm11_boot/c/1ffa34c0_FUN_1ffa34c0.c) |

## Signature

```c
undefined4 FUN_1ffa34c0(undefined4 param_1);
```

## Callers

- `1ffa33dc FUN_1ffa33dc`

## Callees

- `1ffa33be FUN_1ffa33be`
- `1ffa31ec FUN_1ffa31ec`
- `1ff99f3c FUN_1ff99f3c`

## Decompiled body

```c
undefined4 FUN_1ffa34c0(undefined4 param_1)

{
  int iVar1;
  
  FUN_1ffa31ec();
  iVar1 = FUN_1ff99f3c(param_1);
  if (iVar1 != 0) {
    FUN_1ffa33be(param_1);
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
