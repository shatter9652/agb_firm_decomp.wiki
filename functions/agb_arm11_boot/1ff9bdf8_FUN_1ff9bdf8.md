# `FUN_1ff9bdf8`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9bdf8` |
| Size | `0x32` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9bdf8_FUN_1ff9bdf8.c`](../../../src/agb_arm11_boot/c/1ff9bdf8_FUN_1ff9bdf8.c) |

## Signature

```c
undefined4 FUN_1ff9bdf8(int param_1,int param_2);
```

## Callers

- `1ff9af76 FUN_1ff9af76`

## Callees

- `1ff9d850 FUN_1ff9d850`

## Decompiled body

```c
undefined4 FUN_1ff9bdf8(int param_1,int param_2)

{
  undefined4 uVar1;
  
  if (*(char *)(param_1 + 0x85) == '\0') {
    if (*(char *)(param_1 + 0x86) == '\0') {
      if (*(char *)(param_2 + 0x36) == '\0') {
        uVar1 = 0;
      }
      else {
        uVar1 = 1;
      }
    }
    else {
      uVar1 = 3;
    }
  }
  else {
    uVar1 = 2;
  }
  FUN_1ff9d850(2,uVar1,0);
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
