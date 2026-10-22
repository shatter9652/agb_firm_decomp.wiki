# `FUN_1ff9af76`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9af76` |
| Size | `0x24` bytes |
| Kind | regular |
| Source | [`1ff9af76_FUN_1ff9af76.c`](../../../src/agb_arm11_boot/c/1ff9af76_FUN_1ff9af76.c) |

## Signature

```c
undefined4 FUN_1ff9af76(int param_1);
```

## Callers

- `1ff9cc40 FUN_1ff9cc40`

## Callees

- `1ff9f414 FUN_1ff9f414`
- `1ff9bdf8 FUN_1ff9bdf8`

## Decompiled body

```c
undefined4 FUN_1ff9af76(int param_1)

{
  int iVar1;
  undefined4 uVar2;
  int iVar3;
  
  iVar3 = *(int *)(param_1 + 0x80);
  if ((iVar3 != 0) && (iVar1 = FUN_1ff9f414(iVar3), iVar1 != 0)) {
    uVar2 = FUN_1ff9bdf8(*(undefined4 *)(iVar3 + 0x38),param_1);
    return uVar2;
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
