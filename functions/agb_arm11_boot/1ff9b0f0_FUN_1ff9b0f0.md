# `FUN_1ff9b0f0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9b0f0` |
| Size | `0x3c` bytes |
| Kind | regular |
| Source | [`1ff9b0f0_FUN_1ff9b0f0.c`](../../../src/agb_arm11_boot/c/1ff9b0f0_FUN_1ff9b0f0.c) |

## Signature

```c
void FUN_1ff9b0f0(int param_1);
```

## Callers

- `1ff9cc40 FUN_1ff9cc40`

## Callees

- `1ff9b238 FUN_1ff9b238`
- `1ff9f4b0 FUN_1ff9f4b0`
- `1ff9b7b4 FUN_1ff9b7b4`
- `1ff9f538 FUN_1ff9f538`
- `1ff9b8ec FUN_1ff9b8ec`

## Referenced data

- `1ff9b12c undefined4`

## Decompiled body

```c
void FUN_1ff9b0f0(int param_1)

{
  int iVar1;
  
  FUN_1ff9f4b0(param_1,2);
  FUN_1ff9b238(*(undefined4 *)(DAT_1ff9b12c + 8),param_1);
  *(undefined1 *)(param_1 + 0x7d) = 1;
  FUN_1ff9f538(param_1,0);
  while ((*(int *)(param_1 + 0x5c) != 0 && (iVar1 = *(int *)(param_1 + 0x5c) + -0x14, iVar1 != 0)))
  {
    FUN_1ff9b8ec(iVar1,param_1);
  }
  FUN_1ff9b7b4(param_1);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
