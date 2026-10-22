# `FUN_1ffa0a2a`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa0a2a` |
| Size | `0x2a` bytes |
| Kind | regular |
| Source | [`1ffa0a2a_FUN_1ffa0a2a.c`](../../../src/agb_arm11_boot/c/1ffa0a2a_FUN_1ffa0a2a.c) |

## Signature

```c
undefined4 FUN_1ffa0a2a(undefined4 param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `1ff9b920 FUN_1ff9b920`

## Callees

- `1ff9faec FUN_1ff9faec`
- `1ff9e37c FUN_1ff9e37c`
- `1ff9f3bc FUN_1ff9f3bc`

## Decompiled body

```c
undefined4 FUN_1ffa0a2a(undefined4 param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4)

{
  undefined4 uVar1;
  undefined4 uStack_18;
  
  uStack_18 = param_4;
  FUN_1ff9faec(&uStack_18,param_1);
  uVar1 = FUN_1ff9e37c(param_1,param_2,param_3,param_4);
  FUN_1ff9f3bc(&uStack_18);
  return uVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
