# `FUN_1ffa31ec`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa31ec` |
| Size | `0x14` bytes |
| Kind | regular |
| Source | [`1ffa31ec_FUN_1ffa31ec.c`](../../../src/agb_arm11_boot/c/1ffa31ec_FUN_1ffa31ec.c) |

## Signature

```c
void FUN_1ffa31ec(int param_1);
```

## Callers

- `1ffa34c0 FUN_1ffa34c0`

## Callees

- `1ff9f414 FUN_1ff9f414`
- `1ffa3200 FUN_1ffa3200`

## Decompiled body

```c
void FUN_1ffa31ec(int param_1)

{
  int iVar1;
  
  iVar1 = FUN_1ff9f414();
  if (iVar1 != 0) {
    FUN_1ffa3200(*(undefined4 *)(param_1 + 0x38));
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
