# `FUN_1ffa1f8c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa1f8c` |
| Size | `0x26` bytes |
| Kind | leaf |
| Source | [`1ffa1f8c_FUN_1ffa1f8c.c`](../../../src/agb_arm11_boot/c/1ffa1f8c_FUN_1ffa1f8c.c) |

## Signature

```c
int FUN_1ffa1f8c(int *param_1);
```

## Callers

- `1ffa3838 FUN_1ffa3838`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
int FUN_1ffa1f8c(int *param_1)

{
  int iVar1;
  int iVar2;
  int iVar3;
  
  iVar2 = *param_1;
  iVar1 = param_1[3] - param_1[1];
  iVar3 = param_1[6] - param_1[4];
  if (iVar1 < iVar3) {
    if (iVar1 <= iVar2) {
      return iVar1;
    }
  }
  else if (iVar3 <= iVar2) {
    return iVar3;
  }
  return iVar2;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
