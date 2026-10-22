# `FUN_1ff9a2e0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9a2e0` |
| Size | `0x16` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9a2e0_FUN_1ff9a2e0.c`](../../../src/agb_arm11_boot/c/1ff9a2e0_FUN_1ff9a2e0.c) |

## Signature

```c
undefined4 FUN_1ff9a2e0(undefined4 param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `1ff99b90 FUN_1ff99b90`

## Callees

- `1ff9db22 FUN_1ff9db22`

## Decompiled body

```c
undefined4 FUN_1ff9a2e0(undefined4 param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4)

{
  undefined4 *puVar1;
  undefined4 uStack_c;
  
  uStack_c = param_4;
  puVar1 = (undefined4 *)FUN_1ff9db22(&uStack_c,0xfffffffb,param_1,param_2,param_3);
  return *puVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
