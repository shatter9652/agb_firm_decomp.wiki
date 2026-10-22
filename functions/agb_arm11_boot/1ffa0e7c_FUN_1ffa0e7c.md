# `FUN_1ffa0e7c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa0e7c` |
| Size | `0x1a` bytes |
| Kind | regular |
| Source | [`1ffa0e7c_FUN_1ffa0e7c.c`](../../../src/agb_arm11_boot/c/1ffa0e7c_FUN_1ffa0e7c.c) |

## Signature

```c
void FUN_1ffa0e7c(undefined4 param_1);
```

## Callers

- `1ff9fc3c FUN_1ff9fc3c`

## Callees

- `1ff9e40c FUN_1ff9e40c`
- `1ff9f4f0 FUN_1ff9f4f0`

## Decompiled body

```c
void FUN_1ffa0e7c(undefined4 param_1)

{
  int iVar1;
  
  do {
    while (iVar1 = FUN_1ff9e40c(param_1), iVar1 == 0xf) {
      FUN_1ff9f4f0();
    }
  } while (iVar1 != 0);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
