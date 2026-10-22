# `FUN_1ff9b8ec`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9b8ec` |
| Size | `0x30` bytes |
| Kind | regular |
| Source | [`1ff9b8ec_FUN_1ff9b8ec.c`](../../../src/agb_arm11_boot/c/1ff9b8ec_FUN_1ff9b8ec.c) |

## Signature

```c
void FUN_1ff9b8ec(int param_1,undefined4 param_2);
```

## Callers

- `1ff9b0f0 FUN_1ff9b0f0`

## Callees

- `1ff9f55c FUN_1ff9f55c`
- `1ff9f1ac FUN_1ff9f1ac`
- `1ff9f538 FUN_1ff9f538`
- `1ff9f5c4 FUN_1ff9f5c4`

## Referenced data

- `1ff9b91c undefined4`

## Decompiled body

```c
void FUN_1ff9b8ec(int param_1,undefined4 param_2)

{
  FUN_1ff9f55c(DAT_1ff9b91c);
  if (0 < *(int *)(param_1 + 0x1c)) {
    *(undefined4 *)(param_1 + 0x1c) = 0;
    *(undefined4 *)(param_1 + 0x20) = 0;
    FUN_1ff9f1ac(param_2,param_1);
    FUN_1ff9f538(param_1,0);
  }
  FUN_1ff9f5c4(DAT_1ff9b91c);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
