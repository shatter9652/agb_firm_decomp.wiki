# `FUN_1ff99ce0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff99ce0` |
| Size | `0x1c` bytes |
| Kind | regular |
| Source | [`1ff99ce0_FUN_1ff99ce0.c`](../../../src/agb_arm11_boot/c/1ff99ce0_FUN_1ff99ce0.c) |

## Signature

```c
void FUN_1ff99ce0(int param_1);
```

## Callers

- `1ff9cb38 FUN_1ff9cb38`

## Callees

- `1ff9af9c FUN_1ff9af9c`
- `1ff9f414 FUN_1ff9f414`

## Decompiled body

```c
void FUN_1ff99ce0(int param_1)

{
  int iVar1;
  int iVar2;
  
  iVar2 = *(int *)(param_1 + 0x80);
  iVar1 = FUN_1ff9f414(iVar2);
  if (iVar1 != 0) {
    FUN_1ff9af9c(*(undefined4 *)(iVar2 + 0x38),param_1);
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
