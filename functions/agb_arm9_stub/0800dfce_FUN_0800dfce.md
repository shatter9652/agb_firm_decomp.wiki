# `FUN_0800dfce`

| | |
|---|---|
| Module | [`agb_arm9_stub`](../../processes/agb_arm9_stub.md) |
| Address | `0800dfce` |
| Size | `0x50` bytes |
| Kind | regular |
| Source | [`0800dfce_FUN_0800dfce.c`](../../../src/agb_arm9_stub/c/0800dfce_FUN_0800dfce.c) |

## Signature

```c
int FUN_0800dfce(int param_1);
```

## Callers

- `0800dcd0 FUN_0800dcd0`

## Callees

- `0800e0e4 FUN_0800e0e4`
- `0800ca48 FUN_0800ca48`

## Decompiled body

```c
int FUN_0800dfce(int param_1)

{
  int iVar1;
  int iVar2;
  int iVar3;
  int iVar4;
  
  iVar1 = FUN_0800e0e4(param_1 + 0x14);
  do {
    if (0x3f < iVar1) {
      return *(int *)(param_1 + 0x1c);
    }
    for (iVar3 = *(int *)(iVar1 * 8 + param_1 + 0x2c); iVar3 != 0; iVar3 = *(int *)(iVar3 + 0xa4)) {
      if ((*(int **)(iVar3 + 0x48) == (int *)0x0) || (iVar4 = **(int **)(iVar3 + 0x48), iVar4 == 0))
      {
        return iVar3;
      }
      if ((*(int *)(iVar4 + 0x70) == (int)*(short *)(param_1 + 0x10)) &&
         (iVar2 = FUN_0800ca48(iVar4), iVar2 == 1)) {
        return iVar4;
      }
    }
    iVar1 = iVar1 + 1;
  } while( true );
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
