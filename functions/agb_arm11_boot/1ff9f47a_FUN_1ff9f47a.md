# `FUN_1ff9f47a`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9f47a` |
| Size | `0x34` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9f47a_FUN_1ff9f47a.c`](../../../src/agb_arm11_boot/c/1ff9f47a_FUN_1ff9f47a.c) |

## Signature

```c
void FUN_1ff9f47a(int *param_1,int param_2);
```

## Callers

- `1ff9c250 FUN_1ff9c250`
- `1ff9a794 FUN_1ff9a794`
- `1ff990bc FUN_1ff990bc`

## Callees

- `1ff9f4b0 FUN_1ff9f4b0`

## Decompiled body

```c
void FUN_1ff9f47a(int *param_1,int param_2)

{
  int iVar1;
  int iVar2;
  int *piVar3;
  
  iVar2 = *(int *)(param_2 + 0xa0);
  iVar1 = *(int *)(param_2 + 0xa4);
  piVar3 = param_1;
  if (iVar2 != 0) {
    piVar3 = (int *)(iVar2 + 0xa0);
  }
  if (iVar1 != 0) {
    param_1 = (int *)(iVar1 + 0xa0);
  }
  piVar3[1] = iVar1;
  *param_1 = iVar2;
  FUN_1ff9f4b0(param_2,1);
  *(undefined4 *)(param_2 + 0xa8) = 0;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
