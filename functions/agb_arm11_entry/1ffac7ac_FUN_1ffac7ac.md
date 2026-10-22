# `FUN_1ffac7ac`

| | |
|---|---|
| Module | [`agb_arm11_entry`](../../processes/agb_arm11_entry.md) |
| Address | `1ffac7ac` |
| Size | `0x1a` bytes |
| Kind | wrapper (single call) |
| Source | [`1ffac7ac_FUN_1ffac7ac.c`](../../../src/agb_arm11_entry/c/1ffac7ac_FUN_1ffac7ac.c) |

## Signature

```c
void FUN_1ffac7ac(void);
```

## Callers

- `1ffac120 FUN_1ffac120`

## Callees

- `1ffac9d0 FUN_1ffac9d0`

## Referenced data

- `1ffac7c8 undefined4`
- `1ffac7cc undefined4`
- `1ffac7d0 undefined4`

## Decompiled body

```c
void FUN_1ffac7ac(void)

{
  int *piVar1;
  int *piVar2;
  
  piVar2 = (int *)(DAT_1ffac7cc + 0x1ffac7b8);
  for (piVar1 = (int *)(DAT_1ffac7c8 + 0x1ffac7b4); piVar1 != piVar2; piVar1 = piVar1 + 1) {
    (*(code *)(*piVar1 + (int)piVar1))();
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
