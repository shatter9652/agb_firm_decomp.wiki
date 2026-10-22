# `FUN_1ffa19fe`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa19fe` |
| Size | `0x18` bytes |
| Kind | wrapper (single call) |
| Source | [`1ffa19fe_FUN_1ffa19fe.c`](../../../src/agb_arm11_boot/c/1ffa19fe_FUN_1ffa19fe.c) |

## Signature

```c
int FUN_1ffa19fe(undefined4 *param_1);
```

## Callers

- `1ff9e3f0 FUN_1ff9e3f0`
- `1ffa12ae FUN_1ffa12ae`

## Callees

- `1ffa5ad8 FUN_1ffa5ad8`

## Decompiled body

```c
int FUN_1ffa19fe(undefined4 *param_1)

{
  int iVar1;
  
  iVar1 = FUN_1ffa5ad8(*param_1);
  if (iVar1 == 0x20) {
    iVar1 = FUN_1ffa5ad8(param_1[1]);
    iVar1 = iVar1 + 0x20;
  }
  return iVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
