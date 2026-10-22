# `FUN_1ffa0cc8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa0cc8` |
| Size | `0x28` bytes |
| Kind | regular |
| Source | [`1ffa0cc8_FUN_1ffa0cc8.c`](../../../src/agb_arm11_boot/c/1ffa0cc8_FUN_1ffa0cc8.c) |

## Signature

```c
void FUN_1ffa0cc8(int param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `1ffa0314 FUN_1ffa0314`

## Callees

- `1ff9ec4c FUN_1ff9ec4c`
- `1ff9faec FUN_1ff9faec`
- `1ff9f3bc FUN_1ff9f3bc`

## Decompiled body

```c
void FUN_1ffa0cc8(int param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4)

{
  undefined4 uStack_18;
  
  uStack_18 = param_4;
  FUN_1ff9faec(&uStack_18,param_1 + 0x48);
  FUN_1ff9ec4c(param_1 + 0x30,param_2,param_3,0);
  FUN_1ff9f3bc(&uStack_18);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
