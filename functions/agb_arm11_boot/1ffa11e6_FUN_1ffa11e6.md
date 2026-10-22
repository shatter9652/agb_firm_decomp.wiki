# `FUN_1ffa11e6`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa11e6` |
| Size | `0x1e` bytes |
| Kind | regular |
| Source | [`1ffa11e6_FUN_1ffa11e6.c`](../../../src/agb_arm11_boot/c/1ffa11e6_FUN_1ffa11e6.c) |

## Signature

```c
void FUN_1ffa11e6(int param_1,undefined4 param_2);
```

## Callers

- `1ffa07d4 FUN_1ffa07d4`
- `1ffa0768 FUN_1ffa0768`

## Callees

- `1ff9f454 FUN_1ff9f454`
- `1ff9e868 FUN_1ff9e868`

## Decompiled body

```c
void FUN_1ffa11e6(int param_1,undefined4 param_2)

{
  int iVar1;
  
  iVar1 = FUN_1ff9e868();
  *(undefined4 *)(iVar1 + 8) = param_2;
  FUN_1ff9f454(param_1,param_1 + 4,iVar1);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
