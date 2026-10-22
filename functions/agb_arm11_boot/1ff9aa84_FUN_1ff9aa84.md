# `FUN_1ff9aa84`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9aa84` |
| Size | `0x38` bytes |
| Kind | regular |
| Source | [`1ff9aa84_FUN_1ff9aa84.c`](../../../src/agb_arm11_boot/c/1ff9aa84_FUN_1ff9aa84.c) |

## Signature

```c
void FUN_1ff9aa84(int param_1,int param_2);
```

## Callers

- `1ff98c48 FUN_1ff98c48`

## Callees

- `1ff9f2d0 FUN_1ff9f2d0`
- `1ff9ef5c FUN_1ff9ef5c`
- `1ffa55b8 FUN_1ffa55b8`
- `1ff9ef7c FUN_1ff9ef7c`

## Referenced data

- `1ff9aabc undefined4`
- `1ff9aac0 undefined4`

## Decompiled body

```c
void FUN_1ff9aa84(int param_1,int param_2)

{
  int *piVar1;
  int iVar2;
  
  piVar1 = DAT_1ff9aabc;
  if (*DAT_1ff9aabc == param_1) {
    iVar2 = FUN_1ff9f2d0();
    if (iVar2 != param_2) {
      FUN_1ffa55b8(param_2 * 8 + DAT_1ff9aac0,param_2,param_1);
      return;
    }
    FUN_1ff9ef5c(*(undefined4 *)(param_1 + 0x88));
    FUN_1ff9ef7c(piVar1,0);
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
