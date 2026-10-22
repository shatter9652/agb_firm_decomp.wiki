# `FUN_1ffa12ae`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa12ae` |
| Size | `0x50` bytes |
| Kind | regular |
| Source | [`1ffa12ae_FUN_1ffa12ae.c`](../../../src/agb_arm11_boot/c/1ffa12ae_FUN_1ffa12ae.c) |

## Signature

```c
int FUN_1ffa12ae(int param_1);
```

## Callers

- `1ffa0bac FUN_1ffa0bac`

## Callees

- `1ff9e8fc FUN_1ff9e8fc`
- `1ffa19fe FUN_1ffa19fe`

## Decompiled body

```c
int FUN_1ffa12ae(int param_1)

{
  int iVar1;
  int iVar2;
  int iVar3;
  int iVar4;
  
  iVar1 = FUN_1ffa19fe(param_1 + 0x14);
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
         (iVar2 = FUN_1ff9e8fc(iVar4), iVar2 == 1)) {
        return iVar4;
      }
    }
    iVar1 = iVar1 + 1;
  } while( true );
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
