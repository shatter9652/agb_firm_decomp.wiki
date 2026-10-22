# `FUN_1ffa2bb6`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa2bb6` |
| Size | `0x2a` bytes |
| Kind | regular |
| Source | [`1ffa2bb6_FUN_1ffa2bb6.c`](../../../src/agb_arm11_boot/c/1ffa2bb6_FUN_1ffa2bb6.c) |

## Signature

```c
int FUN_1ffa2bb6(int param_1);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `1ffa2788 FUN_1ffa2788`
- `1ff9fc1c FUN_1ff9fc1c`

## Decompiled body

```c
int FUN_1ffa2bb6(int param_1)

{
  int iVar1;
  
  iVar1 = FUN_1ffa2788((int)*(char *)(param_1 + 0xe0));
  FUN_1ff9fc1c((int)*(char *)(param_1 + 0xe0));
  if (iVar1 != 0) {
    *(undefined1 *)(param_1 + 0xe2) = 1;
    return param_1;
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
