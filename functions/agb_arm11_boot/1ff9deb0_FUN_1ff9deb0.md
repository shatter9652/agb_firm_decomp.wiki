# `FUN_1ff9deb0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9deb0` |
| Size | `0x26` bytes |
| Kind | regular |
| Source | [`1ff9deb0_FUN_1ff9deb0.c`](../../../src/agb_arm11_boot/c/1ff9deb0_FUN_1ff9deb0.c) |

## Signature

```c
void FUN_1ff9deb0(int param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `1ffa01e4 FUN_1ffa01e4`
- `1ffa0048 FUN_1ffa0048`

## Callees

- `1ff9d660 FUN_1ff9d660`
- `1ff9faec FUN_1ff9faec`
- `1ff9f3bc FUN_1ff9f3bc`

## Decompiled body

```c
void FUN_1ff9deb0(int param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4)

{
  undefined4 uStack_18;
  
  uStack_18 = param_4;
  FUN_1ff9faec(&uStack_18,param_1 + 0x48);
  FUN_1ff9d660(param_1 + 0x30,param_2,param_3);
  FUN_1ff9f3bc(&uStack_18);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
