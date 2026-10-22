# `FUN_1ffa31ce`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa31ce` |
| Size | `0x1e` bytes |
| Kind | regular |
| Source | [`1ffa31ce_FUN_1ffa31ce.c`](../../../src/agb_arm11_boot/c/1ffa31ce_FUN_1ffa31ce.c) |

## Signature

```c
undefined4 FUN_1ffa31ce(int param_1);
```

## Callers

- `1ffa347c FUN_1ffa347c`

## Callees

- `1ff9c108 FUN_1ff9c108`
- `1ff9f414 FUN_1ff9f414`

## Decompiled body

```c
undefined4 FUN_1ffa31ce(int param_1)

{
  int iVar1;
  undefined4 uVar2;
  
  if ((param_1 != 0) && (iVar1 = FUN_1ff9f414(), iVar1 != 0)) {
    uVar2 = FUN_1ff9c108(*(undefined4 *)(param_1 + 0x38),3,0);
    return uVar2;
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
