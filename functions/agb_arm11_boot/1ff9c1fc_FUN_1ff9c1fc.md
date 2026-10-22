# `FUN_1ff9c1fc`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9c1fc` |
| Size | `0x1e` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9c1fc_FUN_1ff9c1fc.c`](../../../src/agb_arm11_boot/c/1ff9c1fc_FUN_1ff9c1fc.c) |

## Signature

```c
void FUN_1ff9c1fc(int param_1,int param_2);
```

## Callers

- `1ff9e934 FUN_1ff9e934`
- `1ffa2a68 FUN_1ffa2a68`

## Callees

- `1ff9e77c FUN_1ff9e77c`

## Referenced data

- `1ff9c21c undefined4`

## Decompiled body

```c
void FUN_1ff9c1fc(int param_1,int param_2)

{
  int iVar1;
  
  iVar1 = *(int *)(param_1 + 0x3c);
  *(int *)(param_1 + 0xac) = iVar1;
  *(int *)(param_1 + 0x3c) = param_2;
  *(int *)(param_1 + 0x6c) = param_2;
  if (param_2 != iVar1) {
    FUN_1ff9e77c(*(undefined4 *)(DAT_1ff9c21c + 8),param_1);
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
