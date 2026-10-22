# `FUN_1ffa106c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa106c` |
| Size | `0x44` bytes |
| Kind | regular |
| Source | [`1ffa106c_FUN_1ffa106c.c`](../../../src/agb_arm11_boot/c/1ffa106c_FUN_1ffa106c.c) |

## Signature

```c
void FUN_1ffa106c(int *param_1,undefined4 param_2,int param_3);
```

## Callers

- `1ff9c620 FUN_1ff9c620`

## Callees

- `1ff9e800 FUN_1ff9e800`
- `1ffa1812 FUN_1ffa1812`
- `1ff9f4f0 FUN_1ff9f4f0`

## Decompiled body

```c
void FUN_1ffa106c(int *param_1,undefined4 param_2,int param_3)

{
  int iVar1;
  int iVar2;
  
  if ((param_3 != 0) && (iVar1 = FUN_1ffa1812(param_1,param_2,param_3,0,*param_1), iVar1 == 0)) {
    for (iVar1 = *param_1; iVar1 != 0; iVar1 = *(int *)(iVar1 + 4)) {
      iVar2 = FUN_1ffa1812(param_1,param_2,param_3,iVar1,*(undefined4 *)(iVar1 + 4));
      if (iVar2 != 0) {
        return;
      }
    }
    FUN_1ff9e800(param_1);
    FUN_1ff9f4f0();
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
