# `FUN_1ff99cfc`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff99cfc` |
| Size | `0x14` bytes |
| Kind | regular |
| Source | [`1ff99cfc_FUN_1ff99cfc.c`](../../../src/agb_arm11_boot/c/1ff99cfc_FUN_1ff99cfc.c) |

## Signature

```c
void FUN_1ff99cfc(int param_1);
```

## Callers

- `1ff9c8ec FUN_1ff9c8ec`

## Callees

- `1ff9b05c FUN_1ff9b05c`
- `1ff9f414 FUN_1ff9f414`

## Decompiled body

```c
void FUN_1ff99cfc(int param_1)

{
  int iVar1;
  
  iVar1 = FUN_1ff9f414();
  if (iVar1 != 0) {
    FUN_1ff9b05c(*(undefined4 *)(param_1 + 0x38));
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
